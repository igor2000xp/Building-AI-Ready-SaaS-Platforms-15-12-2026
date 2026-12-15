---
title: "Onboard a Basic Tier Tenant"
weight: 310
---

In this exercise, you'll onboard a Basic tier tenant using the layered ResourceGraphDefinition architecture. You'll create a single `Tenant` custom resource, and kro will orchestrate the entire provisioning chain automatically.

## How the Layered RGD Architecture Works

Instead of creating individual Kubernetes resources, you'll use a single high-level `Tenant` resource. Behind the scenes, kro processes it through a chain of ResourceGraphDefinitions:


### What Basic Tier Gets (Shared Resources)

Basic tier tenants use **shared** AWS resources to keep costs low. The `tenant-basic-package` RGD uses `externalRef` to reference existing shared resources instead of creating new ones:

- **Shared S3 Bucket**: All basic tenants share one S3 bucket, isolated by prefix (`tenants/<tenantId>/`)
- **Shared DynamoDB Table**: All basic tenants share one table, isolated by partition key prefix (`TENANT#<tenantId>#`)
- **IAM Role + Policies**: Scoped to only the tenant's prefix/partition, enforcing isolation at the IAM level
- **GamingApplication**: Deployment (1 replica), Service, Ingress, ConfigMap

```
Tenant CR (this is what you create)
  ↓
tenant-main RGD (routes by tier)
  ├── Creates Namespace
  └── Creates TenantBasicPackage (when tier=basic)
        ↓
      tenant-basic-package RGD
        ├── externalRef → Shared S3 Bucket (pool-resources-001 namespace)
        ├── externalRef → Shared DynamoDB Table (pool-resources-001 namespace)
        ├── Creates TenantIAMRole → IAM Role, Policies (S3, DynamoDB, Bedrock), ServiceAccount, PodIdentityAssociation
        └── Creates GamingApplication → Deployment, Service, Ingress, ConfigMap
```

**Understanding externalRef in kro**

The Basic tier uses [externalRef](https://kro.run/docs/concepts/rgd/resource-definitions/external-references) to reference existing shared resources instead of creating new ones. This is a key kro feature that enables resource pooling across multiple tenants.

:::code{language=yaml showLineNumbers=false showCopyAction=false}
# Reference to shared S3 bucket
- id: sharedBucket
  externalRef:
    apiVersion: s3.services.k8s.aws/v1alpha1
    kind: Bucket
    metadata:
      name: gaming-shared-bucket
      namespace: ${schema.spec.tenantPool}

# Reference to shared DynamoDB table
- id: sharedTable
  externalRef:
    apiVersion: dynamodb.services.k8s.aws/v1alpha1
    kind: Table
    metadata:
      name: gaming-shared-table
      namespace: ${schema.spec.tenantPool}
:::


This shared-resource model means basic tenants don't incur the cost of dedicated AWS resources while still maintaining data isolation through IAM policy conditions.

## Create shared resources

Before provisioning our first basic tenant, you need to create the shared S3 bucket and DynamoDB table. Use the SharedResourcesPackage and example file with command below:

::::expand{header="(Click to Expand) Shared Resources Instance YAML" defaultExpanded=false}

:::code{language=yaml showLineNumbers=true showCopyAction=true}
---
# SharedResourcesPackage Instance
---
apiVersion: kro.run/v1alpha1
kind: SharedResourcesPackage
metadata:
  name: pool-resources-001
  namespace: default
spec:
  tenantPool: pool-resources-001
:::
::::

:::code{language=bash showLineNumbers=false showCopyAction=true}
# Switch context to data-plane
kubectl config use-context data-plane

kubectl apply -f ~/environment/saas-workloads/examples/kro/shared-resources.yaml
:::

Verify the shared resources reach a ready state:
:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl wait sharedresourcespackage/pool-resources-001 -n default \
  --for=condition=Ready \
  --timeout=300s
:::

::::expand{header="(Click to Expand) Troubleshooting: SharedResourcesPackage times out" defaultExpanded=false}
This only applies if a previous attempt was abandoned without running the :link[Cleanup]{href="/1000-cleanup"} module. Starting from a clean account, the package reaches Ready with no intervention.

If the `kubectl wait` command times out, the package is waiting on one of its child AWS resources. The `SharedResourcesPackage` itself only reports "waiting for readiness", so read the underlying reason off the ACK resources it created:

:::code{language=bash showLineNumbers=false showCopyAction=true}
kubectl get buckets.s3.services.k8s.aws,tables.dynamodb.services.k8s.aws -n pool-resources-001 \
  -o custom-columns='KIND:.kind,NAME:.metadata.name,REASON:.status.conditions[?(@.type=="ACK.Terminal")].message'
:::

If the S3 bucket or DynamoDB table already exists in AWS from a previous run, you can expect `Resource already exists` for both:

:::code{showCopyAction=false showLineNumbers=false language=bash}
KIND     NAME                   REASON
Bucket   gaming-shared-bucket   Resource already exists
Table    gaming-shared-table    Resource already exists
:::

Delete the orphaned AWS resources, then delete the stuck ACK objects so kro recreates them:

:::code{language=bash showLineNumbers=false showCopyAction=true}
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# Delete the existing S3 bucket
aws s3 rm s3://pool-resources-001-${ACCOUNT_ID} --recursive 2>/dev/null
aws s3api delete-bucket --bucket pool-resources-001-${ACCOUNT_ID} 2>/dev/null

# Delete the existing DynamoDB table
aws dynamodb delete-table --table-name pool-resources-001-saas-gaming-shared 2>/dev/null

# Delete the stuck ACK resources to force kro to recreate them
kubectl delete buckets.s3.services.k8s.aws gaming-shared-bucket -n pool-resources-001 2>/dev/null
kubectl delete tables.dynamodb.services.k8s.aws gaming-shared-table -n pool-resources-001 2>/dev/null
:::

Re-run the `kubectl wait` command above. The package reaches Ready about a minute after kro recreates the resources.
::::

Verify the bucket and table created successfully:
:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl get -n pool-resources-001 tables.dynamodb.services.k8s.aws/gaming-shared-table
kubectl get -n pool-resources-001 buckets.s3.services.k8s.aws/gaming-shared-bucket
:::

Sample output:
<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME                  CLASS   STATUS   SYNCED   AGE
gaming-shared-table           ACTIVE   True     3m34s
NAME                   AGE
gaming-shared-bucket   3m26s
:::
<!-- prettier-ignore-end -->

## Create the Tenant Configuration

Review the specification for a basic tenant below:

::::expand{header="(Click to Expand) Basic Tenant Instance" defaultExpanded=false}

:::code{language=yaml showLineNumbers=true showCopyAction=true}
# Tenant: tenant-001 (Basic Tier)
apiVersion: kro.run/v1alpha1
kind: Tenant
metadata:
  name: tenant-001
  namespace: default
  labels:
    tenant-id: tenant-001
    tenant-tier: basic
    managed-by: kro
spec:
  # Tenant identification
  tenantId: tenant-001
  tenantName: "Tenant Basic 001"

  # Tier configuration
  tier: basic
  version: "latest"

  # Shared Resources Pool
  tenantPool: "pool-resources-001"
:::
::::

A few things to be noticed:
- The `kind` is now `Tenant` (defined by the `tenant-main` RGD)
- You set `tenant-tier: basic`, which tells the RGD router to create a `TenantBasicPackage`
- No `bucketName` or `tableName` needed. Instead, `tenantPool` is specified so the basic tier uses shared resources that are automatically discovered from the pool


## Onboard three basic tenants using GitOps:

:::code{language=bash showLineNumbers=true showCopyAction=true}
cp ~/environment/saas-workloads/examples/kro/tenant-basic-01.yaml ~/environment/saas-workloads/tenants/
cp ~/environment/saas-workloads/examples/kro/tenant-basic-02.yaml ~/environment/saas-workloads/tenants/
cp ~/environment/saas-workloads/examples/kro/tenant-basic-03.yaml ~/environment/saas-workloads/tenants/
:::


## Commit and Push to Git repository

Commit the tenant file to trigger the GitOps workflow:

:::code{language=bash showLineNumbers=true showCopyAction=true}
cd ~/environment/saas-workloads

git add tenants/
git commit -m "feat: onboard basic tenants"
git push origin main
:::

When you push, the following chain executes automatically:

1. **Argo CD** (control plane) detects the new file via webhook/polling
2. **Argo CD** syncs the `Tenant` CR to the data plane cluster
3. **kro** sees the new `Tenant` resource and processes `tenant-main` RGD
4. `tenant-main` creates the **Namespace** (`tenant-001`) and a **TenantBasicPackage** CR
5. kro processes `tenant-basic-package` RGD, which:
   - Discovers shared S3 bucket and DynamoDB table via `externalRef`
   - Creates **TenantIAMRole** (IAM Role, Policies, ServiceAccount, PodIdentityAssociation)
   - Creates **GamingApplication** (Deployment, Service, Ingress, ConfigMap)
6. Kubernetes schedules the pods (on Data Plane)
7. EKS Auto Mode provisions new nodes using Karpenter, if there aren't enough capacity to schedule the pods

Run the following command to trigger an Argo CD sync. This forces Argo CD to immediately pull the latest tenant configuration from Git and deploy the `Tenant` CR to the data plane cluster. The sync typically takes 2-3 minutes to complete as it reconciles all resources:

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl config use-context control-plane

# Trigger immediate sync and wait for healthy
until kubectl get application saas-data-plane-tenants -n argocd &>/dev/null; do sleep 3; done
kubectl patch applications.argoproj.io saas-data-plane-tenants -n argocd --type merge \
  -p '{"metadata":{"annotations":{"argocd.argoproj.io/refresh":"hard"}}}' 2>/dev/null || true
kubectl wait applications.argoproj.io saas-data-plane-tenants -n argocd \
  --for=jsonpath='{.status.health.status}'=Healthy \
  --timeout=300s
:::

Sample output:
:::code{showCopyAction=false showLineNumbers=false language=bash}
application.argoproj.io/saas-data-plane-tenants patched
application.argoproj.io/saas-data-plane-tenants condition met
:::

## Verify Resources on the Data Plane cluster

First, check the top-level Tenant instance status:

:::alert{type="info"}
**Provisioning Time:** Basic tier tenants usually reach Ready in 1-2 minutes each, and the three provision in parallel. Expect the combined wait below to finish in about 2 minutes, occasionally up to 4 if EKS Auto Mode has to add a node first.
:::

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl config use-context data-plane

until kubectl get tenant tenant-001 tenant-002 tenant-003 -n tenants &>/dev/null; do sleep 3; done
kubectl wait tenant/tenant-001 tenant/tenant-002 tenant/tenant-003 \
  -n tenants \
  --for=condition=Ready \
  --timeout=300s
:::

Sample output:
:::code{showCopyAction=false showLineNumbers=false language=bash}
tenant.kro.run/tenant-001 condition met
tenant.kro.run/tenant-002 condition met
tenant.kro.run/tenant-003 condition met
:::

::::expand{header="Troubleshooting: Tenant wait times out" defaultExpanded=false}
This only applies if a previous attempt was abandoned without running the :link[Cleanup]{href="/1000-cleanup"} module. Starting from a clean account, all three tenants reach Ready with no intervention.

First find which tenant is stuck:

:::code{language=bash showLineNumbers=false showCopyAction=true}
kubectl get tenant -n tenants
:::

A `Tenant` reports only that it is waiting on a child resource, so read the underlying reason off the ACK resources in that tenant's namespace:

:::code{language=bash showLineNumbers=false showCopyAction=true}
kubectl get roles.iam.services.k8s.aws,policies.iam.services.k8s.aws -n tenant-001 \
  -o custom-columns='KIND:.kind,NAME:.metadata.name,REASON:.status.conditions[?(@.type=="ACK.Terminal")].message'
:::

If the IAM role or policies exist from a previous run, you can expect `EntityAlreadyExists` in the `REASON` column. Delete the orphaned IAM resources, then delete the stuck ACK objects so kro recreates them:

:::code{language=bash showLineNumbers=false showCopyAction=true}
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# For each stuck tenant (replace TENANT_ID with tenant-001, tenant-002, etc.)
TENANT_ID=tenant-001

# Detach and delete IAM policies
for POLICY in "${TENANT_ID}-s3-policy" "${TENANT_ID}-dynamodb-policy" "${TENANT_ID}-bedrock-policy"; do
  POLICY_ARN="arn:aws:iam::${ACCOUNT_ID}:policy/${POLICY}"
  aws iam detach-role-policy --role-name "${TENANT_ID}-app-role" --policy-arn "$POLICY_ARN" 2>/dev/null
  aws iam delete-policy --policy-arn "$POLICY_ARN" 2>/dev/null
done

# Delete the IAM role
aws iam delete-role --role-name "${TENANT_ID}-app-role" 2>/dev/null

# Delete the stuck ACK resources to force kro to recreate them
kubectl delete policies.iam.services.k8s.aws "${TENANT_ID}-s3-policy" "${TENANT_ID}-dynamodb-policy" "${TENANT_ID}-bedrock-policy" -n ${TENANT_ID} 2>/dev/null
kubectl delete roles.iam.services.k8s.aws "${TENANT_ID}-app-role" -n ${TENANT_ID} 2>/dev/null
:::

Repeat for each stuck tenant, then re-run the `kubectl wait` command above.
::::

Verify the final state:

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl get tenant -n tenants
:::

Sample output:
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME         STATE    READY   AGE
tenant-001   ACTIVE   True    2m
tenant-002   ACTIVE   True    2m
tenant-003   ACTIVE   True    2m
:::

Check the TenantBasicPackage that was created by the tenant-main RGD:

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl get tenantbasicpackage -n tenant-001
:::

Sample output:
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME         STATE    READY   AGE
tenant-001   ACTIVE   True    90s
:::


Now verify all the downstream resources created for the basic tier tenant:

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl get tenantbasicpackage,gamingapplication,tenantiamrole,deployment,service,ingress,sa,configmap,roles.iam.services.k8s.aws,policies.iam.services.k8s.aws -n tenant-001 -o custom-columns="KIND:.kind,NAME:.metadata.name,STATUS:.status.conditions[0].type,READY:.status.conditions[0].status" 2>/dev/null
:::

Sample output:
:::code{showCopyAction=false showLineNumbers=false language=bash}
KIND                 NAME                         STATUS                   READY
TenantBasicPackage   tenant-001                   InstanceManaged          True
GamingApplication    tenant-001-main              InstanceManaged          True
TenantIAMRole        tenant-001-iam               InstanceManaged          True
Deployment           tenant-001-main              Available                True
Service              tenant-001-main              <none>                   <none>
Ingress              tenant-001-main              <none>                   <none>
ServiceAccount       default                      <none>                   <none>
ServiceAccount       tenant-001-sa                <none>                   <none>
ConfigMap            kube-root-ca.crt             <none>                   <none>
ConfigMap            tenant-001-main-config       <none>                   <none>
Role                 tenant-001-app-role          ACK.ReferencesResolved   True
Policy               tenant-001-bedrock-policy    ACK.LateInitialized      True
Policy               tenant-001-dynamodb-policy   ACK.LateInitialized      True
Policy               tenant-001-s3-policy         ACK.LateInitialized      True
:::

::alert[The `STATUS` column shows whichever ACK condition was reported first, so the exact value for the Role and Policy rows can differ between runs. What matters is that every row reports `True`.]{type="info"}

:::alert{type="info"}
**No dedicated S3 Bucket or DynamoDB Table**: Notice that unlike the `FullAppStack` from the previous section, the basic tier tenant does not create its own S3 bucket or DynamoDB table. Instead, it references the shared resources in the `pool-resources-001` namespace via `externalRef`. This is a key cost optimization for basic tier tenants.
:::

Verify the application pods are running:

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl get pods -n tenant-001
:::

Sample output:
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME                               READY   STATUS    RESTARTS   AGE
tenant-001-main-766cfbb47b-lx2jz   1/1     Running   0          90s
:::

Basic tier runs with **1 replica** and does not include an HPA scaling enabled.

## Verify Basic Tenants in Argo CD

In Argo CD click on the Application **saas-data-plane-tenants**, you should see the three basic tenants:

![Argo CD Application saas-data-plane-tenants](/static/images/300-tenant-tiering-onboarding/basic-tenants-argocd.png)

## Access the Application

Get the Ingress URL and test the application:

<!-- prettier-ignore-start -->
:::code{language=bash showLineNumbers=true showCopyAction=true}
export GAMING_URL=$(kubectl get ingress tenant-001-main -n tenant-001 -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
aws elbv2 wait load-balancer-available --load-balancer-arns $(aws elbv2 describe-load-balancers --query 'LoadBalancers[?DNSName==`'"$GAMING_URL"'`].LoadBalancerArn' --output text)
echo "Access the application URL: http://${GAMING_URL}"
:::
<!-- prettier-ignore-end -->

:::alert{type="info"}
**LoadBalancer Setup Time**: The ALB typically takes 2-3 minutes to become fully active.
:::

:::alert{type="warning"}
**Use the `http://` prefix**: this ALB serves plain HTTP on port 80 and has no TLS listener. If your browser upgrades the address to `https://`, the page hangs with no error, because the ALB security group drops port 443 without replying. Paste the full URL including `http://`. To confirm the application itself is healthy, run `curl -I http://${GAMING_URL}` from the terminal.
:::

Open the URL in your browser. You should see the gaming application running for the "Tenant 001" tenant.

::::expand{header="Troubleshooting: app errors with 169.254.170.23 is not a valid container metadata service hostname"}

If entering a player name (or any action that reads/writes data) fails with an error like `Failed to query leaderboard: 169.254.170.23 is not a valid container metadata service hostname`, the tenant pod cannot reach the **EKS Pod Identity agent** to obtain AWS credentials. The message is misleading, it is an AWS SDK fallback, not an SDK bug.

The usual cause is a missing cluster-scoped egress policy. Confirm both cluster network policies exist on the data plane:

:::code{language=bash showLineNumbers=false showCopyAction=true}
kubectl --context data-plane get clusternetworkpolicy
:::

You should see `allow-tenant-platform-egress` and `deny-cross-tenant-ingress`. The `allow-tenant-platform-egress` policy is what permits tenant pods to reach the Pod Identity agent (`169.254.170.23`) and DNS. If it is missing, restore `tenants/cluster-policies.yaml` in the `saas-workloads` repo (it is applied by the tenants ApplicationSet) and push, then re-run the command above until both policies appear.

::::

## What You Accomplished

From a single `Tenant` CR with `tier: basic`, kro orchestrated the creation of:

| Resource | Purpose |
|----------|---------|
| Namespace | Tenant isolation boundary |
| TenantBasicPackage | Tier-specific orchestration |
| GamingApplication | Application workload orchestration |
| TenantIAMRole | IAM and identity orchestration |
| Deployment (1 replica) | Application pods |
| Service | In-cluster networking |
| Ingress | External access via ALB |
| ConfigMap | Application configuration |
| IAM Role | AWS identity for the pod |
| IAM Policies (S3 + DynamoDB + Bedrock) | Scoped access to shared resources and the tier's AI model |
| ServiceAccount | Kubernetes identity |
| PodIdentityAssociation | Binds IAM Role to ServiceAccount |

All of this from one YAML file committed to Git. The shared S3 bucket and DynamoDB table were not created. They already exist in the `pool-resources-001` namespace (the tenant's `tenantPool`) and are referenced automatically.

Next, you'll see how a Pro tier tenant gets a very different set of resources from the same `Tenant` API.
