---
title: "Streamlining Blueprints with kro"
weight: 230
---

## Kubernetes Resource Orchestration

In the previous section you provisioned the gaming application's AWS resources with ACK and wired everything together by hand: a namespace, a DynamoDB table, an S3 bucket, an IAM policy, an IAM role, a Pod Identity Association, a ServiceAccount, and finally the Deployment, Service, and Ingress. That's eight-plus manifests applied in the right order, with names and ARNs that have to line up across all of them.

Doing that once is manageable. But the moment you want to stand up the same stack again a second environment, a fresh copy, or eventually a new customer you're copying and editing that whole pile of YAML and hoping nothing drifts out of sync. How do you orchestrate all these resources as a single, repeatable unit?

#### EKS Capabilities: Managed kro

In this workshop, we're using **EKS Capabilities** to run [kro (Kubernetes Resource Orchestrator)](https://kro.run), a tool that transforms complex multi-resource deployments into simple, reusable blueprints. Instead of managing individual resources, kro lets you define ResourceGraphDefinitions (RGDs) that orchestrate an entire application stack as one object.

As an EKS Capability, kro runs in the **AWS-managed control plane** not on your worker nodes:

- **Runs in EKS, not in your cluster**: kro runs on AWS-managed infrastructure, freeing cluster capacity for your workloads
- **No operational overhead**: AWS handles scaling, patching, and updates, no controller pods to manage
- **Blueprint-Based**: Define the application stack once as a ResourceGraphDefinition, reuse it for every deployment
- **Dependency Management**: kro automatically handles resource creation order
- **Single source of truth**: One custom resource drives the whole graph instead of a folder full of manifests

When you enable the kro capability on your EKS cluster, AWS makes the `ResourceGraphDefinition` CRD available in your cluster. You define blueprints using `kubectl apply`, and kro running in the AWS-managed control plane watches for instances of those blueprints and orchestrates the creation of all child resources.

In this workshop, **kro is already enabled** via EKS Capabilities when the infrastructure was provisioned. Confirm the `ResourceGraphDefinition` CRD is available:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl config use-context data-plane

kubectl get crds | grep resourcegraphdefinitions.kro.run
:::
<!-- prettier-ignore-end -->

You can expect a single CRD, with the timestamp of when the capability registered it:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
resourcegraphdefinitions.kro.run                     2026-02-04T14:00:31Z
:::
<!-- prettier-ignore-end -->

::alert[A broader `kubectl get crds | grep kro` also returns a CRD for each tenant blueprint the platform team already published, such as `tenants.kro.run` and `tenantbasicpackages.kro.run`. You will look at those in the next module.]{type="info"}

## The kro Solution: App Stack Orchestration

kro addresses this challenge through [ResourceGraphDefinitions](https://kro.run/docs/concepts/rgd/overview), reusable blueprints that orchestrate multi-resource deployments as a single unit.

![RGD Blueprint](/static/images/200-tenant-blueprints/full-app-stack-kro.png)

1. The FullAppStack ResourceGraphDefinition (RGD) is applied to the cluster and kro registers the new FullAppStack Custom Resource Definition (CRD).

2. A FullAppStack instance (e.g., gaming-app) is created as a Custom Resource in the cluster.

3. kro detects the Custom Resource and orchestrates the resource graph, resolving dependencies and creating resources in order: S3 Bucket and DynamoDB Table, then IAM Policies, followed by the IAM Role (referencing the policy ARNs), ServiceAccount, and Pod Identity Association (referencing the Role ARN).

4. ACK picks up the AWS-managed resources and provisions the actual S3 bucket, DynamoDB table, IAM role with attached policies, and Pod Identity binding in AWS.

5. Simultaneously, kro creates the Kubernetes Deployment, Service, and Ingress in the correct order, respecting dependencies across resources. The Pod uses the ServiceAccount linked via Pod Identity for secure, scoped AWS access.

6. Once all resources are healthy, the FullAppStack instance transitions to ACTIVE / Ready=True and the gaming application is up and running, accessible via the ALB Ingress URL.

### Deploy the Application Blueprint

The blueprint bundles the resources you created by hand in the ACK section, namespace, S3 bucket, DynamoDB table, IAM policies and role, ServiceAccount, Pod Identity Association, ConfigMap, Deployment, Service, and Ingress, into one ResourceGraphDefinition. The instance only has to supply a handful of values like the bucket name, table name, and version.

::alert[This blueprint deliberately leaves out the Bedrock permissions and the AI Game Host variables so it stays focused on orchestration. The app will run against real DynamoDB and S3 but report the AI Game Host as unavailable. The tenant blueprints in the next module put it back, provisioned per tier.]{type="info"}

##### Review the ResourceGraphDefinition:

::::expand{header="(Click to Expand) full-app-stack RGD YAML" defaultExpanded=false}

:::code{language=yaml showLineNumbers=true showCopyAction=true}
apiVersion: kro.run/v1alpha1
kind: ResourceGraphDefinition
metadata:
  name: full-app-stack
  namespace: default
spec:
  schema:
    apiVersion: v1alpha1
    kind: FullAppStack
    group: kro.run
    spec:
      # Optional namespace; if empty, the instance name is used as the namespace
      namespace: string
      # Application version to deploy
      version: string | default="latest"
      # Number of replicas
      replicas: integer | default=1
      # Container port
      containerPort: integer | default=8080
      # Service port
      servicePort: integer | default=80
      # S3 bucket name
      bucketName: string | required=true
      # DynamoDB table name
      tableName: string | required=true
      # ALB scheme - internet-facing or internal
      albScheme: string | default="internet-facing" enum="internet-facing,internal"

  resources:
    # kro Info
    # This is a reference to an existing ConfigMap in the cluster
    - id: kroConfig
      externalRef:
        apiVersion: v1
        kind: ConfigMap
        metadata:
          name: kro-config
          namespace: default
    - id: appnamespace
      template:
        apiVersion: v1
        kind: Namespace
        metadata:
          name: '${schema.spec.?namespace.orValue("") != "" ? schema.spec.?namespace.orValue("") : schema.metadata.name}'

    # ConfigMap for application configuration
    - id: configmap
      template:
        apiVersion: v1
        kind: ConfigMap
        metadata:
          name: ${schema.metadata.name}-config
          namespace: ${appnamespace.metadata.name}
          labels:
            app: ${schema.metadata.name}
            managed-by: kro
        data:
          PORT: ${string(schema.spec.containerPort)}
          S3_BUCKET: ${s3Bucket.spec.name}
          DYNAMODB_TABLE: ${database.spec.tableName}
          AWS_REGION: ${kroConfig.data.region}
          NODE_ENV: "production"
          AWS_STS_REGIONAL_ENDPOINTS: regional
          AWS_CONTAINER_CREDENTIALS_FULL_URI: http://169.254.170.23/v1/credentials
          AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE: /var/run/secrets/pods.eks.amazonaws.com/serviceaccount/eks-pod-identity-token

    # Service for the gaming application
    - id: service
      template:
        apiVersion: v1
        kind: Service
        metadata:
          name: ${schema.metadata.name}
          namespace: ${appnamespace.metadata.name}
          labels:
            app: ${schema.metadata.name}
            managed-by: kro
        spec:
          type: ClusterIP
          selector:
            app: ${schema.metadata.name}
          ports:
            - port: ${schema.spec.servicePort}
              targetPort: ${schema.spec.containerPort}
              protocol: TCP
              name: http

    # Ingress for external access
    - id: ingress
      template:
        apiVersion: networking.k8s.io/v1
        kind: Ingress
        metadata:
          name: ${schema.metadata.name}
          namespace: ${appnamespace.metadata.name}
          labels:
            app: ${schema.metadata.name}
            managed-by: kro
          annotations:
            alb.ingress.kubernetes.io/scheme: ${schema.spec.albScheme}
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
                        name: ${schema.metadata.name}
                        port:
                          number: ${schema.spec.servicePort}

    # S3 Bucket for application assets
    - id: s3Bucket
      readyWhen:
        - ${s3Bucket.status.conditions.exists(x, x.type == 'ACK.ResourceSynced' && x.status == "True")}
      template:
        apiVersion: s3.services.k8s.aws/v1alpha1
        kind: Bucket
        metadata:
          name: ${schema.metadata.name}-bucket
          namespace: ${appnamespace.metadata.name}
          labels:
            app: ${schema.metadata.name}
        spec:
          name: ${schema.spec.bucketName}-${kroConfig.data.account_id}
          tagging:
            tagSet:
              - key: ManagedBy
                value: kro

    - id: database
      readyWhen:
        - ${database.status.conditions.exists(x, x.type == 'ACK.ResourceSynced' && x.status == "True")}
      template:
        apiVersion: dynamodb.services.k8s.aws/v1alpha1
        kind: Table
        metadata:
          name: gaming-table
          namespace: ${appnamespace.metadata.name}
          labels:
            app: ${schema.metadata.name}
            managed-by: kro
        spec:
          tableName: ${schema.spec.tableName}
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
            - key: ManagedBy
              value: kro

    # IAM Role for the application (Pod Identity)
    - id: iamRole
      template:
        apiVersion: iam.services.k8s.aws/v1alpha1
        kind: Role
        metadata:
          name: ${schema.metadata.name}-app-role
          namespace: ${appnamespace.metadata.name}
          labels:
            app: ${schema.metadata.name}
            managed-by: kro
        spec:
          name: ${schema.metadata.name}-app-role
          description: "IAM role for the ${schema.metadata.name} application with EKS Pod Identity"
          # Required: ACK may only create roles that carry this boundary.
          permissionsBoundary: arn:aws:iam::${kroConfig.data.account_id}:policy/saas-tenant-app-boundary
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
          policies:
            - ${s3Policy.status.ackResourceMetadata.arn}
            - ${dynamodbPolicy.status.ackResourceMetadata.arn}
          tags:
            - key: ManagedBy
              value: kro

    # IAM Policy for S3 access
    - id: s3Policy
      template:
        apiVersion: iam.services.k8s.aws/v1alpha1
        kind: Policy
        metadata:
          name: ${schema.metadata.name}-s3-policy
          namespace: ${appnamespace.metadata.name}
          labels:
            app: ${schema.metadata.name}
            managed-by: kro
        spec:
          name: ${schema.metadata.name}-s3-policy
          description: "S3 access policy for the ${schema.metadata.name} application"
          policyDocument: |
            {
              "Version": "2012-10-17",
              "Statement": [
                {
                  "Effect": "Allow",
                  "Action": [
                    "s3:GetObject",
                    "s3:PutObject",
                    "s3:DeleteObject",
                    "s3:ListBucket"
                  ],
                  "Resource": [
                    "arn:aws:s3:::${s3Bucket.spec.name}",
                    "arn:aws:s3:::${s3Bucket.spec.name}/*"
                  ]
                }
              ]
            }
          tags:
            - key: ManagedBy
              value: kro

    # IAM Policy for DynamoDB access
    - id: dynamodbPolicy
      template:
        apiVersion: iam.services.k8s.aws/v1alpha1
        kind: Policy
        metadata:
          name: ${schema.metadata.name}-dynamodb-policy
          namespace: ${appnamespace.metadata.name}
          labels:
            app: ${schema.metadata.name}
            managed-by: kro
        spec:
          name: ${schema.metadata.name}-dynamodb-policy
          description: "DynamoDB access policy for the ${schema.metadata.name} application"
          policyDocument: |
            {
              "Version": "2012-10-17",
              "Statement": [
                {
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
                    "arn:aws:dynamodb:${kroConfig.data.region}:${kroConfig.data.account_id}:table/${schema.spec.tableName}",
                    "arn:aws:dynamodb:${kroConfig.data.region}:${kroConfig.data.account_id}:table/${schema.spec.tableName}/index/*"
                  ]
                }
              ]
            }
          tags:
            - key: ManagedBy
              value: kro

    # ServiceAccount for the application (Pod Identity)
    - id: serviceaccount
      template:
        apiVersion: v1
        kind: ServiceAccount
        metadata:
          name: ${schema.metadata.name}-sa
          namespace: ${appnamespace.metadata.name}
          labels:
            app: ${schema.metadata.name}
            managed-by: kro

    # EKS Pod Identity Association
    - id: podIdentityAssociation
      readyWhen:
        - ${podIdentityAssociation.status.conditions.exists(x, x.type == 'ACK.ResourceSynced' && x.status == "True")}
      template:
        apiVersion: eks.services.k8s.aws/v1alpha1
        kind: PodIdentityAssociation
        metadata:
          name: ${schema.metadata.name}-pod-identity
          namespace: ${appnamespace.metadata.name}
          labels:
            app: ${schema.metadata.name}
            managed-by: kro
        spec:
          clusterName: saas-data-plane
          namespace: ${appnamespace.metadata.name}
          serviceAccount: ${serviceaccount.metadata.name}
          roleARN: ${iamRole.status.ackResourceMetadata.arn}

    # Deployment for the gaming application
    - id: deployment
      readyWhen:
        - ${deployment.status.availableReplicas > 0}
        - ${deployment.status.conditions.exists(c, c.type == "Available" && c.status == "True")}
      template:
        apiVersion: apps/v1
        kind: Deployment
        metadata:
          name: ${schema.metadata.name}
          namespace: ${appnamespace.metadata.name}
          labels:
            app: ${schema.metadata.name}
            managed-by: kro
        spec:
          replicas: ${schema.spec.replicas}
          selector:
            matchLabels:
              app: ${schema.metadata.name}
          template:
            metadata:
              labels:
                app: ${schema.metadata.name}
            spec:
              serviceAccountName: ${podIdentityAssociation.spec.serviceAccount}
              containers:
                - name: gaming-app
                  image: ${kroConfig.data.ecr_repo}:${schema.spec.version}
                  ports:
                    - containerPort: ${schema.spec.containerPort}
                      name: http
                      protocol: TCP
                  envFrom:
                    - configMapRef:
                        name: ${schema.metadata.name}-config
                  resources:
                    requests:
                      cpu: "100m"
                      memory: "128Mi"
                    limits:
                      cpu: "500m"
                      memory: "512Mi"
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
                  volumeMounts:
                    - mountPath: /var/run/secrets/pods.eks.amazonaws.com/serviceaccount
                      name: eks-pod-identity-token
                      readOnly: true
              volumes:
                - name: eks-pod-identity-token
                  projected:
                    defaultMode: 420
                    sources:
                      - serviceAccountToken:
                          audience: pods.eks.amazonaws.com
                          expirationSeconds: 80742
                          path: eks-pod-identity-token
:::

::::

##### Create the ResourceGraphDefinition:

Make sure your `kubectl` context is on the data plane cluster, then apply the blueprint:

<!-- prettier-ignore-start -->
:::code{language=bash showLineNumbers=false showCopyAction=true}
kubectl config use-context data-plane

kubectl apply -f ~/environment/saas-workloads/examples/kro/full-app-stack.yaml
:::
<!-- prettier-ignore-end -->

You can expect the blueprint to be registered:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
resourcegraphdefinition.kro.run/full-app-stack created
:::
<!-- prettier-ignore-end -->

Verify the RGD is Active before creating an instance:

<!-- prettier-ignore-start -->
:::code{language=bash showLineNumbers=false showCopyAction=true}
kubectl wait rgd full-app-stack --for=jsonpath='{.status.state}'=Active --timeout=60s

kubectl get rgd full-app-stack -o custom-columns='NAME:.metadata.name,KIND:.spec.schema.kind,STATE:.status.state,ORDER:.status.topologicalOrder'
:::
<!-- prettier-ignore-end -->

The `ORDER` column is the dependency graph kro resolved, and it is the order in which resources get created:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME             KIND           STATE    ORDER
full-app-stack   FullAppStack   Active   [kroConfig appnamespace service ingress s3Bucket database configmap s3Policy dynamodbPolicy iamRole serviceaccount podIdentityAssociation deployment]
:::
<!-- prettier-ignore-end -->

##### Create the FullAppStack Instance:

With the blueprint registered, deploying the entire gaming stack is now a single, compact custom resource. Notice how few values it carries compared to the dozen manifests it replaces.

::::expand{header="(Click to Expand) Resources Instance YAML" defaultExpanded=false}

<!-- prettier-ignore-start -->
:::code{language=yaml showLineNumbers=true showCopyAction=true}
apiVersion: kro.run/v1alpha1
kind: FullAppStack
metadata:
  name: gaming-app
  namespace: default
  labels:
    app: gaming-app
    managed-by: kro
spec:
  version: "latest"
  bucketName: gaming-app-assets
  tableName: gaming-app-table
  albScheme: internet-facing
:::
<!-- prettier-ignore-end -->

::::

Create the application stack:

<!-- prettier-ignore-start -->
:::code{language=bash showLineNumbers=false showCopyAction=true}
kubectl apply -f ~/environment/saas-workloads/examples/kro/gaming-app-stack.yaml
:::
<!-- prettier-ignore-end -->

You can expect the instance to be created:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
fullappstack.kro.run/gaming-app created
:::
<!-- prettier-ignore-end -->

Confirm the FullAppStack instance `gaming-app` reaches a ready state:

:::alert{type="info"}
**Provisioning Time:** This step takes 3-5 minutes as kro orchestrates the creation of all resources (S3 bucket, DynamoDB table, IAM roles, Pod Identity, and the application deployment). If the first attempt times out, simply re-run the wait command.
:::

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl wait FullAppStack/gaming-app -n default \
 --for=condition=Ready \
 --timeout=600s
:::

Sample output:
:::code{showCopyAction=false showLineNumbers=false language=bash}
fullappstack.kro.run/gaming-app condition met
:::

Once the wait completes, verify the final state:

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl get FullAppStack gaming-app -n default
:::

Sample output:
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME       STATE  READY AGE
gaming-app ACTIVE True  2m
:::

- **STATE: ACTIVE**, kro has successfully orchestrated all resources in the dependency graph
- **READY: True**, all resources (S3, DynamoDB, IAM, Deployment) are healthy and the application is running

Check all the resources created:

<!-- prettier-ignore-start -->
:::code{language=bash showLineNumbers=false showCopyAction=true}
kubectl get -n gaming-app bucket,table,deployment,service,sa,cm,podidentityassociations,roles.iam.services.k8s.aws,policies.iam.services.k8s.aws,ingress
:::
<!-- prettier-ignore-end -->

::alert[The IAM resources are requested as `roles.iam.services.k8s.aws` and `policies.iam.services.k8s.aws` rather than the short `roles` and `policies`. Several installed CRDs register those short names, so the fully qualified form is what returns the ACK resources.]{type="info"}

You can expect every resource in the blueprint, spanning Kubernetes and AWS:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME                                           AGE
bucket.s3.services.k8s.aws/gaming-app-bucket   11m

NAME                                           CLASS   STATUS   SYNCED   AGE
table.dynamodb.services.k8s.aws/gaming-table           ACTIVE   True     11m

NAME                         READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/gaming-app   1/1     1            1           10m

NAME                 TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
service/gaming-app   ClusterIP   172.20.180.244   <none>        80/TCP    11m

NAME                           AGE
serviceaccount/default         11m
serviceaccount/gaming-app-sa   11m

NAME                          DATA   AGE
configmap/gaming-app-config   8      10m
configmap/kube-root-ca.crt    1      11m

NAME                                                                  CLUSTER           NAMESPACE    SERVICEACCOUNT   SYNCED   AGE
podidentityassociation.eks.services.k8s.aws/gaming-app-pod-identity   saas-data-plane   gaming-app   gaming-app-sa    True     10m

NAME                                            AGE
role.iam.services.k8s.aws/gaming-app-app-role   10m

NAME                                                     AGE
policy.iam.services.k8s.aws/gaming-app-dynamodb-policy   11m
policy.iam.services.k8s.aws/gaming-app-s3-policy         10m

NAME                                   CLASS   HOSTS   ADDRESS                                                              PORTS   AGE
ingress.networking.k8s.io/gaming-app   alb     *       k8s-gamingap-gamingap-24a31ece7f-1259352055.elb.amazonaws.com         80      10m
:::
<!-- prettier-ignore-end -->

## Access the Application

Get the application URL:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
export GAMING_URL=$(kubectl get ingress gaming-app -n gaming-app -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
aws elbv2 wait load-balancer-available --load-balancer-arns $(aws elbv2 describe-load-balancers --query 'LoadBalancers[?DNSName==`'"$GAMING_URL"'`].LoadBalancerArn' --output text)
echo "Access the application URL: http://${GAMING_URL}"
:::
<!-- prettier-ignore-end -->

:::alert{type="info"}
**LoadBalancer Setup Time:**

- The LoadBalancer typically takes 2-3 minutes to become fully active
- The URL will appear once the LoadBalancer is provisioned and healthy
  :::

:::alert{type="warning"}
**Use the `http://` prefix**: this ALB serves plain HTTP on port 80 and has no TLS listener. If your browser upgrades the address to `https://`, the page hangs with no error, because the ALB security group drops port 443 without replying. Paste the full URL including `http://`. To confirm the application itself is healthy, run `curl -I http://${GAMING_URL}` from the terminal.
:::

Open the URL in your browser and let's test the application by playing a game.

## Clean Up

**Delete all resources created in this section**:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
# Empty the S3 bucket before deleting the kro instance
aws s3 rm s3://gaming-app-assets-${AWS_ACCOUNT_ID} --recursive

# Delete the kro instance
kubectl delete fullappstacks.kro.run gaming-app -n default

# Delete the ResourceGraphDefinition blueprint
kubectl delete rgd full-app-stack
:::
<!-- prettier-ignore-end -->

## Key Takeaways

🎯 **kro collapses a multi-resource stack into one object**:

- A single blueprint replaces a dozen hand-managed manifests
- Consistent configuration on every deploy
- Automatic dependency management across Kubernetes and AWS resources

## Next Steps

You've packaged the whole gaming application Kubernetes workload plus AWS resources into one reusable blueprint, deployed from a single custom resource. That's the foundation for scale: the same blueprint can stamp out the stack again and again.

In the next module, **Tenant Onboarding**, we'll build on this blueprint to serve many customers from one platform introducing tenant identity, tiers, and isolation on top of the orchestration you just set up.
