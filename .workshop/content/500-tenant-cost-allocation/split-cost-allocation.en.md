---
title: "EKS Split Cost Allocation"
weight: 501
---

## Why Cost Visibility is Critical for SaaS Profitability

### The SaaS Profitability Challenge

Many SaaS companies know their total infrastructure costs but not what each customer costs to serve. In a multi-tenant architecture where resources are shared, this blind spot leads to mispriced tiers, hidden losses, and margin erosion at scale.

```mermaid
flowchart LR
    subgraph PROBLEM["The Blind Spot"]
        direction TB
        TOTAL["Total Infra Cost: $50K/mo"]
        TOTAL --> UNKNOWN["Per-tenant cost: ???"]
    end

    subgraph REALITY["Hidden Reality"]
        direction TB
        PROFIT["60% of tenants<br/>Highly profitable"]
        BREAK["25% of tenants<br/>Break-even"]
        LOSS["15% of tenants<br/>Unprofitable"]
    end

    UNKNOWN --> PROFIT
    UNKNOWN --> BREAK
    UNKNOWN --> LOSS
```

:::alert{type="warning"}
**The 80/20 rule often applies**: 80% of your profit may come from 20% of customers, while some customers may actually cost you money.
:::

:::alert{type="info"}
**Learn More**: For advanced cost-per-tenant strategies in shared infrastructure scenarios, see:
- [Optimizing Cost Per Tenant Visibility in SaaS Solutions](https://aws.amazon.com/blogs/apn/optimizing-cost-per-tenant-visibility-in-saas-solutions/)
- [VTEX Built a Cost Per Tenant Strategy for Their E-Commerce Platform on AWS](https://aws.amazon.com/blogs/apn/vtex-built-a-cost-per-tenant-strategy-e-commerce-platform-on-aws/)
:::

### Unit Economics for SaaS

Unit economics measure the direct revenues and costs per customer. These metrics determine whether your business scales profitably or just scales losses.

```mermaid
flowchart TB
    subgraph METRICS["Key SaaS Unit Economics"]
        direction LR
        cts["Cost to Serve<br/>Infra + Support + Ops<br/>÷ Customers"]
        margin["Gross Margin<br/>(Revenue - CTS)<br/>÷ Revenue"]
        ltv["Customer LTV<br/>Revenue × Lifespan<br/>- Total Cost"]
        cac["Acquisition Cost<br/>Sales & Marketing<br/>÷ New Customers"]
    end

    subgraph HEALTH["Business Health Indicator"]
        ratio["LTV to CAC Ratio<br/>Target: 3:1 or higher"]
    end

    cts --> margin
    margin --> ltv
    cac --> ratio
    ltv --> ratio
```

:::alert{type="info"}
**Key Metric**: A healthy SaaS company targets an LTV-to-CAC ratio of 3:1 or higher. Each customer generates at least three times their acquisition cost over their lifetime.
:::

### Business Impact of Poor Visibility

Without per-tenant cost data, pricing decisions become risky:

| Scenario | Risk | Business Impact |
|----------|------|-----------------|
| Underpricing heavy users | Margin erosion | Scaling increases losses |
| Overpricing light users | Customer churn | Lost market share |
| Flat-rate pricing without usage data | Adverse selection | Attracts cost-heavy customers |
| Private pricing without cost visibility | Unprofitable discounts | Margin compression on enterprise deals |

:::alert{type="info"}
**Example: The Hidden Loss.** A B2B SaaS company offered unlimited API calls on their enterprise tier. One customer made 10x more API calls than average, with infrastructure costs at 4x their subscription fee. Their "biggest success story" was actually their biggest loss. With cost visibility, they could implement usage-based pricing and renegotiate unprofitable contracts.
:::

### Key Takeaways

- Cost visibility is foundational. Aggregate metrics hide per-tenant profitability variations
- Multi-tenant architectures require granular cost attribution beyond instance-level billing
- Unit economics drive pricing strategy, customer segmentation, and product decisions
- AWS provides native tools (EKS Split Cost Allocation) for pod-level visibility without third-party tooling

---

## Implementing EKS Split Cost Allocation with Label-Level Granularity

### Understanding EKS Split Cost Allocation

#### What is EKS Split Cost Allocation?

EKS Split Cost Allocation is an AWS feature that allocates Amazon EC2 costs to individual Kubernetes pods based on their resource usage. This enables you to see costs at the:

- **Namespace level** - Costs grouped by Kubernetes namespace
- **Workload level** - Costs attributed to deployments, statefulsets, daemonsets
- **Label level** - Costs filtered by custom Kubernetes labels (e.g., tenant, environment, team)

#### How It Works

```mermaid
flowchart TB
    subgraph EC2["EC2 Instance: $100/day"]
        direction LR
        podA["Pod A<br/>tenant-001 (Basic)<br/>40% CPU<br/>──────<br/>$40/day"]
        podB["Pod B<br/>tenant-002 (Basic)<br/>35% CPU<br/>──────<br/>$35/day"]
        podC["Pod C<br/>tenant-004 (Pro)<br/>25% CPU<br/>──────<br/>$25/day"]
    end

    subgraph CUR["CUR 2.0 Split Cost Allocation Data"]
        direction LR
        lineA["line_item: tenant-001 → $40"]
        lineB["line_item: tenant-002 → $35"]
        lineC["line_item: tenant-004 → $25"]
    end

    podA --> lineA
    podB --> lineB
    podC --> lineC
```

#### Cost Allocation Methods

When you opt in to EKS Split Cost Allocation, you choose how pod resource consumption is measured. AWS allocates the shared EC2 cost across pods using both CPU and memory based on the option you select:

| Measurement Option | Description | Use Case |
|--------------------|-------------|----------|
| Resource requests | Allocates EC2 cost by the pod's CPU and memory **requests**. Pods without requests receive no split cost data. | Encourages teams to provision only what they request |
| Amazon Managed Service for Prometheus | Allocates by the higher of pod CPU/memory **requests or actual utilization**. Requires AWS Organizations all-features enabled. | Charges teams for what they actually use |
| Amazon CloudWatch Container Insights | Allocates using Container Insights metrics for clusters running multiple containers on shared EC2 instances. | Granular visibility when Container Insights is already in use |

:::alert{type="info"}
**Accelerated computing instances**: only the **Resource requests** option is supported. Amazon Managed Service for Prometheus and CloudWatch Container Insights do not apply to GPU/accelerator instances.
:::

### What's Required to Enable EKS Split Cost Allocation

The following components have been pre-configured for this workshop. This section explains what each one does so you can replicate it in your own environment.

#### Prerequisites

- ✅ EKS cluster running Kubernetes 1.23 or later
- ✅ Pods configured with CPU and memory **requests** (required for the Resource requests measurement option)
- ✅ A regular or payer account (only these can opt in to split cost allocation data via Cost Management preferences)
- ✅ AWS Cost and Usage Reports (CUR or CUR 2.0 via Data Exports) enabled - split cost allocation data is **not** available in Cost Explorer

#### Component 1: Cost and Usage Reports with SCAD

A CUR 2.0 export must include the `SPLIT_COST_ALLOCATION_DATA` schema element. This tells AWS to emit pod-level cost line items for EKS workloads.

:::alert{type="info"}
**Workshop Note**: CUR has already been enabled for you with the required `SPLIT_COST_ALLOCATION_DATA` schema element.

To enable this in your own accounts, refer to the [AWS documentation on creating Cost and Usage Reports](https://docs.aws.amazon.com/cur/latest/userguide/enabling-split-cost-allocation-data.html).
:::

#### Component 2: Split Cost Allocation in Cost Explorer

EKS Split Cost Allocation must be enabled by opting in through **Cost Management preferences** in the AWS Billing and Cost Management console (not Cost Explorer). When you opt in for Amazon EKS, you select the measurement option (Resource requests, Amazon Managed Service for Prometheus, or CloudWatch Container Insights).

:::alert{type="info"}
**Workshop Note**: Split Cost Allocation for Amazon EKS has already been opted in for you as part of this workshop setup.

To enable this in your own accounts, refer to the [AWS documentation on enabling split cost allocation data](https://docs.aws.amazon.com/cur/latest/userguide/enabling-split-cost-allocation-data.html). Only regular or payer accounts can opt in; once enabled, member accounts can view the data in their Cost and Usage Reports.
:::

#### Component 3: Data Population

:::alert{type="warning"}
**Important**: In production, split cost allocation data can take up to 24 hours to appear in your Cost and Usage Report after opting in. The data shows up in CUR / CUR 2.0 (Data Exports), not in Cost Explorer.
:::

:::alert{type="info"}
**Workshop Note**: Since data population takes time, we have pre-created a Cost and Usage Report with split cost allocation data. This allows you to immediately explore tenant cost allocation without waiting for data to populate.
:::
