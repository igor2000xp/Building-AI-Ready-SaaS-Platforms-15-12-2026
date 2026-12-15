---
title: "Summary"
weight: 900
---

Congratulations! You have completed the **SaaS on EKS** workshop. Throughout this workshop, you built and explored a multi-tenant SaaS platform on Amazon Elastic Kubernetes Service (EKS) using modern platform engineering practices.

## What You Accomplished

Here's a recap of the five modules you completed:

| Module | What You Learned |
|--------|-----------------|
| **Platform Engineering** | Explored the hub-spoke architecture with a control plane cluster (Argo CD) and data plane cluster (tenant workloads), EKS Auto Mode, and managed capabilities (ACK, kro, Argo CD) |
| **Tenant Blueprints** | Understood how kro ResourceGraphDefinitions define reusable tenant blueprints, and how ACK manages AWS resources declaratively from Kubernetes |
| **Tenant Tiering & Onboarding** | Onboarded Basic and Pro tier tenants using a single `Tenant` API with GitOps. One YAML file committed to Git provisions all resources automatically |
| **Tenant Isolation** | Explored the four isolation planes: compute isolation (shared vs. dedicated nodes), network policies (cluster and namespace scope), identity and data isolation (IAM + Pod Identity), and runtime guardrails (PSA, quotas) |
| **Tenant Cost Allocation** | Learned how EKS Split Cost Allocation enables per-tenant cost visibility and chargeback |

## Key Takeaways

- **One API, multiple tiers**: The same `Tenant` custom resource provisions completely different infrastructure depending on the tier: shared resources for Basic, dedicated resources for Pro
- **GitOps-driven operations**: Git is the single source of truth. Onboarding, offboarding, and configuration changes are all Git commits
- **Layered orchestration**: kro ResourceGraphDefinitions compose complex resource graphs from simple building blocks, enabling reusable and maintainable tenant blueprints
- **Isolation by design**: Multi-layer isolation (compute, network, identity, data, runtime) ensures tenants cannot access each other's resources
- **Capability as configuration**: The AI Game Host runs the same container image in both tiers. The tenant blueprint, not the application, decides which Amazon Bedrock model a tier gets, and the per-tenant IAM policy stops a Basic tenant invoking the Pro tier's model
- **Cost transparency**: EKS Split Cost Allocation provides per-tenant cost visibility without custom tooling, and per-tier Bedrock usage is attributable the same way

## Additional Resources

- [EKS Workshop](https://www.eksworkshop.com/): Full hands-on workshop for Amazon EKS
- [EKS Best Practices Guide](https://aws.github.io/aws-eks-best-practices/): Operational best practices for EKS
- [kro Documentation](https://kro.run/): Learn more about Kubernetes Resource Orchestrator
- [ACK Documentation](https://aws-controllers-k8s.github.io/community/): AWS Controllers for Kubernetes
- [SaaS on AWS](https://aws.amazon.com/partners/programs/saas-factory/): AWS SaaS Factory resources and patterns
