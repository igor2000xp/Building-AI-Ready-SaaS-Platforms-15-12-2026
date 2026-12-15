---
title: "Cluster-Scope Network Policies"
weight: 200
---

Even though `tenant-001` and `tenant-002` share a node, their pods must not be able to send traffic to each other. The platform enforces this with EKS Auto Mode's `ClusterNetworkPolicy`, a cluster-wide resource that applies before any namespace-scoped policy.

## Inspect the cluster policies

::alert[Make sure your `kubectl` context is set to the data plane cluster before running any commands in this module.]{type="warning"}

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl config use-context data-plane
:::
<!-- prettier-ignore-end -->

The two cluster-scope policies are defined in `~/environment/saas-workloads/tenants/cluster-policies.yaml` and were deployed via GitOps during cluster bootstrap. Let's inspect them on the running cluster:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl get clusternetworkpolicy
:::
<!-- prettier-ignore-end -->

You should see:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME                           AGE
allow-tenant-platform-egress   2h
deny-cross-tenant-ingress      2h
:::
<!-- prettier-ignore-end -->

Inspect the deny policy:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl get clusternetworkpolicy deny-cross-tenant-ingress -o yaml
:::
<!-- prettier-ignore-end -->

The key fields, with `metadata` and `status` omitted:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=yaml}
spec:
  ingress:
  - action: Deny
    from:
    - namespaces:
        matchLabels:
          saas-platform/tenant-namespace: 'true'
    name: deny-from-other-tenants
  priority: 10
  subject:
    namespaces:
      matchLabels:
        saas-platform/tenant-namespace: 'true'
  tier: Admin
:::
<!-- prettier-ignore-end -->

This policy targets **every namespace labeled `saas-platform/tenant-namespace: "true"`**, which is every tenant namespace, and denies ingress specifically from **other tenant namespaces** (those carrying the same label). Non-tenant traffic such as ALB health checks (IP target mode) and system namespace communication is intentionally allowed through. The `Admin` tier and priority `10` mean it evaluates before any namespace-scoped policy and cannot be overridden by tenant-level rules.

::alert[`ClusterNetworkPolicy` is an EKS Auto Mode capability built on the VPC CNI's network policy engine. It is distinct from the standard Kubernetes `NetworkPolicy` resource and supports cluster-wide subjects, `Admin` tiers, and explicit `Deny` actions, none of which are available in core Kubernetes network policies.]{type="info"}

## Verify the label selector

Confirm that all tenant namespaces carry the label that makes them subject to this policy:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl get namespaces -l saas-platform/tenant-namespace=true
:::
<!-- prettier-ignore-end -->

You should see all three tenant namespaces:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME          STATUS   AGE
tenant-001    Active   2h
tenant-002    Active   2h
tenant-004    Active   2h
:::
<!-- prettier-ignore-end -->

## Prove the block: cross-tenant curl

Now let's prove the policy actually works. You'll exec into `tenant-001`'s gaming application pod and attempt to reach `tenant-002`'s service, simulating a scenario where a compromised tenant pod tries to attack another tenant.

::alert[We test from an existing tenant pod rather than creating a new one because the network policy controller takes approximately 20 seconds to reconcile new pod IPs. A freshly created pod could temporarily bypass the deny rule before reconciliation completes. Using the existing gaming app pod guarantees the policy is already enforced.]{type="warning"}

First, get `tenant-001`'s pod name and `tenant-002`'s ClusterIP:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
export TENANT001_POD=$(kubectl get pod -n tenant-001 \
  -l tenant-id=tenant-001 \
  -o jsonpath='{.items[0].metadata.name}')

export TENANT002_SVC_IP=$(kubectl get svc -n tenant-002 \
  -l tenant-id=tenant-002 \
  -o jsonpath='{.items[0].spec.clusterIP}')

echo "Source pod: ${TENANT001_POD}"
echo "Target ClusterIP: ${TENANT002_SVC_IP}"
:::
<!-- prettier-ignore-end -->

Now exec into `tenant-001`'s pod and attempt to reach `tenant-002`:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl exec -n tenant-001 ${TENANT001_POD} -- \
  env NODE_OPTIONS="" node -e "
const http = require('http');
const req = http.get('http://${TENANT002_SVC_IP}:8080', {timeout: 5000}, (res) => {
  console.log('Status:', res.statusCode);
}).on('error', (e) => console.error('Error:', e.code))
  .on('timeout', () => { req.destroy(); console.error('Error: Connection timed out'); });
"
:::
<!-- prettier-ignore-end -->

You should see the connection time out:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
Error: Connection timed out
Error: ECONNRESET
:::
<!-- prettier-ignore-end -->

The `deny-cross-tenant-ingress` policy dropped the packet because both `tenant-001` and `tenant-002` namespaces carry the `saas-platform/tenant-namespace: "true"` label. The Admin-tier CNP matched the source namespace as a tenant namespace and denied the ingress before any namespace-scoped policy was evaluated.

::alert[We use `env NODE_OPTIONS=""` to disable OpenTelemetry auto-instrumentation that is injected into the pod. Without this, the OTel agent adds significant startup delay and noisy output. The connection times out rather than being actively refused because the VPC CNI drops the packet at the network layer. There is no TCP RST.]{type="info"}

The next page examines the second layer of network isolation: namespace-scoped `ApplicationNetworkPolicy` that restricts what AWS endpoints tenant pods can reach.
