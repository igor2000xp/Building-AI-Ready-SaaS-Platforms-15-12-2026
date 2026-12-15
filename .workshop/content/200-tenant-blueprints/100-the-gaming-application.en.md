---
title: "The Number Guessing Game"
weight: 210
---

## Deploy the Guessing Game Application

Before we dive into multi-tenancy and infrastructure, let's understand the application we're deploying: a fun, competitive number guessing game designed for B2B customers.

The Guessing Game is using in-memory mock data by now, before integrating with AWS services, Amazon S3 Bucket for player Avatar and Amazon DynamoDB Table for user and leaderboard data. The game also includes an AI Game Host that gives natural-language clues using Amazon Bedrock, which stays off until Bedrock access is configured. Let's deploy the gaming application using **mock data mode**, this allows you to quickly test without any AWS dependencies, making it perfect for understanding the core functionality.

Deploy the Kubernetes manifests for the gaming application.


<!-- prettier-ignore-start -->
::::expand{header="(Click to Expand) App Kubernetes YAML" defaultExpanded=false}

The content of `~/environment/saas-workloads/examples/app/gaming-mock.yaml` is the following:

:::code{language=yaml showLineNumbers=true showCopyAction=true highlightLines=51-60}
# Gaming application — Not integrated with AWS DynamoDB and S3 via ACK + Pod Identity yet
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
            # - name: DYNAMODB_TABLE
            #   value: "${DYNAMODB_TABLE_NAME}"
            # - name: S3_BUCKET
            #   value: "${S3_BUCKET_NAME}"

            # AI Game Host — enabled once Bedrock access is configured via ACK
            # - name: AI_HOST_ENABLED
            #   value: "true"
            # - name: BEDROCK_MODEL_ID
            #   value: "${BEDROCK_MODEL_ID}"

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


**Key Points**:
- The `DYNAMODB_TABLE` and `S3_BUCKET` environment variables are **commented out** (not set), which triggers **mock mode**
- When these AWS variables are not set, the application uses in-memory storage instead of real AWS services
- The `AI_HOST_ENABLED` and `BEDROCK_MODEL_ID` variables are also commented out, so the AI Game Host stays off and the game gives plain higher/lower feedback

Now lets deploy the sample saas application:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
# Ensure we're on data plane cluster
kubectl config use-context data-plane

# Set environment variables
export GAMING_APP_IMAGE="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/saas-gaming-app:latest"

# Deploy your app to Kubernetes:
envsubst < ~/environment/saas-workloads/examples/app/gaming-mock.yaml | kubectl apply -f -
:::
<!-- prettier-ignore-end -->

Sample output:
<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
Switched to context "data-plane".
namespace/gaming created
serviceaccount/gaming-app-sa created
deployment.apps/gaming-app created
service/gaming-app created
ingress.networking.k8s.io/gaming-app created
:::
<!-- prettier-ignore-end -->

## Verify the Deployment

Confirm the deployment is available and the pod is running:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl wait --for=condition=Available deployment/gaming-app -n gaming --timeout=120s
kubectl get pods -n gaming
:::
<!-- prettier-ignore-end -->

Sample output:
<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
deployment.apps/gaming-app condition met
NAME                          READY   STATUS    RESTARTS   AGE
gaming-app-7d8f9c6b5d-abc12   1/1     Running   0          30s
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

:::alert{type="info"}
**LoadBalancer Setup Time:**
- The LoadBalancer typically takes 2-3 minutes to become fully active
- The URL will appear once the LoadBalancer is provisioned and healthy
:::

:::alert{type="warning"}
**Use the `http://` prefix**: this ALB serves plain HTTP on port 80 and has no TLS listener. If your browser upgrades the address to `https://`, the page hangs with no error, because the ALB security group drops port 443 without replying. Paste the full URL including `http://`. To confirm the application itself is healthy, run `curl -I http://${GAMING_URL}` from the terminal.
:::

Open the URL in your browser and let's test the application by playing a game.

![Number Guessing Game web interface running with mock data, ready to play](/static/images/200-tenant-blueprints/game-app-01.png)

At the top of the page the app shows configuration warnings for the services that are not wired up yet: DynamoDB, S3, and the AI Game Host. The game is fully playable regardless, it uses in-memory data and gives plain higher/lower feedback. You'll clear these warnings in the next section by provisioning the AWS resources and Bedrock access with ACK.

![Mock-mode gaming app showing configuration warnings for DynamoDB, S3, and the AI Game Host being unavailable](/static/images/200-tenant-blueprints/game-app-mock-warnings.png)


## Next Steps

Now that you've seen the application working with mock data, in the next section, we'll explore why **ACK (AWS Controllers for Kubernetes)** is essential for managing AWS resources like DynamoDB and Amazon S3 directly from Kubernetes. We're going to use ACK to integrate the gaming application with real AWS services and to grant the Bedrock access that turns on the AI Game Host.
