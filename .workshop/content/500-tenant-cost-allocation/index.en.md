---
title: "Tenant Cost Allocation"
weight: 500
---

In the previous modules you onboarded tenants, enforced isolation, and proved that each tenant's blast radius is contained. But there's a question the platform hasn't answered yet: *what does each tenant actually cost you to serve?*

Without that answer, pricing decisions are guesswork, margin erosion goes unnoticed, and "biggest customer" might really mean "biggest loss."

## The cost visibility challenge

In a multi-tenant architecture, resources are shared. A single EC2 instance may host pods for multiple tenants simultaneously. Traditional billing gives you a total infrastructure bill but no way to attribute costs back to individual tenants.

```mermaid
flowchart TB
    subgraph BEFORE["Without Cost Visibility"]
        direction TB
        BILL["AWS Monthly Bill<br/>$10,000"]
        BILL --> Q["Which tenant costs what?"]
        Q --> GUESS["Guesswork & assumptions"]
    end

    subgraph AFTER["With EKS Split Cost Allocation"]
        direction TB
        SPLIT["Pod-Level Cost Metering"]
        SPLIT --> T1["tenant-001 (Basic)<br/>$1,200"]
        SPLIT --> T2["tenant-002 (Basic)<br/>$2,400"]
        SPLIT --> T4["tenant-004 (Pro)<br/>$4,500"]
        SPLIT --> PLAT["Platform / shared<br/>$1,900"]
    end
```

| Architecture Pattern | Cost Attribution Complexity |
|---------------------|----------------------------|
| Single-tenant (dedicated infrastructure) | Low (Direct mapping) |
| Multi-tenant with namespace isolation | Medium (Namespace-level allocation) |
| Multi-tenant with shared pods/services | High (Proportional allocation required) |
| Hybrid multi-tenant | Very High (Mixed allocation strategies) |

## How this module solves it

AWS provides **EKS Split Cost Allocation**: a native feature that allocates EC2 costs to individual Kubernetes pods based on their resource requests and usage. Combined with Kubernetes labels (like `tenant: acme-corp`), you get per-tenant cost attribution without third-party tooling.

```mermaid
flowchart LR
    subgraph EKS["EKS Cluster"]
        direction TB
        P1["Pod: tenant-001<br/>Labels: tenant, tier"]
        P2["Pod: tenant-002<br/>Labels: tenant, tier"]
        P4["Pod: tenant-004<br/>Labels: tenant, tier"]
    end

    subgraph SERVICES["Tenant Data Services"]
        direction TB
        DDB["DynamoDB<br/>Shared + Dedicated tables"]
        S3["S3<br/>Shared + Dedicated buckets"]
    end

    subgraph METRICS["Usage Instrumentation"]
        CW["CloudWatch Metrics<br/>Per-tenant request counts"]
        LAMBDA["Lambda Aggregator<br/>Usage ratios (hourly)"]
    end

    subgraph COST["Cost Attribution Pipeline"]
        direction TB
        CUR["CUR 2.0 with<br/>Split Cost Allocation Data"]
        GLUE["Glue Catalog"]
        ATHENA["Athena Views<br/>eks_workload_costs<br/>tenant_service_costs<br/>eks_tenant_infra_costs"]
    end

    subgraph VIS["Cost Visibility"]
        QS["QuickSight Dashboard<br/>Per-tenant cost breakdown"]
    end

    EKS -->|"EC2 split costs"| CUR
    SERVICES -->|"DDB/S3 line items"| CUR
    EKS --> METRICS
    CW --> LAMBDA
    LAMBDA -->|"usage_ratios CSV"| GLUE
    CUR --> GLUE --> ATHENA --> QS
```

## What you'll do in this module

- **Why Cost Visibility Matters**: Understand unit economics and the business impact of poor cost attribution in SaaS.
- **EKS Split Cost Allocation**: See how pod-level cost attribution works and what has to be enabled to get it.
- **Label-Based Tenant Costing**: See how Kubernetes labels map to cost dimensions in Cost and Usage Reports.
- **Cost Analysis**: Open the QuickSight dashboard built on the CUR data and read per-tenant cost for the tenants you onboarded.

:::alert{type="info"}
**AI is a per-tenant cost too.** The AI Game Host calls Amazon Bedrock on every guess, so each tenant also generates model usage cost. Pro tenants run Amazon Nova Lite, which costs more per token than the Amazon Nova Micro model used by Basic tenants, so the tier that pays more also spends more on AI. Bedrock usage appears as its own line item in the Cost and Usage Report, which lets you attribute AI spend per tenant alongside the compute and data costs this module focuses on.
:::
