---
title: "Cleanup"
weight: 1000
ignore: true
---

::alert[If you are running this workshop at an AWS event, you can skip this section. Workshop Studio will automatically clean up your account resources.]{type="info"}

If you are running this workshop on your personal AWS account, follow these steps to remove all deployed resources and avoid ongoing charges. Each command is safe to run regardless of how far you progressed through the workshop.

## Step 1: Empty S3 Buckets

ACK cannot delete S3 buckets that contain objects. Empty all workshop-created buckets first to prevent ACK from getting stuck during tenant deletion:

:::code{language=bash showLineNumbers=false showCopyAction=true}
# Find and empty all workshop-related S3 buckets
for BUCKET in $(aws s3api list-buckets --query 'Buckets[].Name' --output text); do
  case "$BUCKET" in
    pool-resources-*|tenant-*-assets-*)
      echo "Emptying bucket: ${BUCKET}"
      aws s3 rm "s3://${BUCKET}" --recursive 2>/dev/null
      ;;
  esac
done

echo "All buckets emptied"
:::

## Step 2: Remove Tenant Resources via GitOps

Remove all tenant configuration files from the Git repository to trigger Argo CD deletion of tenant resources:

:::code{language=bash showLineNumbers=false showCopyAction=true}
cd ~/environment/saas-workloads

git rm -f tenants/tenant-*.yaml 2>/dev/null
git commit -m "chore: remove all tenants for cleanup" --allow-empty
git push origin main
:::

:::alert{type="warning"}
Only the `tenants/tenant-*.yaml` files are removed. Do **not** delete `tenants/cluster-policies.yaml`, because it defines the cluster-scoped network policies (including `allow-tenant-platform-egress`, which permits tenant pods to reach the EKS Pod Identity agent and DNS). Removing it and later re-onboarding tenants leaves them unable to obtain AWS credentials. If you are tearing the whole environment down, it is removed with the CloudFormation stack in Step 6 anyway.
:::

Trigger the Argo CD sync and wait for it to reconcile:

:::code{language=bash showLineNumbers=false showCopyAction=true}
kubectl config use-context control-plane

kubectl get applications.argoproj.io saas-data-plane-tenants -n argocd &>/dev/null && \
  kubectl patch applications.argoproj.io saas-data-plane-tenants -n argocd --type merge \
  -p '{"metadata":{"annotations":{"argocd.argoproj.io/refresh":"hard"}}}'

sleep 10

kubectl wait applications.argoproj.io saas-data-plane-tenants -n argocd \
  --for=jsonpath='{.status.health.status}'=Healthy \
  --timeout=300s
:::

Wait for tenant namespaces to be fully removed from the data plane:

:::code{language=bash showLineNumbers=false showCopyAction=true}
kubectl config use-context data-plane

echo "Waiting for tenant namespaces to be removed..."
for NS in $(kubectl get ns -o name | grep "tenant-0"); do
  echo "Waiting for ${NS}..."
  kubectl wait --for=delete ${NS} --timeout=180s 2>/dev/null || true
done
echo "Tenant cleanup complete"
:::

## Step 3: Delete Shared Resources

Remove the shared S3 bucket and DynamoDB table by deleting the SharedResourcesPackage instance. You applied this directly with `kubectl` rather than through Git, so delete it the same way:

:::code{language=bash showLineNumbers=false showCopyAction=true}
kubectl config use-context data-plane

kubectl delete sharedresourcespackage --all --timeout=120s --ignore-not-found
:::

## Step 4: Delete Remaining AWS Resources

Clean up any AWS resources that ACK may not have fully removed:

:::code{language=bash showLineNumbers=false showCopyAction=true}
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# Delete any remaining workshop S3 buckets
for BUCKET in $(aws s3api list-buckets --query 'Buckets[].Name' --output text); do
  case "$BUCKET" in
    pool-resources-*|tenant-*-assets-*)
      echo "Deleting bucket: ${BUCKET}"
      aws s3 rb "s3://${BUCKET}" --force
      ;;
  esac
done

# Delete any remaining workshop DynamoDB tables
for TABLE in $(aws dynamodb list-tables --query 'TableNames' --output text); do
  case "$TABLE" in
    pool-resources-*|gaming-app-tenant-*)
      echo "Deleting table: ${TABLE}"
      aws dynamodb delete-table --table-name "${TABLE}" 2>/dev/null
      ;;
  esac
done

# Delete tenant IAM roles and their attached policies
for TENANT_ID in tenant-001 tenant-002 tenant-003 tenant-004; do
  ROLE="${TENANT_ID}-app-role"
  if aws iam get-role --role-name "${ROLE}" >/dev/null 2>&1; then
    echo "Cleaning up role: ${ROLE}"
    for POLICY in "${TENANT_ID}-s3-policy" "${TENANT_ID}-dynamodb-policy" "${TENANT_ID}-bedrock-policy"; do
      POLICY_ARN="arn:aws:iam::${ACCOUNT_ID}:policy/${POLICY}"
      aws iam detach-role-policy --role-name "${ROLE}" --policy-arn "${POLICY_ARN}" 2>/dev/null
      aws iam delete-policy --policy-arn "${POLICY_ARN}" 2>/dev/null
    done
    aws iam delete-role --role-name "${ROLE}"
  fi
done
:::

::alert[Every attached policy must be detached before a role can be deleted, which is why all three per-tenant policies are covered here. The Bedrock policy is the one that grants the AI Game Host access to Amazon Bedrock.]{type="info"}

If ACK already removed these resources when the tenant namespaces were deleted, this step prints nothing. That is the expected result after a full run.

## Step 5: Remove Ingress Resources

Ingress resources create Elastic Load Balancers and ENIs within the VPC. These must be removed before deleting the infrastructure stack, otherwise the VPC deletion will fail.

:::code{language=bash showCopyAction=true showLineNumbers=false}
for CTX in control-plane data-plane; do
  kubectl config use-context "$CTX"
  kubectl delete ingress --all -A --ignore-not-found
done
:::

::alert[Skipping this step will cause the CloudFormation stack deletion to fail, as the VPC cannot be deleted while load balancer ENIs are still attached.]{type="warning"}

## Step 6: Delete the Infrastructure Stack

The EKS clusters and supporting infrastructure are managed by the CloudFormation stack provisioned at the beginning of the workshop. Delete it through the AWS Console:

1. Open the **CloudFormation** console
2. Select the workshop stack
3. Click **Delete**
4. Confirm the deletion. This can take 30-40 minutes

::alert[Complete Steps 1-5 before deleting the infrastructure stack. This ensures Kubernetes-managed AWS resources and network resources are properly removed and prevents stack deletion failures.]{type="warning"}

## Verification

After cleanup is complete, verify that all resources have been removed:

- No S3 buckets matching `pool-resources-*` or `tenant-*-assets-*` remain
- No DynamoDB tables matching `pool-resources-*` or `gaming-app-tenant-*` remain
- No IAM roles named `tenant-00X-app-role` remain
- The CloudFormation stack has been deleted
- EKS clusters are no longer visible in the AWS Console
