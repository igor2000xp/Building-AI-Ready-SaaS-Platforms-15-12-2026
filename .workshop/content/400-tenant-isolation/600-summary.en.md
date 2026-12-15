---
title: "Isolation Scorecard & What's Next"
weight: 600
---

You've verified all four isolation planes across both tiers. Here's the full picture.

## Isolation scorecard

| Plane | Mechanism | Basic tier | Pro tier |
|---|---|---|---|
| **Compute** | Karpenter NodePool | Shared `basic-tier` pool | Dedicated `pro-tenant-<id>` NodePool + `NoSchedule` taint |
| **Network (cluster)** | `ClusterNetworkPolicy` (Admin tier) | ✅ Cross-tenant ingress denied | ✅ Same |
| **Network (namespace)** | `ApplicationNetworkPolicy` (DNS egress) | ✅ Egress limited to S3 / DynamoDB / STS / Bedrock | ✅ Same |
| **Identity** | EKS Pod Identity | ✅ Per-tenant IAM role, prefix-scoped S3, `LeadingKeys` DynamoDB | ✅ Per-tenant IAM role, dedicated resources |
| **Runtime (PSA)** | Pod Security Standards | ✅ `baseline` enforced, `restricted` warned/audited | ✅ Same |
| **Runtime (quota)** | `ResourceQuota` + `LimitRange` | ✅ 500m CPU / 512Mi / 5 pods | ✅ 4 CPU / 8Gi / 20 pods |

## What the platform does for you automatically

Every control in the scorecard above was provisioned by kro's ResourceGraphDefinitions when you committed a tenant YAML in the previous **Tenant Tiering and Onboarding** module. The platform engineer wrote the blueprint once; every subsequent tenant onboarding inherits the full isolation stack with zero manual steps.

## Taking isolation further in production

This workshop covered the core isolation stack. A production SaaS platform can go further with these additional layers:

| Gap | Recommended approach |
|---|---|
| **Kernel-level isolation for Basic tier** | Sandbox runtimes (Kata Containers or gVisor) provide VM-level isolation without dedicated nodes |
| **Tenant-scoped encryption keys** | Per-tenant AWS KMS keys for S3 SSE-KMS and DynamoDB encryption at rest |
| **Mutual TLS between services** | Service mesh (AWS App Mesh or Istio) for mTLS and fine-grained L7 traffic policies |
| **Policy-as-code beyond PSA** | Admission controllers (Kyverno or OPA/Gatekeeper) for custom validation and mutation rules |
| **Tenant-scoped audit logs** | CloudTrail data events filtered by IAM role ARN per tenant; CloudWatch Logs Insights for per-tenant query |
| **Secrets isolation** | AWS Secrets Manager with per-tenant secret paths and resource-based policies |

## Further reading

- [SaaS Tenant Isolation Strategies whitepaper](https://docs.aws.amazon.com/whitepapers/latest/saas-tenant-isolation-strategies/saas-tenant-isolation-strategies.html)
- [Amazon EKS Best Practices Guide, Security](https://aws.github.io/aws-eks-best-practices/security/docs/)
- [EKS Auto Mode network policies](https://docs.aws.amazon.com/eks/latest/userguide/auto-net-pol.html)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

## What's next

In the next module, **Tenant Cost Allocation**, you'll learn how to attribute AWS spending back to individual tenants using EKS Split Cost Allocation, Athena, and a QuickSight dashboard, so you can price your SaaS tiers accurately and identify cost outliers.
