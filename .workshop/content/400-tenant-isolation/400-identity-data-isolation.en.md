---
title: "Identity & Data Isolation with Pod Identity"
weight: 400
---

Network policies prevent tenant pods from reaching each other's endpoints. But both `tenant-001` and `tenant-002` can reach the *same* S3 endpoint and the *same* DynamoDB endpoint. They share a bucket and a table. What stops `tenant-001` from reading `tenant-002`'s objects?

The answer is IAM. Each tenant pod carries a unique IAM role via EKS Pod Identity, and that role is scoped to only the data that belongs to that tenant.

## Review the IAM role structure

::alert[Make sure your `kubectl` context is set to the data plane cluster before running any commands in this module.]{type="warning"}

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl config use-context data-plane
:::
<!-- prettier-ignore-end -->

The `tenant-iam-role` ResourceGraphDefinition provisions a different IAM policy depending on tier. Let's inspect what `tenant-001` (Basic) and `tenant-004` (Pro) actually got.

First, find the IAM role names:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl get roles.iam.services.k8s.aws -n tenant-001 -l tenant-id=tenant-001 -o jsonpath='{.items[0].spec.name}{"\n"}'
:::
<!-- prettier-ignore-end -->

You should see:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
tenant-001-app-role
:::
<!-- prettier-ignore-end -->

Now confirm the Pod Identity association that links the tenant's ServiceAccount to that IAM role:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl get podidentityassociation -n tenant-001
:::
<!-- prettier-ignore-end -->

You should see the association linking the `tenant-001-sa` ServiceAccount to the `tenant-001-app-role` IAM role:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME                      CLUSTER           NAMESPACE    SERVICEACCOUNT   SYNCED   AGE
tenant-001-pod-identity   saas-data-plane   tenant-001   tenant-001-sa    True     2h
:::
<!-- prettier-ignore-end -->

## Verify the caller identity

Get a shell in `tenant-001`'s pod and confirm which IAM role it is using:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
export TENANT001_POD=$(kubectl get pod -n tenant-001 \
  -l tenant-id=tenant-001 \
  -o jsonpath='{.items[0].metadata.name}')
:::
<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl exec -n tenant-001 ${TENANT001_POD} -- \
  env NODE_OPTIONS="" node -e "
const http = require('http');
const options = {
  hostname: '169.254.170.23',
  port: 80,
  path: '/v1/credentials',
  headers: { 'Authorization': require('fs').readFileSync('/var/run/secrets/pods.eks.amazonaws.com/serviceaccount/eks-pod-identity-token', 'utf8') }
};
http.get(options, (res) => {
  let data = '';
  res.on('data', (chunk) => data += chunk);
  res.on('end', () => {
    const creds = JSON.parse(data);
    console.log('AccountId:', creds.AccountId);
    console.log('AccessKeyId:', creds.AccessKeyId.substring(0, 8) + '...');
    console.log('Expiration:', creds.Expiration);
  });
}).on('error', (e) => console.error('Error:', e.message));
"
:::
<!-- prettier-ignore-end -->

You should see output similar to:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
AccountId: 123456789012
AccessKeyId: ASIA1234...
Expiration: 2026-05-20T07:26:07Z
:::
<!-- prettier-ignore-end -->

The pod received temporary credentials scoped to `tenant-001-app-role`, not a shared role, not the node's instance profile. The Pod Identity agent vends short-lived STS credentials that expire and are automatically refreshed.

## Prove S3 prefix isolation

The Basic tier S3 policy allows access only to the `avatars/tenant-001/` prefix. Let's verify that `tenant-001` can list its own prefix but not `tenant-002`'s.

List tenant-001's own prefix (should succeed):

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
export SHARED_BUCKET=$(kubectl get pod -n tenant-001 ${TENANT001_POD} \
  -o jsonpath='{.spec.containers[0].env[?(@.name=="S3_BUCKET")].value}')

kubectl exec -n tenant-001 ${TENANT001_POD} -- \
  env NODE_OPTIONS="" node -e "
const { S3Client, ListObjectsV2Command } = require('@aws-sdk/client-s3');
const client = new S3Client({});
client.send(new ListObjectsV2Command({
  Bucket: process.env.S3_BUCKET,
  Prefix: 'avatars/tenant-001/'
})).then(r => console.log('Objects:', r.KeyCount)).catch(e => console.error(e.name, e.message));
"
:::
<!-- prettier-ignore-end -->

The count depends on whether you changed your avatar while playing. If you did not, the prefix is empty:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
Objects: 0
:::
<!-- prettier-ignore-end -->

Either way there is no error, which is the point: the request was permitted. A tenant that had uploaded an avatar would see a count of 1 or more.

Now attempt to list tenant-002's prefix from tenant-001's pod:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl exec -n tenant-001 ${TENANT001_POD} -- \
  env NODE_OPTIONS="" node -e "
const { S3Client, ListObjectsV2Command } = require('@aws-sdk/client-s3');
const client = new S3Client({});
client.send(new ListObjectsV2Command({
  Bucket: process.env.S3_BUCKET,
  Prefix: 'avatars/tenant-002/'
})).then(r => console.log('Objects:', r.KeyCount)).catch(e => console.error(e.name, e.message));
"
:::
<!-- prettier-ignore-end -->

You should see an `AccessDenied` error:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
AccessDenied User: arn:aws:sts::123456789012:assumed-role/tenant-001-app-role/eks-saas-data-... is not authorized to perform: s3:ListBucket on resource: "arn:aws:s3:::pool-resources-001-123456789012" because no identity-based policy allows the s3:ListBucket action
:::
<!-- prettier-ignore-end -->

The IAM policy for `tenant-001-app-role` has a `Condition` that restricts `s3:ListBucket` to prefixes matching `avatars/tenant-001/*`. Because the request uses `avatars/tenant-002/`, no policy statement matches and IAM denies the action.

## Prove DynamoDB LeadingKeys isolation

The Basic tier DynamoDB policy uses the `dynamodb:LeadingKeys` condition to restrict item access to partition keys that start with `TENANT#tenant-001#`. Let's verify:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl exec -n tenant-001 ${TENANT001_POD} -- \
  env NODE_OPTIONS="" node -e "
const { DynamoDBClient, GetItemCommand } = require('@aws-sdk/client-dynamodb');
const client = new DynamoDBClient({});
client.send(new GetItemCommand({
  TableName: process.env.DYNAMODB_TABLE,
  Key: { PK: { S: 'TENANT#tenant-002#game-001' }, SK: { S: 'METADATA' } }
})).then(r => console.log('Item:', r.Item)).catch(e => console.error(e.name, e.message));
"
:::
<!-- prettier-ignore-end -->

You should see an `AccessDeniedException`:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
AccessDeniedException User: arn:aws:sts::123456789012:assumed-role/tenant-001-app-role/eks-saas-data-... is not authorized to perform: dynamodb:GetItem on resource: arn:aws:dynamodb:us-east-1:123456789012:table/pool-resources-001-saas-gaming-shared because no identity-based policy allows the dynamodb:GetItem action
:::
<!-- prettier-ignore-end -->

The `LeadingKeys` condition restricts `tenant-001`'s role to partition keys matching `TENANT#tenant-001#*`. Because the request uses `TENANT#tenant-002#game-001`, no policy statement matches and IAM denies the action. If you change the key to `TENANT#tenant-001#game-001`, the request succeeds (returning an empty item since no data exists at that key).

## Prove AI model isolation (Bedrock)

Isolation also covers the **AI Game Host**. Each tier's IAM role is scoped to a specific set of Bedrock models: the **Basic** tier may invoke only the low-cost model (Amazon Nova Micro / Claude Haiku), while the **Pro** tier may invoke the more expensive, higher-quality model (Amazon Nova Lite / Claude Sonnet). This stops a Basic tenant from running up cost on the Pro tier's model, even though both tenants run the exact same container image.

Run this one command to have `tenant-001` (Basic) try to invoke the **Pro** tier's model:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl exec -n tenant-001 deploy/tenant-001-main -c gaming-app -- \
  env NODE_OPTIONS="" node -e 'const {BedrockRuntimeClient,ConverseCommand}=require("@aws-sdk/client-bedrock-runtime");new BedrockRuntimeClient({}).send(new ConverseCommand({modelId:"us.amazon.nova-lite-v1:0",messages:[{role:"user",content:[{text:"hi"}]}]})).then(()=>console.log("ALLOWED")).catch(e=>console.log("DENIED:",e.name))'
:::
<!-- prettier-ignore-end -->

You should see the request denied:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
DENIED: AccessDeniedException
:::
<!-- prettier-ignore-end -->

The Basic tenant's `tenant-001-bedrock-policy` allows only the Basic-tier model, so IAM blocks `bedrock:InvokeModel` on the Pro model. Its **own** model still works. Change `us.amazon.nova-lite-v1:0` to `us.amazon.nova-micro-v1:0` in the command above and re-run to see `ALLOWED`. (Running the same test from the Pro pod `tenant-004` shows the mirror image: Nova Lite is `ALLOWED`, Nova Micro is `DENIED`.)

## Basic vs. Pro tier IAM comparison

| | Basic tier (tenant-001) | Pro tier (tenant-004) |
|---|---|---|
| **S3 resource** | `arn:aws:s3:::pool-resources-001-{accountId}/avatars/tenant-001/*` | `arn:aws:s3:::tenant-004-assets-{accountId}/*` |
| **S3 condition** | `s3:prefix` must match `avatars/tenant-001/*` | No condition (full bucket access) |
| **DynamoDB resource** | Shared table `pool-resources-001-saas-gaming-shared` | Dedicated table `gaming-app-tenant-tenant-004` |
| **DynamoDB condition** | `LeadingKeys` must start with `TENANT#tenant-001#` | No condition (full table access) |
| **AI model (Bedrock)** | Low-cost only: Nova Micro / Claude Haiku (`amazon.nova-micro-*`, `anthropic.claude-*haiku-*`) | Higher-quality only: Nova Lite / Claude Sonnet (`amazon.nova-lite-*`, `anthropic.claude-*sonnet-*`) |

::alert[The `LeadingKeys` condition is a powerful but subtle control. It only applies to item-level operations (`GetItem`, `PutItem`, etc.). Table-level operations like `DescribeTable` are not restricted by `LeadingKeys`, which is why the Basic tier policy grants `Query` and `Scan` without a `LeadingKeys` condition on those actions. In production you may want to add a `FilterExpression` in application code as a defense-in-depth measure.]{type="warning"}

## Deriving least-privilege policies in your own accounts

The tenant IAM policies in this workshop were hand-crafted to grant only the actions and resources each tenant needs. In a real platform you don't have to write these from scratch - AWS gives you two tools to generate least-privilege policies from observed behavior:

- **IAM Access Analyzer policy generation**: point Access Analyzer at a role's CloudTrail history and it generates a policy template containing only the actions the role actually used over a time window. See [Generate policies based on access activity](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-generation.html).
- **CloudTrail**: review the `eventName` / `eventSource` of the API calls a workload makes, then scope your policy `Action` and `Resource` to exactly those calls. This is also how you would right-size the broad workshop roles (such as the ACK capability role) for production.

:::alert{type="info"}
**Workshop vs. production**: this workshop's own roles were scoped the same way. The IDE and Terraform roles started from CloudTrail captures of a full deployment and lab run, then were limited to the workshop's resource names. For your own environments, start from the generated least-privilege policy and tighten from there.
:::

The next page examines the final layer: Pod Security Standards and ResourceQuota, which prevent a tenant from running privileged containers or consuming more than their fair share of cluster resources.
