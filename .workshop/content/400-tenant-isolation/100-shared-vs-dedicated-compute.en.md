---
title: "Shared vs. Dedicated Compute"
weight: 100
---

The first isolation question in any multi-tenant system is: *who shares a physical machine with whom?* The answer determines your blast radius if a tenant misbehaves, and it drives every other isolation decision in this module.

In this workshop the platform uses two Karpenter NodePool configurations: one shared pool for Basic tier tenants, and one dedicated silo per Pro tier tenant. Let's see that in action.

## Observe pod placement

::alert[Make sure your `kubectl` context is set to the data plane cluster before running any commands in this module.]{type="warning"}

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl config use-context data-plane
:::
<!-- prettier-ignore-end -->

Run the following command to see where all tenant pods are currently scheduled:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl get pods -A \
  -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName' \
  | grep -E "NAMESPACE|tenant-"
:::
<!-- prettier-ignore-end -->

You should see output similar to:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAMESPACE    NAME                               STATUS    NODE
tenant-001   tenant-001-main-766cfbb47b-lx2jz   Running   i-07511bea0cba98f1d
tenant-002   tenant-002-main-797f49675f-mbtzf   Running   i-07511bea0cba98f1d
tenant-004   tenant-004-main-fd9754-7jhhb       Running   i-0c9f6611f0c2eb993
tenant-004   tenant-004-main-fd9754-cr6mj       Running   i-0c9f6611f0c2eb993
tenant-004   tenant-004-main-fd9754-vslms       Running   i-0c9f6611f0c2eb993
:::
<!-- prettier-ignore-end -->

Notice that `tenant-001` and `tenant-002` share the **same node**, while `tenant-004`'s pods (Pro tier runs multiple replicas) all land on a **different dedicated node**.

## Inspect the NodePools

The placement is controlled by Karpenter NodePools. Let's look at the Basic tier pool first:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl get nodepool basic-tier -o yaml | grep -A3 "taints:"
:::
<!-- prettier-ignore-end -->

You should see output similar to:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=yaml}
      taints:
      - effect: NoSchedule
        key: tenant-pool
        value: basic-tier
:::
<!-- prettier-ignore-end -->

The `basic-tier` NodePool carries a `tenant-pool=basic-tier:NoSchedule` taint, so only pods that tolerate `tenant-pool=basic-tier` can land on it. All Basic tier tenant pods include this toleration, so they can share the pool. Pods from other tiers or system workloads without the toleration cannot be scheduled here.

Now inspect the Pro tier NodePool for `tenant-004`:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl get nodepool pro-tenant-004 -o yaml | grep -A3 "taints:"
:::
<!-- prettier-ignore-end -->

You should see output similar to:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=yaml}
      taints:
      - effect: NoSchedule
        key: tenant-pool
        value: pro-tenant-004
:::
<!-- prettier-ignore-end -->

The `NoSchedule` taint means **only pods that explicitly tolerate `tenant-pool=pro-tenant-004`** can be scheduled here. The `tenant-004` gaming application deployment includes that toleration, so it lands on this node. No other tenant's pod can.

## Verify node labels

Confirm which NodePool each node belongs to:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl get nodes -L karpenter.sh/nodepool
:::
<!-- prettier-ignore-end -->

You should see output similar to:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME                  STATUS   ROLES    AGE   VERSION               NODEPOOL
i-010a4edc9bbd5386b   Ready    <none>   12h   v1.35.4-eks-40737a8   general-purpose
i-0d5476433fe91059a   Ready    <none>   12m   v1.35.4-eks-40737a8   basic-tier
i-0decfcfc9db0156fc   Ready    <none>   10m   v1.35.4-eks-40737a8   pro-tenant-004
i-0eb7c28e90393a416   Ready    <none>   12h   v1.35.4-eks-40737a8   system
:::
<!-- prettier-ignore-end -->

::alert[You'll see nodes labeled `general-purpose` and `system`. These are EKS Auto Mode infrastructure nodes that run cluster add-ons and system workloads. They are not available for tenant workloads. The nodes you care about are `basic-tier` (shared by Basic tier tenants) and `pro-tenant-004` (dedicated to `tenant-004`).]{type="info"}

## The trade-off

```mermaid
graph LR
    subgraph Pool["Pool model (Basic tier)"]
        P1[tenant-001 pod] --> N1[Shared node]
        P2[tenant-002 pod] --> N1
    end
    subgraph Silo["Silo model (Pro tier)"]
        P4[tenant-004 pod] --> N2[Dedicated node]
    end
```

| | Pool (Basic) | Silo (Pro) |
|---|---|---|
| **Cost** | Lower (nodes are shared) | Higher (node reserved per tenant) |
| **Blast radius** | A noisy neighbor can consume shared node resources | Fully isolated (no other tenant on the node) |
| **Scheduling flexibility** | Karpenter can bin-pack multiple tenants | Node is dedicated; may be underutilized |
| **Kernel-level isolation** | Shared kernel (Linux namespaces only) | Separate kernel instance |

::alert[Sharing a node means sharing a Linux kernel. The network, identity, and runtime controls in the following pages are what prevent a Basic tier tenant from exploiting that shared kernel to reach another tenant's data.]{type="warning"}

The next page examines the first line of defense: cluster-scope network policies that block all cross-tenant pod traffic.
