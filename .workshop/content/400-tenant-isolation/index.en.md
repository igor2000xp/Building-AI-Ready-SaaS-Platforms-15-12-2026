---
title: "Tenant Isolation & Security"
weight: 400
---

In the previous module you onboarded three tenants through a Git commit. Two of them, `tenant-001` and `tenant-002`, are now running as containers on the **same EC2 instance**. `tenant-004`, a Pro tier tenant, is running on its own dedicated node. In this module you'll answer a hard question: *given that shared reality, how do we guarantee tenants can't see each other's data, attack each other's network, or starve each other's compute?*

The platform already wired in the answers during onboarding. This lab surfaces, explains, and proves each mechanism.

## The four isolation planes

The platform enforces isolation across four distinct planes:

```mermaid
graph TD
    A["🖥️ Compute Isolation<br/>Basic → shared NodePool<br/>Pro → dedicated NodePool + taint"]
    B["🌐 Network (Cluster Scope)<br/>ClusterNetworkPolicy: deny cross-tenant ingress"]
    C["🌐 Network (Namespace Scope)<br/>ApplicationNetworkPolicy: DNS-based egress filtering"]
    D["🔑 Identity & Data<br/>EKS Pod Identity: per-tenant IAM role<br/>S3 prefix + DynamoDB LeadingKeys"]
    E["🛡️ Runtime Guardrails<br/>Pod Security Standards: baseline enforced<br/>ResourceQuota + LimitRange per namespace"]

    A --> B --> C --> D --> E
```

## What each tier gets

| Isolation plane | Basic tier | Pro tier |
|---|---|---|
| **Compute** | Shared `basic-tier` NodePool (pool model) | Dedicated NodePool with taint (silo model) |
| **Network (cluster scope)** | `ClusterNetworkPolicy` blocks cross-tenant ingress | Same |
| **Network (namespace scope)** | `ApplicationNetworkPolicy` limits egress to S3 / DynamoDB / STS / Bedrock | Same |
| **Identity** | IAM role scoped to shared bucket prefix + DynamoDB `LeadingKeys` | IAM role with full access to dedicated resources |
| **Runtime** | PSA `baseline` enforced; `ResourceQuota` 500m CPU / 512Mi / 5 pods | PSA `baseline` enforced; `ResourceQuota` 4 CPU / 8Gi / 20 pods |

::alert[The platform provisioned all of these controls automatically when you onboarded each tenant in the previous **Tenant Tiering and Onboarding** module. You did not write a single network policy or IAM condition by hand. kro's ResourceGraphDefinitions did it for you.]{type="info"}

Let's start by looking at where the pods are actually running.

::alert[All `kubectl` commands in this module run against the **data plane cluster**. Before starting, make sure your context is set correctly:]{type="warning"}

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl config use-context data-plane
:::
<!-- prettier-ignore-end -->

## What you'll do in this module

- **Shared vs. Dedicated Compute**: Observe pool vs. silo node placement and understand the blast-radius trade-off.
- **Cluster-Scope Network Policies**: Prove that `tenant-001` cannot reach `tenant-002`'s pods, even though they share a node.
- **Namespace-Scope Network Policies & DNS Egress**: Prove that tenant pods can reach AWS services but not the public internet.
- **Identity & Data Isolation**: Prove that `tenant-001`'s IAM role cannot read `tenant-002`'s S3 objects or DynamoDB items.
- **Runtime Guardrails**: Prove that PSA rejects privileged pods and that ResourceQuota caps resource consumption.
