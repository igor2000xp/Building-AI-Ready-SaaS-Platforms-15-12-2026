---
title: "Namespace-Scope Network Policies & DNS Egress"
weight: 300
---

The cluster-scope policy blocks cross-tenant ingress. But what about egress? A compromised tenant pod could attempt to exfiltrate data to an external server, or reach another tenant's AWS resources directly. The platform addresses this with `ApplicationNetworkPolicy`, an EKS Auto Mode resource that enforces DNS-based egress filtering at the namespace level.

## Inspect the egress policy

::alert[Make sure your `kubectl` context is set to the data plane cluster before running any commands in this module.]{type="warning"}

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl config use-context data-plane
:::
<!-- prettier-ignore-end -->

Each tenant namespace has an `ApplicationNetworkPolicy` provisioned by kro. Let's look at `tenant-001`'s:

::alert[`tenant-001` was onboarded earlier in the [Tenant Tiering and Onboarding](/300-tenant-tiering-onboarding) section. Its namespace, workload, and `ApplicationNetworkPolicy` were all generated from the tenant's GitOps configuration. If you don't see the namespace, complete that section first.]{type="info"}

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl get applicationnetworkpolicy -n tenant-001
:::
<!-- prettier-ignore-end -->

Each tenant gets a single policy named `tenant-isolation`:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME               AGE
tenant-isolation   2h
:::
<!-- prettier-ignore-end -->

Look at its egress rules:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl get applicationnetworkpolicy tenant-isolation -n tenant-001 -o yaml
:::
<!-- prettier-ignore-end -->

Sample output (trimmed):

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=yaml}
egress:
  - to:
      - podSelector: {}
    ports:
      - protocol: TCP
        port: 8080
  - to:
      - domainNames:
          - s3.${AWS_REGION}.amazonaws.com
          - "*.s3.${AWS_REGION}.amazonaws.com"
    ports:
      - protocol: TCP
        port: 443
  - to:
      - domainNames:
          - dynamodb.${AWS_REGION}.amazonaws.com
    ports:
      - protocol: TCP
        port: 443
  - to:
      - domainNames:
          - sts.${AWS_REGION}.amazonaws.com
          - sts.amazonaws.com
    ports:
      - protocol: TCP
        port: 443
  - to:
      - domainNames:
          - bedrock-runtime.${AWS_REGION}.amazonaws.com
    ports:
      - protocol: TCP
        port: 443
:::
<!-- prettier-ignore-end -->


The first rule keeps in-namespace pod-to-pod traffic working on port 8080, which is what the Pro tier's multiple replicas need. Everything leaving the namespace is then limited to those four AWS FQDN groups on port 443. The Bedrock entry is what lets the AI Game Host reach Amazon Bedrock, and it is a good example of the allowlist growing with a feature: without it the game silently falls back to plain higher/lower feedback.

All other egress is denied once an `ApplicationNetworkPolicy` declares egress rules.

::alert[DNS-based egress filtering is an EKS Auto Mode capability. Standard Kubernetes `NetworkPolicy` only supports IP-based rules. You would need to maintain a list of AWS service IP ranges and update it as they change. `ApplicationNetworkPolicy` resolves FQDNs dynamically, so the policy stays correct even as AWS rotates IP addresses.]{type="info"}

## Prove allowed egress: S3

Get the name of `tenant-001`'s running pod:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
export TENANT001_POD=$(kubectl get pod -n tenant-001 \
  -l tenant-id=tenant-001 \
  -o jsonpath='{.items[0].metadata.name}')

echo "Pod: ${TENANT001_POD}"
:::
<!-- prettier-ignore-end -->

Now exec into it and attempt to reach S3:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl exec -n tenant-001 ${TENANT001_POD} -- \
  env NODE_OPTIONS="" node -e "
const https = require('https');
https.get('https://s3.${AWS_REGION}.amazonaws.com', (res) => {
  console.log('Status:', res.statusCode);
})
"
:::
<!-- prettier-ignore-end -->

You should see an HTTP status code, likely `307` or `403`. Either means the request reached S3 and the connection was allowed, having been redirected or denied for missing credentials:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
Status: 307
:::
<!-- prettier-ignore-end -->

A `307` or `403` from S3 means the packet reached AWS. The network policy permitted the egress.

::alert[Depending on your VPC routing configuration, you may see `Status: 307` (S3 redirect) or `Status: 403` (S3 reachable, no credentials). Either way, DNS resolution for `s3.${AWS_REGION}.amazonaws.com` succeeds, confirming the `allow-tenant-platform-egress` ClusterNetworkPolicy is allowing DNS egress on port 53.]{type="info"}

## Prove blocked egress: public internet

Now attempt to reach a public internet host from the same pod:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl exec -n tenant-001 ${TENANT001_POD} -- \
  env NODE_OPTIONS="" node -e "
const https = require('https');
https.get('https://example.com', {timeout: 5000}, (res) => {
  console.log('Status:', res.statusCode);
}).on('error', (e) => console.error('Error:', e.code));
"
:::
<!-- prettier-ignore-end -->

The 5 second timeout in the command fires and the request never reaches `example.com`:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
Error: ETIMEDOUT
:::
<!-- prettier-ignore-end -->

The `ApplicationNetworkPolicy` dropped the egress packet because `example.com` is not in the allowed FQDN list. DNS resolution for non-allowed domains is also blocked. The policy enforces a strict allowlist.

## How DNS-based filtering works

```mermaid
sequenceDiagram
    participant Pod as Tenant Pod
    participant DNS as Cluster DNS (CoreDNS)
    participant CNI as VPC CNI (policy engine)
    participant S3 as s3.${AWS_REGION}.amazonaws.com

    Pod->>DNS: Resolve s3.${AWS_REGION}.amazonaws.com
    DNS-->>Pod: 52.216.x.x
    Note over CNI: Policy engine caches the resolved IP
    Pod->>CNI: TCP SYN → 52.216.x.x:443
    CNI->>S3: Allowed (FQDN matched)

    Pod->>DNS: Resolve example.com
    DNS-->>Pod: 93.184.x.x
    Note over CNI: IP not in allowed set
    Pod->>CNI: TCP SYN → 93.184.x.x:443
    CNI--xPod: Dropped
```

The CNI intercepts DNS responses and builds a dynamic IP allowlist per FQDN. When a pod opens a TCP connection, the CNI checks the destination IP against that allowlist.

## The cluster-level egress baseline

DNS resolution works inside tenant pods even though the `ApplicationNetworkPolicy` only allows egress to AWS FQDNs. This is because the `allow-tenant-platform-egress` `ClusterNetworkPolicy` in `saas-workloads/tenants/cluster-policies.yaml` explicitly permits UDP/TCP port 53 to the cluster service CIDR and the Pod Identity agent link-local endpoint, baseline rules that every tenant tier inherits automatically.

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=yaml}
spec:
  tier: Admin
  priority: 20
  subject:
    namespaces:
      matchLabels:
        saas-platform/tenant-namespace: "true"
  egress:
    - name: allow-dns-udp
      action: Accept
      to:
        - networks:
            - 172.20.0.0/16   # cluster service CIDR — only in-cluster DNS reachable
      ports:
        - portNumber:
            port: 53
            protocol: UDP
    - name: allow-pod-identity-agent
      action: Accept
      to:
        - networks:
            - 169.254.170.23/32   # EKS Pod Identity link-local endpoint
      ports:
        - portNumber:
            port: 80
            protocol: TCP
:::
<!-- prettier-ignore-end -->

The next page examines how IAM-scoped credentials prevent a tenant from accessing another tenant's data, even when both pods can reach the same S3 endpoint.
