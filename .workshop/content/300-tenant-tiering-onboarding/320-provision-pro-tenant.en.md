---
title: "Onboard a Pro Tier Tenant"
weight: 320
---

In this exercise, you'll onboard a Pro tier tenant using the same `Tenant` API you used for the basic tier. The difference is entirely in what kro provisions behind the scenes, pro tenants get dedicated AWS resources, more replicas, autoscaling, and a dedicated Karpenter NodePool.


## The Pro Tier RGD Chain

The provisioning chain for pro tier looks like this:

```
Tenant CR (tier: pro)
  ↓
tenant-main RGD (routes to pro-package)
  ├── Creates Namespace
  └── Creates TenantProPackage
        ↓
      tenant-pro-package RGD
        ├── Creates dedicated S3 Bucket (in tenant namespace)
        ├── Creates dedicated DynamoDB Table (in tenant namespace)
        ├── Creates dedicated Karpenter NodePool
        ├── Creates TenantIAMRole → IAM Role, Policies (S3, DynamoDB, Bedrock), ServiceAccount, PodIdentityAssociation
        └── Creates GamingApplication → Deployment (3 replicas), Service, Ingress, ConfigMap, HPA
```

The key difference: instead of `externalRef` to shared resources, the pro tier RGD **creates** dedicated S3 buckets, DynamoDB table, and a Karpenter NodePool directly.


## Create the Pro Tier Tenant Configuration

Review the specification for a pro tenant below:

::::expand{header="(Click to Expand) Pro Tenant Instance" defaultExpanded=false}

:::code{language=yaml showLineNumbers=true showCopyAction=true}
# Tenant: tenant-004 (Pro Tier)
---
apiVersion: kro.run/v1alpha1
kind: Tenant
metadata:
  name: tenant-004
  namespace: default
  labels:
    tenant-id: tenant-004
    tenant-tier: pro
    managed-by: kro
spec:
  # Tenant identification
  tenantId: tenant-004
  tenantName: "Tenant Pro 004"

  # Tier configuration
  tier: pro
  version: "latest"

  # S3 bucket for tenant assets (avatars, game data)
  bucketName: tenant-004-assets

  # DynamoDB table (dedicated for pro tier)
  tableName: gaming-app-tenant-004
:::
::::

Compare this with the basic tier tenant file:
- Same `kind: Tenant` and same API
- `tier: pro` instead of `tier: basic`
- `bucketName` is required (dedicated S3 bucket, must be globally unique)
- `tableName` is required (dedicated DynamoDB table)

::alert[The pro tier blueprint derives the real DynamoDB table name from the tenant id, so the table AWS creates is `gaming-app-tenant-tenant-004` rather than the `tableName` value shown above. Use the derived name when you query the table with the AWS CLI later on this page.]{type="info"}

## Onboard the Pro tier tenant using GitOps:

:::code{language=bash showLineNumbers=true showCopyAction=true}
cp ~/environment/saas-workloads/examples/kro/tenant-pro-04.yaml ~/environment/saas-workloads/tenants/
:::


## Commit and Push to Code Commit repository

:::code{language=bash showLineNumbers=true showCopyAction=true}
cd ~/environment/saas-workloads

git add tenants/
git commit -m "feat: onboard tenant-004 (pro tier)"
git push origin main
:::

The GitOps flow is identical to the basic tier process, but this time kro creates significantly more resources including dedicated S3 buckets, DynamoDB tables, and a Karpenter NodePool.

Trigger the Argo CD sync now to pull the new tenant configuration from Git and deploy it to the data plane cluster. This takes 2-3 minutes as Argo CD reconciles all the pro tier resources:

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl config use-context control-plane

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

Verify the tenant resource reaches a ready state:

:::alert{type="info"}
**Provisioning Time:** Pro tier tenants take 2-4 minutes to reach Ready state as kro creates dedicated AWS resources (S3 bucket, DynamoDB table, Karpenter NodePool) in addition to IAM and application resources.
:::

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl config use-context data-plane

until kubectl get tenant tenant-004 -n tenants &>/dev/null; do sleep 3; done
kubectl wait tenant/tenant-004 -n tenants \
  --for=condition=Ready \
  --timeout=300s
:::

Sample output:
:::code{showCopyAction=false showLineNumbers=false language=bash}
tenant.kro.run/tenant-004 condition met
:::

::::expand{header="Troubleshooting: Pro tenant wait times out" defaultExpanded=false}
This only applies if a previous attempt was abandoned without running the :link[Cleanup]{href="/1000-cleanup"} module. Starting from a clean account, the pro tenant reaches Ready with no intervention.

A `Tenant` reports only that it is waiting on a child resource, so read the underlying reason off the ACK resources in the tenant namespace:

:::code{language=bash showLineNumbers=false showCopyAction=true}
kubectl get buckets.s3.services.k8s.aws,tables.dynamodb.services.k8s.aws,roles.iam.services.k8s.aws,policies.iam.services.k8s.aws -n tenant-004 \
  -o custom-columns='KIND:.kind,NAME:.metadata.name,REASON:.status.conditions[?(@.type=="ACK.Terminal")].message'
:::

If the S3 bucket, DynamoDB table or IAM resources exist from a previous run, the `REASON` column shows `Resource already exists` or `EntityAlreadyExists`. Delete the orphaned AWS resources, then delete the stuck ACK objects so kro recreates them:

:::code{language=bash showLineNumbers=false showCopyAction=true}
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# Delete existing S3 bucket
aws s3 rm s3://tenant-004-assets-${ACCOUNT_ID} --recursive 2>/dev/null
aws s3api delete-bucket --bucket tenant-004-assets-${ACCOUNT_ID} 2>/dev/null

# Delete existing DynamoDB table
aws dynamodb delete-table --table-name gaming-app-tenant-tenant-004 2>/dev/null

# Delete existing IAM resources
for POLICY in "tenant-004-s3-policy" "tenant-004-dynamodb-policy" "tenant-004-bedrock-policy"; do
  POLICY_ARN="arn:aws:iam::${ACCOUNT_ID}:policy/${POLICY}"
  aws iam detach-role-policy --role-name "tenant-004-app-role" --policy-arn "$POLICY_ARN" 2>/dev/null
  aws iam delete-policy --policy-arn "$POLICY_ARN" 2>/dev/null
done
aws iam delete-role --role-name "tenant-004-app-role" 2>/dev/null

# Delete stuck ACK resources to force kro to recreate them
kubectl delete buckets.s3.services.k8s.aws tenant-004-bucket -n tenant-004 2>/dev/null
kubectl delete tables.dynamodb.services.k8s.aws tenant-004-table -n tenant-004 2>/dev/null
kubectl delete policies.iam.services.k8s.aws tenant-004-s3-policy tenant-004-dynamodb-policy tenant-004-bedrock-policy -n tenant-004 2>/dev/null
kubectl delete roles.iam.services.k8s.aws tenant-004-app-role -n tenant-004 2>/dev/null
:::

Re-run the `kubectl wait` command above once kro has recreated the resources.
::::

Verify the final state:

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl get tenant tenant-004 -n tenants
:::

Sample output:
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME         STATE    READY   AGE
tenant-004   ACTIVE   True    2m
:::

Check the TenantProPackage:

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl get tenantpropackage -n tenant-004
:::

Sample output:
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME         STATE    READY   AGE
tenant-004   ACTIVE   True    90s
:::



Now verify all resources, notice the dedicated S3 bucket, DynamoDB table, and HPA that basic tier didn't have:

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl get tenantpropackage,gamingapplication,tenantiamrole,deployment,service,ingress,sa,configmap,hpa,buckets.s3.services.k8s.aws,tables.dynamodb.services.k8s.aws,roles.iam.services.k8s.aws \
  -n tenant-004 \
  -o custom-columns="KIND:.kind,NAME:.metadata.name,STATUS:.status.conditions[0].type,READY:.status.conditions[0].status" \
   2>/dev/null
:::

Sample output:
<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash highlightLines=12,13,14}
KIND                      NAME                     STATUS                   READY
TenantProPackage          tenant-004               InstanceManaged          True
GamingApplication         tenant-004-main          InstanceManaged          True
TenantIAMRole             tenant-004-iam           InstanceManaged          True
Deployment                tenant-004-main          Available                True
Service                   tenant-004-main          <none>                   <none>
Ingress                   tenant-004-main          <none>                   <none>
ServiceAccount            default                  <none>                   <none>
ServiceAccount            tenant-004-sa            <none>                   <none>
ConfigMap                 kube-root-ca.crt         <none>                   <none>
ConfigMap                 tenant-004-main-config   <none>                   <none>
HorizontalPodAutoscaler   tenant-004-main          AbleToScale              True
Bucket                    tenant-004-bucket        ACK.ResourceSynced       True
Table                     tenant-004-table         ACK.ResourceSynced       True
Role                      tenant-004-app-role      ACK.ReferencesResolved   True
:::
<!-- prettier-ignore-end -->

::alert[The `STATUS` column shows whichever ACK condition was reported first, so the exact value for the Bucket, Table and Role rows can differ between runs. What matters is that every row reports `True`.]{type="info"}

The dedicated Karpenter NodePool is a cluster-scoped resource, so it is not returned by the namespaced query above. Check it separately:

:::code{language=bash showLineNumbers=false showCopyAction=true}
kubectl get nodepool pro-tenant-004
:::

You can expect the pool created for this tenant:

:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME             NODECLASS   NODES   READY   AGE
pro-tenant-004   default     1       True    2m
:::

Check the running pods of the Pro Tenant

:::code{showCopyAction=true showLineNumbers=false language=bash}
# Pro tier: Pod replicas
kubectl get deployment -n tenant-004 -o custom-columns="TENANT:.metadata.labels.tenant-id,REPLICAS:.spec.replicas,READY:.status.readyReplicas"
:::

Sample output:
:::code{showCopyAction=false showLineNumbers=false language=bash}
TENANT       REPLICAS   READY
tenant-004   3          3
:::

Check the HPA (Horizontal Pod Autoscaling) enabled.

:::code{showCopyAction=true showLineNumbers=false language=bash}
# Pro tier has HPA
kubectl get hpa -n tenant-004
:::

Sample output:
<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME              REFERENCE                    TARGETS                        MINPODS   MAXPODS   REPLICAS   AGE
tenant-004-main   Deployment/tenant-004-main   cpu: 0%/70%, memory: 11%/80%   3         10        3          2m
:::
<!-- prettier-ignore-end -->

The HPA scales on both CPU and memory, and will not scale below the 3 replicas the Pro tier starts with.

Verify the dedicated AWS resources:

:::code{language=bash showLineNumbers=true showCopyAction=true}
# Dedicated S3 bucket (pro tier only)
aws s3api list-buckets | grep tenant-004

# Dedicated DynamoDB table (pro tier only)
aws dynamodb describe-table --table-name gaming-app-tenant-tenant-004 --query 'Table.TableName' --output text
:::

Check the compute ceiling on the dedicated Karpenter NodePool:

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl get nodepool pro-tenant-004 -o yaml | grep -A2 "limits:"
:::

You can expect the Pro tier limits:

:::code{showCopyAction=false showLineNumbers=false language=yaml}
  limits:
    cpu: "20"
    memory: 40Gi
:::

Karpenter will not provision more than 20 vCPU and 40Gi of memory for this tenant, which caps the blast radius of a runaway workload.

## Access the Application

<!-- prettier-ignore-start -->
:::code{language=bash showLineNumbers=true showCopyAction=true}
export GAMING_URL=$(kubectl get ingress tenant-004-main -n tenant-004 -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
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


Open the URL in your browser. You should see the gaming application running for the `Tenant Pro 004` tenant.

![Number Guessing Game running for Tenant Pro 004 with the analytics dashboard feature enabled](/static/images/300-tenant-tiering-onboarding/game-app-tenant-pro-analytics.png)

The Pro tenant has enabled the analytics dashboard feature, based on the `tier: pro` the gaming application use the feature flag approach to enable this feature.

## Compare the AI Game Host across tiers

Both tenants run the same container image, but the blueprint gives each tier a different Bedrock model for the AI Game Host. Check the model each tenant received from its ConfigMap-injected environment:

:::code{language=bash showLineNumbers=true showCopyAction=true}
# Basic tenant (onboarded earlier) uses Amazon Nova Micro
kubectl exec deploy/tenant-001-main -n tenant-001 -c gaming-app -- printenv BEDROCK_MODEL_ID

# Pro tenant uses Amazon Nova Lite
kubectl exec deploy/tenant-004-main -n tenant-004 -c gaming-app -- printenv BEDROCK_MODEL_ID
:::

You can expect the two tiers to resolve to different cross-Region inference profiles:

:::code{showCopyAction=false showLineNumbers=false language=bash}
us.amazon.nova-micro-v1:0
us.amazon.nova-lite-v1:0
:::

The `-c gaming-app` flag selects the application container, since each tenant pod also runs an OpenTelemetry sidecar.

Play a round in each tenant's UI and submit a wrong guess. The feedback under the guess input now comes from the AI Game Host instead of a plain "too high" or "too low". The Basic tenant returns a short one-fact clue from Nova Micro, while the Pro tenant returns a richer, riddle-style clue from Nova Lite. The guess count, score, and win detection are identical across tiers; only the clue wording differs, because the game outcome is always computed by the application, not the model.

![Pro tenant gameplay showing a rich, riddle-style AI Game Host clue generated by Amazon Nova Lite](/static/images/300-tenant-tiering-onboarding/game-app-pro-ai-clue.png)

:::alert{type="info"}
If a clue does not appear, the game falls back to the plain "too high" / "too low" text and play continues normally. This happens when the model is momentarily unavailable, and it never blocks a guess.
:::

## Key Takeaways

The power of this architecture: **one API, two completely different infrastructure patterns**. The `tenant-main` RGD's `includeWhen` conditions handle the routing, and the tier-specific RGDs handle the resource creation logic.

- Pro tier gets dedicated AWS resources (S3, DynamoDB), higher compute (3 replicas, more CPU/memory), autoscaling (HPA), and a dedicated Karpenter NodePool
- Basic tier optimizes cost by sharing AWS resources with IAM-enforced isolation
- Each tier gets a different Bedrock model for the AI Game Host (Nova Micro for Basic, Nova Lite for Pro), set in the blueprint with no application code change
- The entire provisioning is GitOps-driven, commit a YAML file, and kro + Argo CD handle the rest

