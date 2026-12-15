---
title: "Services Integration with ACK"
weight: 220
---

You've seen the gaming application work with mock data. Now it's time to add **real persistence** with AWS services. The gaming app needs an **Amazon DynamoDB** table for player profiles, game sessions, and the leaderboard, and an **Amazon S3** bucket for player avatars.

But how do we manage AWS resources from Kubernetes?

### The Traditional Approach (Without ACK)

Provisioning AWS resources usually means jumping out of Kubernetes: write Terraform or CloudFormation, run it from a CI pipeline, then copy the resulting ARNs and resource names back into Kubernetes manifests. Two tools, two state stores, two lifecycles to keep in sync. Forget to update one and you're left with orphaned resources or broken deployments.

### EKS Capabilities: Managed ACK

In this workshop, we're using **EKS Capabilities**, a managed service that simplifies running [ACK (AWS Controllers for Kubernetes)](https://aws-controllers-k8s.github.io/docs/) controllers. Instead of manually installing Helm charts and managing controller lifecycle, EKS Capabilities runs ACK in the **AWS-managed control plane**, not on your worker nodes:

- **Runs in EKS, not in your cluster**: ACK controllers run in the AWS-managed infrastructure, freeing cluster capacity for your workloads
- **No operational overhead**: AWS handles scaling, patching, and updates no controller pods to manage
- **Kubernetes-native interface**: You interact with ACK using standard `kubectl` commands and CRDs
- **Continuous reconciliation**: ACK detects and corrects drift between your desired state and actual AWS resources

When you enable the ACK capability on your EKS cluster, AWS makes the ACK Custom Resource Definitions (CRDs) available in your cluster. You can then create, update, and delete AWS resources by applying Kubernetes manifests, the controllers running in the AWS-managed control plane handle the actual provisioning.

![Diagram of ACK controllers running in AWS-managed infrastructure provisioning DynamoDB and S3 resources from Kubernetes manifests](/static/images/200-tenant-blueprints/services-integration-with-ack.png)

In this workshop, **ACK is already enabled** via EKS Capabilities when the infrastructure was provisioned.

You can verify the ACK CRDs are available in your cluster:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
# Ensure we're on data plane cluster
kubectl config use-context data-plane

# Check available ACK CRDs for S3, DynamoDB, IAM, and EKS
kubectl get crds | grep -E "(s3|dynamodb|iam|eks).services.k8s.aws"
:::
<!-- prettier-ignore-end -->

Sample output:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
backups.dynamodb.services.k8s.aws                                2026-02-04T14:00:57Z
buckets.s3.services.k8s.aws                                      2026-02-04T14:00:36Z
globaltables.dynamodb.services.k8s.aws                           2026-02-04T14:00:57Z
groups.iam.services.k8s.aws                                      2026-02-04T14:00:54Z
podidentityassociations.eks.services.k8s.aws                     2026-02-04T14:00:55Z
policies.iam.services.k8s.aws                                    2026-02-04T14:00:54Z
roles.iam.services.k8s.aws                                       2026-02-04T14:00:55Z
tables.dynamodb.services.k8s.aws                                 2026-02-04T14:00:57Z
:::
<!-- prettier-ignore-end -->

Your list will be longer than this excerpt. The ACK capability registers a CRD for every resource type it supports, around 19 for these four services. The four you use in this section are `tables.dynamodb`, `buckets.s3`, `policies.iam` / `roles.iam`, and `podidentityassociations.eks`.

## What We're Building

By the end of this section, the gaming application will be running with real AWS-backed storage. We'll do it in four steps:

1. Create the application namespace
2. Provision the **DynamoDB table** and **S3 bucket** with ACK
3. Create an **IAM Policy** (DynamoDB, S3, and Bedrock), **IAM Role** and a **Pod Identity Association** so the app can call AWS securely
4. Redeploy the gaming app with `DYNAMODB_TABLE`, `S3_BUCKET`, and the AI Game Host enabled so it switches off mock mode

### Provision the DynamoDB Table

The gaming app stores player profiles, game sessions, and leaderboard entries in a single DynamoDB table.

<!-- prettier-ignore-start -->
::::expand{header="(Click to Expand) DynamoDB Table Kubernetes YAML" defaultExpanded=false}

:::code{language=yaml showLineNumbers=true showCopyAction=true}
apiVersion: dynamodb.services.k8s.aws/v1alpha1
kind: Table
metadata:
  name: gaming-app-table
  namespace: gaming
  labels:
    app: gaming-app
spec:
  tableName: gaming-app-table
  attributeDefinitions:
    - attributeName: PK
      attributeType: S
    - attributeName: SK
      attributeType: S
    - attributeName: GSI1PK
      attributeType: S
    - attributeName: GSI1SK
      attributeType: S
    - attributeName: GSI2PK
      attributeType: S
    - attributeName: GSI2SK
      attributeType: S
  keySchema:
    - attributeName: PK
      keyType: HASH
    - attributeName: SK
      keyType: RANGE
  globalSecondaryIndexes:
    - indexName: LeaderboardIndex
      keySchema:
        - attributeName: GSI1PK
          keyType: HASH
        - attributeName: GSI1SK
          keyType: RANGE
      projection:
        projectionType: ALL
    - indexName: PlayerGamesIndex
      keySchema:
        - attributeName: GSI2PK
          keyType: HASH
        - attributeName: GSI2SK
          keyType: RANGE
      projection:
        projectionType: ALL
  billingMode: PAY_PER_REQUEST
  tags:
    - key: App
      value: gaming-app
:::

::::

Notice this is a **standard Kubernetes manifest**, the `dynamodb.services.k8s.aws/v1alpha1` API group is what tells ACK to reconcile this object into a real DynamoDB table.

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
# Create the DynamoDB Table
kubectl apply -f ~/environment/saas-workloads/examples/ack/gaming-dynamodb.yaml
:::
<!-- prettier-ignore-end -->

### Provision the S3 Bucket

<!-- prettier-ignore-start -->
::::expand{header="(Click to Expand) S3 Bucket Kubernetes YAML" defaultExpanded=false}

:::code{language=yaml showLineNumbers=true showCopyAction=true}
apiVersion: s3.services.k8s.aws/v1alpha1
kind: Bucket
metadata:
  name: gaming-app-bucket
  namespace: gaming
  labels:
    app: gaming-app
spec:
  name: gaming-app-bucket-${AWS_ACCOUNT_ID}
  tagging:
    tagSet:
      - key: App
        value: gaming-app
:::

::::
<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
# Create the S3 Bucket
envsubst < ~/environment/saas-workloads/examples/ack/gaming-s3.yaml | kubectl apply -f -
:::
<!-- prettier-ignore-end -->

### Verify the DynamoDB Table and S3 Bucket

ACK reports back into the resource `status` once AWS has acknowledged the create. Wait for both to become **ACTIVE** with `SYNCED=True` (this can take a couple of minutes):

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
echo "Waiting for DynamoDB Table to be created..."
kubectl wait --for=condition=ACK.ResourceSynced \
  tables.dynamodb.services.k8s.aws/gaming-app-table \
  -n gaming \
  --timeout=120s

echo "Waiting for S3 Bucket to be created..."
kubectl wait --for=condition=ACK.ResourceSynced \
  buckets.s3.services.k8s.aws/gaming-app-bucket \
  -n gaming \
  --timeout=120s

kubectl get -n gaming tables.dynamodb.services.k8s.aws/gaming-app-table
kubectl get -n gaming buckets.s3.services.k8s.aws/gaming-app-bucket
:::
<!-- prettier-ignore-end -->

Sample output:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
table.dynamodb.services.k8s.aws/gaming-app-table condition met
NAME               CLASS   STATUS   SYNCED   AGE
gaming-app-table           ACTIVE   True     3m34s
NAME                AGE
gaming-app-bucket   3m26s
:::
<!-- prettier-ignore-end -->

### Grant the App Access with IAM and Pod Identity

The DynamoDB table and S3 bucket exist, but the gaming app pod can't talk to them yet. We need an IAM identity it can assume.

We'll wire that up with three resources, all defined as Kubernetes manifests:

- **IAM Policy**: What the app is allowed to do (read/write items in the table, read/write avatars under the `avatars/` prefix in the bucket)
- **IAM Role**: The identity the app assumes, trusted by the EKS Pod Identity service
- **Pod Identity Association**: Binds the Kubernetes ServiceAccount to the IAM Role, pods using that ServiceAccount automatically receive scoped AWS credentials

First, set the variables that get substituted into the policy document:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
# Resource names from the ACK objects we just created
export DYNAMODB_TABLE_NAME=$(kubectl get table gaming-app-table -n gaming -o jsonpath='{.spec.tableName}')
export S3_BUCKET_NAME=$(kubectl get bucket gaming-app-bucket -n gaming -o jsonpath='{.spec.name}')

echo "AWS Account ID: $AWS_ACCOUNT_ID"
echo "AWS Region:     $AWS_REGION"
echo "DynamoDB Table: $DYNAMODB_TABLE_NAME"
echo "S3 Bucket:      $S3_BUCKET_NAME"
:::
<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->
::::expand{header="(Click to Expand) IAM Policy and Role Kubernetes YAML" defaultExpanded=false}

:::code{language=yaml showLineNumbers=true showCopyAction=true}
# IAM Policy (ACK) - Scoped access to the gaming app's AWS resources
apiVersion: iam.services.k8s.aws/v1alpha1
kind: Policy
metadata:
  name: gaming-app-policy
  namespace: gaming
  labels:
    app: gaming-app
spec:
  name: gaming-app-policy
  description: "Access policy for the gaming application's DynamoDB table, S3 bucket, and Bedrock (AI Game Host)"
  policyDocument: |
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "DynamoDBTableAccess",
          "Effect": "Allow",
          "Action": [
            "dynamodb:GetItem",
            "dynamodb:PutItem",
            "dynamodb:UpdateItem",
            "dynamodb:DeleteItem",
            "dynamodb:Query",
            "dynamodb:Scan",
            "dynamodb:DescribeTable"
          ],
          "Resource": [
            "arn:aws:dynamodb:${AWS_REGION}:${AWS_ACCOUNT_ID}:table/${DYNAMODB_TABLE_NAME}",
            "arn:aws:dynamodb:${AWS_REGION}:${AWS_ACCOUNT_ID}:table/${DYNAMODB_TABLE_NAME}/index/*"
          ]
        },
        {
          "Sid": "S3ObjectAccess",
          "Effect": "Allow",
          "Action": [
            "s3:GetObject",
            "s3:PutObject",
            "s3:DeleteObject"
          ],
          "Resource": "arn:aws:s3:::${S3_BUCKET_NAME}/avatars/*"
        },
        {
          "Sid": "S3BucketListAccess",
          "Effect": "Allow",
          "Action": "s3:ListBucket",
          "Resource": "arn:aws:s3:::${S3_BUCKET_NAME}",
          "Condition": {
            "StringLike": {
              "s3:prefix": ["avatars/*"]
            }
          }
        },
        {
          "Sid": "BedrockInvokeClaudeAndNova",
          "Effect": "Allow",
          "Action": "bedrock:InvokeModel",
          "Resource": [
            "arn:aws:bedrock:*::foundation-model/anthropic.claude-*",
            "arn:aws:bedrock:*::foundation-model/amazon.nova-*",
            "arn:aws:bedrock:*:${AWS_ACCOUNT_ID}:inference-profile/*.anthropic.claude-*",
            "arn:aws:bedrock:*:${AWS_ACCOUNT_ID}:inference-profile/*.amazon.nova-*"
          ]
        }
      ]
    }
---
# IAM Role (ACK) - Application identity for AWS access via EKS Pod Identity
apiVersion: iam.services.k8s.aws/v1alpha1
kind: Role
metadata:
  name: gaming-app-role
  namespace: gaming
  labels:
    app: gaming-app
spec:
  name: gaming-app-role
  description: "IAM role for the gaming application using EKS Pod Identity"
  # Required: ACK may only create roles that carry this boundary.
  permissionsBoundary: arn:aws:iam::${AWS_ACCOUNT_ID}:policy/saas-tenant-app-boundary
  assumeRolePolicyDocument: |
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Principal": {
            "Service": "pods.eks.amazonaws.com"
          },
          "Action": [
            "sts:AssumeRole",
            "sts:TagSession"
          ]
        }
      ]
    }
  policyRefs:
    - from:
        name: gaming-app-policy
  tags:
    - key: App
      value: gaming-app
:::

The **Policy** grants the app the DynamoDB actions it needs against the table (and its indexes), limits S3 access to objects under the `avatars/` prefix, and allows `bedrock:InvokeModel` on the Anthropic Claude and Amazon Nova models (and their cross-Region inference profiles) used by the AI Game Host. The region and inference-profile prefix are wildcarded because a cross-Region profile can route the request to any Region, and this lets you point the AI Game Host at any Claude or Nova model without editing the policy.

The **Role** trusts the EKS Pod Identity service (`pods.eks.amazonaws.com`), so pods that use a bound ServiceAccount can assume it without managing long-lived credentials. Instead of inlining the policy document, the role uses `policyRefs` to attach the Policy resource by name. ACK handles the attachment automatically and keeps the two resources loosely coupled.

::::
<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
# Create IAM Policy and Role and wait for AWS to provision them
envsubst < ~/environment/saas-workloads/examples/ack/gaming-iam.yaml | kubectl apply -f -

echo "Waiting for IAM Policy to be created..."
kubectl wait --for=condition=ACK.ResourceSynced \
  policy.iam.services.k8s.aws/gaming-app-policy \
  -n gaming \
  --timeout=120s

echo "Waiting for IAM Role to be created..."
kubectl wait --for=condition=ACK.ResourceSynced \
  role.iam.services.k8s.aws/gaming-app-role \
  -n gaming \
  --timeout=120s
:::
<!-- prettier-ignore-end -->

Sample output:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
policy.iam.services.k8s.aws/gaming-app-policy created
role.iam.services.k8s.aws/gaming-app-role created
policy.iam.services.k8s.aws/gaming-app-policy condition met
role.iam.services.k8s.aws/gaming-app-role condition met
:::
<!-- prettier-ignore-end -->

Now create the Pod Identity Association that ties it to the IAM Role:

<!-- prettier-ignore-start -->
::::expand{header="(Click to Expand) Pod Identity Kubernetes YAML" defaultExpanded=false}

:::code{language=yaml showLineNumbers=true showCopyAction=true}
# EKS Pod Identity Association (ACK) — binds the ServiceAccount to the IAM Role
apiVersion: eks.services.k8s.aws/v1alpha1
kind: PodIdentityAssociation
metadata:
  name: gaming-app-pod-identity
  namespace: gaming
  labels:
    app: gaming-app
spec:
  clusterName: saas-data-plane
  namespace: gaming
  serviceAccount: gaming-app-sa
  roleRef:
    from:
      name: gaming-app-role

:::

::::
<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
# Apply Pod Identity and wait for AWS to provision it
kubectl apply -f ~/environment/saas-workloads/examples/ack/gaming-pod-identity.yaml

echo "Waiting for Pod Identity to be created..."
kubectl wait --for=condition=ACK.ResourceSynced \
  podidentityassociations.eks.services.k8s.aws/gaming-app-pod-identity \
  -n gaming \
  --timeout=120s
:::
<!-- prettier-ignore-end -->

Sample output:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
podidentityassociation.eks.services.k8s.aws/gaming-app-pod-identity created
Waiting for Pod Identity to be created...
podidentityassociation.eks.services.k8s.aws/gaming-app-pod-identity condition met
:::
<!-- prettier-ignore-end -->

The `gaming-app-sa` ServiceAccount already exists from the mock deployment in the previous section, so only the association itself is created here.

### Redeploy the App with Real AWS Storage

Now we redeploy the gaming app, same image as before, but this time the deployment uses the `gaming-app-sa` ServiceAccount and sets `DYNAMODB_TABLE`, `S3_BUCKET`, and the AI Game Host variables. Recall from the previous section that when those variables are set, the application stops using in-memory mock data and starts talking to AWS instead, and the AI Game Host turns on now that the pod can call Bedrock.

:::alert{type="warning"}
**IAM propagation delay**: Pod Identity associations and IAM role permissions are eventually consistent. After the association reports `condition met`, it can still take a few seconds for the credentials to be usable by a newly started pod. If the app starts before propagation completes, you may see `AccessDenied` errors in the logs. The `kubectl wait` step above plus the readiness probe give AWS time to propagate; if you do hit a transient permission error, restart the pod with `kubectl rollout restart deployment/gaming-app -n gaming` and it will pick up working credentials.
:::

<!-- prettier-ignore-start -->
::::expand{header="(Click to Expand) Gaming App Kubernetes YAML" defaultExpanded=false}

:::code{language=yaml showLineNumbers=true showCopyAction=true highlightLines=51-55}
# Gaming application — integrated with AWS DynamoDB and S3 via ACK + Pod Identity
apiVersion: v1
kind: Namespace
metadata:
  name: gaming
  labels:
    app: gaming-app
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: gaming-app-sa
  namespace: gaming
  labels:
    app: gaming-app
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gaming-app
  namespace: gaming
  labels:
    app: gaming-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: gaming-app
  template:
    metadata:
      labels:
        app: gaming-app
    spec:
      serviceAccountName: gaming-app-sa
      containers:
        - name: gaming-app
          image: ${GAMING_APP_IMAGE}
          ports:
            - containerPort: 8080
              name: http
              protocol: TCP
          env:
            # Application settings
            - name: PORT
              value: "8080"
            - name: NODE_ENV
              value: "development"
            - name: AWS_REGION
              value: "${AWS_REGION}"

            # AWS resources created via ACK — switches the app off mock mode
            - name: DYNAMODB_TABLE
              value: "${DYNAMODB_TABLE_NAME}"
            - name: S3_BUCKET
              value: "${S3_BUCKET_NAME}"
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 200m
              memory: 256Mi
          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 30
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 10
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 3
---
apiVersion: v1
kind: Service
metadata:
  name: gaming-app
  namespace: gaming
  labels:
    app: gaming-app
spec:
  type: ClusterIP
  selector:
    app: gaming-app
  ports:
    - port: 80
      targetPort: 8080
      protocol: TCP
      name: http
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: gaming-app
  namespace: gaming
  labels:
    app: gaming-app
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: gaming-app
                port:
                  number: 80

:::

::::
<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
# Make sure the image variable is set
export GAMING_APP_IMAGE="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/saas-gaming-app:latest"

# AI Game Host model — Amazon Nova Micro (fast, low cost). Nova is a first-party
# Amazon model that is auto-enabled (no AWS Marketplace subscription), so it is
# available immediately on freshly provisioned accounts. The us.* cross-Region
# inference profile routes the request across the US Regions inside Bedrock.
export BEDROCK_MODEL_ID="us.amazon.nova-micro-v1:0"

# Deploy the gaming app and wait for it to be ready
envsubst < ~/environment/saas-workloads/examples/app/gaming-aws.yaml | kubectl apply -f -

kubectl rollout status deployment/gaming-app -n gaming --timeout=120s
kubectl get pods -n gaming
:::
<!-- prettier-ignore-end -->

Sample output:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
namespace/gaming unchanged
serviceaccount/gaming-app-sa unchanged
deployment.apps/gaming-app configured
service/gaming-app unchanged
ingress.networking.k8s.io/gaming-app unchanged
Waiting for deployment "gaming-app" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "gaming-app" rollout to finish: 1 old replicas are pending termination...
deployment "gaming-app" successfully rolled out
NAME                          READY   STATUS      RESTARTS   AGE
gaming-app-7445878f57-j9mcd   0/1     Completed   0          7m19s
gaming-app-79698b68fc-jvkpp   1/1     Running     0          26s
:::
<!-- prettier-ignore-end -->

You can also tail the logs to confirm the app picked up the AWS configuration like the dynamodb table `gaming-app-table`:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl logs -n gaming deploy/gaming-app -c gaming-app | grep "Table Config"
:::
<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
[Table Config] Using explicit table: gaming-app-table
[Table Config] Using explicit table: gaming-app-table
[Table Config] Using explicit table: gaming-app-table
..
:::
<!-- prettier-ignore-end -->

## Access the Application

Get the application URL:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
export GAMING_URL=$(kubectl get ingress gaming-app -n gaming -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
aws elbv2 wait load-balancer-available --load-balancer-arns $(aws elbv2 describe-load-balancers --query 'LoadBalancers[?DNSName==`'"$GAMING_URL"'`].LoadBalancerArn' --output text)
echo "Access the application URL: http://${GAMING_URL}"
:::
<!-- prettier-ignore-end -->

:::alert{type="warning"}
**Use the `http://` prefix**: this ALB serves plain HTTP on port 80 and has no TLS listener. If your browser upgrades the address to `https://`, the page hangs with no error, because the ALB security group drops port 443 without replying. Paste the full URL including `http://`. To confirm the application itself is healthy, run `curl -I http://${GAMING_URL}` from the terminal.
:::

**Play a Game with a different Avatar image:**
- Open the URL in your browser
- Click on the Avatar image on the top right and select a different one
- Click "New Game" and play the game, see if you can win this time

Unlike the mock-data run, the data you generate now lives in DynamoDB and S3, and it can survive a pod restart.

The configuration warnings from the mock-data run are gone, and the **AI Game Host** is now active. Submit a guess and, instead of a plain "too high" or "too low", you'll get a natural-language clue generated by Amazon Bedrock. If Bedrock is ever slow or unavailable the game falls back to the plain feedback, so play is never blocked.

![Gaming app in AWS mode showing the AI Game Host badge and a Bedrock-generated clue in place of the plain higher/lower feedback](/static/images/200-tenant-blueprints/game-app-ack-ai.png)

You can confirm the AI Game Host picked up its configuration from the pod environment:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl exec -n gaming deploy/gaming-app -c gaming-app -- printenv AI_HOST_ENABLED

kubectl exec -n gaming deploy/gaming-app -c gaming-app -- printenv BEDROCK_MODEL_ID
:::
<!-- prettier-ignore-end -->

You can expect the AI Game Host to be enabled, on the Nova Micro inference profile. Each command prints just the value:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
true
us.amazon.nova-micro-v1:0
:::
<!-- prettier-ignore-end -->

:::alert{type="info"}
The AI Game Host is model-agnostic. It calls Bedrock through the [Converse API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html), so you can point `BEDROCK_MODEL_ID` at any Claude or Nova model the policy allows (for example `global.anthropic.claude-haiku-4-5-20251001-v1:0`) without changing application code.
:::
## Verify Data in AWS Resources

After playing some games, verify that data is being stored in DynamoDB and S3.

### Check DynamoDB Table Data

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
export DYNAMODB_TABLE_NAME=$(kubectl get table gaming-app-table -n gaming -o jsonpath='{.spec.tableName}')

# Show a sample player record
aws dynamodb scan \
  --table-name ${DYNAMODB_TABLE_NAME} \
  --filter-expression "contains(PK, :pk)" \
  --expression-attribute-values '{":pk":{"S":"#PLAYER#"}}' \
  --query "Items[0]" \
  --output table
:::
<!-- prettier-ignore-end -->

You can expect a player profile item, keyed by tenant and player:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
----------------------------------------------
|                    Scan                    |
+--------------------------------------------+
||                  GSI1PK                  ||
|+---+--------------------------------------+|
||  S|  TENANT#anycompany-01#LEADERBOARD    ||
|+---+--------------------------------------+|
||                    PK                    ||
|+---+--------------------------------------+|
||  S|  TENANT#anycompany-01#PLAYER#alice   ||
|+---+--------------------------------------+|
||                    SK                    ||
|+---+--------------------------------------+|
||  S|  PROFILE                             ||
|+---+--------------------------------------+|
:::
<!-- prettier-ignore-end -->

The `PK` value carries the tenant id, which is the partition-key prefix that later enforces data isolation between tenants.

### Check S3 Bucket Data

Avatars are only written to S3 when a player selects one, so change your avatar in the UI before running this if you have not already.

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
export S3_BUCKET_NAME=$(kubectl get bucket gaming-app-bucket -n gaming -o jsonpath='{.spec.name}')

# List uploaded avatars
aws s3 ls s3://${S3_BUCKET_NAME}/avatars/ --recursive
:::
<!-- prettier-ignore-end -->

Each selection is stored under a per-tenant, per-player prefix:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
2026-02-04 14:37:37          4 avatars/anycompany-01/alice/avatar.txt
:::
<!-- prettier-ignore-end -->

If the command returns nothing, no avatar has been selected yet. That is not an error, and the IAM policy you created only permits access under this `avatars/` prefix.

## Clean Up

Delete everything created in this section:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
# Empty the S3 bucket before deleting it (S3 won't delete a non-empty bucket)
aws s3 rm s3://${S3_BUCKET_NAME} --recursive

# Delete the namespace — this removes the Deployment, Service, Ingress,
# ServiceAccount, ACK Table, Bucket, IAM Policy/Role and Pod Identity Association
kubectl delete namespace gaming
:::
<!-- prettier-ignore-end -->

## Next Steps

You've seen how ACK turns AWS resource provisioning into a `kubectl apply` away, one tool, one source of truth, one lifecycle. That's powerful for a single application, but right now everything is hand-wired: a few YAML files for the app, a few more for IAM, another for Pod Identity. Doing this once is fine. Doing it for every new customer of a SaaS platform is not.

In the next section, we'll use **kro (Kubernetes Resource Orchestrator)** to package all of these resources into a reusable blueprint.
