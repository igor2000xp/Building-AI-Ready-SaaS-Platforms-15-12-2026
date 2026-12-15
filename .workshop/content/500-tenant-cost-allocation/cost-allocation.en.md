---
title: "Cost Allocation Architecture"
weight: 502
---

This page explains how the SaaS Gaming platform attributes AWS costs to individual tenants. The goal is to answer one question: *what does each tenant cost to serve?*

Two tenant models make this tricky:

- **Pro tenants** have dedicated DynamoDB tables and S3 buckets, so their costs map 1:1 to AWS resources.
- **Basic tenants** share a DynamoDB table and S3 bucket, so a single AWS cost line has to be split across multiple tenants.

The platform handles both by combining AWS Cost and Usage Reports (CUR) with per-tenant usage metrics collected from the application.

## High-Level Flow

```mermaid
flowchart LR
    APP["Gaming App<br/>(EKS Pods)"]
    CW["CloudWatch<br/>Per-tenant usage metrics"]
    LAMBDA["Lambda<br/>Hourly usage ratios"]
    CUR["AWS CUR 2.0<br/>EKS + DynamoDB + S3 costs"]
    S3["S3 Bucket<br/>CUR + usage_ratios CSV"]
    ATHENA["Athena Views<br/>Per-tenant cost attribution"]
    QS["QuickSight<br/>Dashboard"]

    APP -->|"PutMetricData"| CW
    CW --> LAMBDA
    LAMBDA -->|"usage_ratios.csv"| S3
    CUR --> S3
    S3 --> ATHENA
    ATHENA --> QS
```

The pipeline has three jobs: **collect usage**, **attribute cost**, **visualize**.

## 1. Collect Usage

Every DynamoDB and S3 call from the gaming app is recorded as a CloudWatch metric under the `SaaSGaming/TenantUsage` namespace, tagged with `TenantId`, `TenantTier`, `Service`, and `Operation`. The `usageMetricsService` in the app handles this; it buffers metrics and flushes them every 10 seconds.

Tenant identity and tier come from environment variables (`TENANT_ID`, `TENANT_TIER`) injected into each pod by the KRO ResourceGraphDefinition ConfigMap.

## 2. Attribute Cost

Cost attribution combines two data sources in Athena:

- **CUR 2.0 data**: AWS-generated billing records, including EKS pod-level split costs and DynamoDB/S3 line items.
- **Usage ratios CSV**: written hourly to S3 by a Lambda that aggregates CloudWatch metrics into per-tenant request shares.

Both are indexed in the `eks_cost_db` Glue catalog and exposed through three Athena views:

| View | What it shows |
|---|---|
| `eks_workload_costs` | EKS pod-level split costs parsed from CUR |
| `tenant_service_costs` | DynamoDB and S3 costs attributed per tenant |
| `eks_tenant_infra_costs` | EKS infrastructure cost per tenant + share of control-plane overhead |

### How the two tenant models are handled

| Tier | AWS resources | Attribution method |
|---|---|---|
| Pro | Dedicated (`gaming-app-tenant-{id}`, `tenant-{id}-assets-{accountId}`) | **Direct**: 100% of the CUR line item goes to the tenant whose ID appears in the resource ARN |
| Basic | Shared (`pool-resources-001-saas-gaming-shared`, `pool-resources-001-{accountId}`) | **Proportional**: the shared cost is multiplied by each tenant's `usage_ratio` from the CSV |

The proportional split is the interesting part. Each basic tenant's share of a shared resource is:

:::code{showCopyAction=false language=sql}
SUM(line_item_unblended_cost * usage_ratio) AS tenant_cost
:::

where `usage_ratio = tenant_request_count / total_service_request_count` for that hour.

:::alert{type="info"}
Tenant tier is always sourced from the `TenantTier` CloudWatch dimension, which originates from the `TENANT_TIER` env var in the pod. Tier is never inferred from tenant ID naming patterns, so both basic and pro tenants can follow the same `tenant-001`, `tenant-002` convention.
:::

## 3. Visualize

A QuickSight dashboard (**EKS Container Cost Dashboard**) reads the three Athena views via an Athena data source and presents three sheets:

- **Cost Overview**: total split cost, cost by cluster, cost by namespace, daily trend.
- **Tenant Service Costs**: DynamoDB and S3 costs per tenant, per service, and per tier.
- **EKS Infra Cost per Tenant**: tenant infrastructure costs including their share of control-plane overhead.

Access is controlled through the `QuickSightAdmins` group in IAM Identity Center.

:image[EKS Container Cost Dashboard showing per-tenant and per-service cost breakdowns]{src="/static/images/cost-allocation-dashboard.png" width=1000 disableZoom=true}

*Sample view of the EKS Container Cost Dashboard.*

### Opening the dashboard

The dashboard is protected by AWS Identity Center, and the **`argo-admin`** Identity Center user has access to it. You'll reach the dashboard through the **AWS access portal** so that you're signed in with the correct (`argo-admin`) identity.

:::alert{type="warning"}
You must have completed the [Accessing Argo CD](/100-introduction/225-argocd-user-management) step first, specifically disabling MFA and resetting the `argo-admin` password. You'll sign in below with that same `argo-admin` username and password.
:::

#### Step 1: Get your AWS access portal URL

From the IDE terminal, build your account's access portal URL:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
echo "https://$(aws sso-admin list-instances --no-paginate \
  --query 'Instances[0].IdentityStoreId' --output text).awsapps.com/start"
:::
<!-- prettier-ignore-end -->

This prints a URL like `https://d-xxxxxxxxxx.awsapps.com/start`.

:::alert{type="info"}
Keep the `--no-paginate` flag. Without it the AWS CLI may append a stray `None` to the output and produce a broken URL.
:::

#### Step 2: Sign in and open the Applications tab

Open that URL in a new browser tab and sign in with:

- **Username:** `argo-admin`
- **Password:** the password you set in [Accessing Argo CD](/100-introduction/225-argocd-user-management)

The portal opens on the **Accounts** tab, which shows **"AWS accounts (0)"**. This is expected. Click the **Applications** tab.

![Click the Applications tab in the AWS access portal](/static/images/500-tenant-cost-allocation/qs-01-applications-tab.png)

#### Step 3: Open the QuickSight application

Click the **`eks-cost-analytics-<your-account-id>`** application tile. QuickSight opens in a new tab.

![Click the eks-cost-analytics application tile](/static/images/500-tenant-cost-allocation/qs-02-app-tile.png)

QuickSight is being rebranded to Amazon Quick, so the interface you land on may be titled either way. The dashboard and its data are the same.

#### Step 4: Dismiss the first-run messages

The first time you open QuickSight it covers the page with a first-run message. Close it with the **×** in its top-right corner.

![Close the QuickSight first-run message](/static/images/500-tenant-cost-allocation/qs-03-close-popup.png)

::alert[You may get a "Welcome to Amazon Quick" splash, a "We've been busy building" release-notes dialog with a **Jump in** button, or both in sequence. A smaller "All important visuals in one place" tip can also appear on the right, which you dismiss with **Done**. None of them affect the dashboard or its data.]{type="info"}

#### Step 5: Open the dashboard

In the left navigation, find **Dashboards** and open **EKS Container Cost Dashboard**. Depending on which QuickSight layout your account has, **Dashboards** either sits under a **QUICK SIGHT** heading or appears directly in the list:

![Click Dashboards in the QuickSight left navigation](/static/images/500-tenant-cost-allocation/qs-04-dashboards-menu.png)

::alert[On the newer chat-first home page, clicking **Dashboards** does not always navigate on the first attempt. If the dashboard list does not appear, use the direct URL below instead.]{type="info"}

Print the direct dashboard URL from the IDE terminal if you need it:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
echo "https://${AWS_REGION}.quicksight.aws.amazon.com/sn/account/eks-cost-analytics-${AWS_ACCOUNT_ID}/dashboards/eks-cost-dashboard"
:::
<!-- prettier-ignore-end -->

Open that URL in the tab where QuickSight is already signed in. Either route lands you on the **EKS Container Cost Dashboard** with three sheets across the top: **Cost Overview**, **Tenant Service Costs**, and **EKS Infra Cost per Tenant**.

![EKS Container Cost Dashboard rendered](/static/images/500-tenant-cost-allocation/qs-05-dashboard.png)

The **Total Split Cost** figure is the pod-level EC2 cost that EKS Split Cost Allocation attributed across your workloads. **Cost by Namespace** is the answer this module set out to find: because each tenant runs in its own namespace, the bars give you a per-tenant cost, with the Pro tenant `tenant-004` costing more than the Basic tenants on shared infrastructure. The **Cluster** and **Namespace** controls at the top filter every visual on the sheet.

::alert[The dashboard reads from a pre-generated Cost and Usage Report, so the figures and namespaces you see will not match your own tenants exactly. The shape of the data is what matters here.]{type="info"}


:::alert{type="warning"}
If you instead land on a **"Quick / Console admin"** page that says *"You are signed in with IAM permissions…"*, your browser opened QuickSight with your AWS **console** identity rather than the `argo-admin` Identity Center identity. Go back and open the dashboard from the **AWS access portal** (Steps 1-3). That is the session with dashboard access.
:::

## Workshop vs Production

:::alert{type="info"}
In production, CUR 2.0 Parquet files are delivered by the AWS **Data Exports** feature, refreshed at least daily. Data Exports takes 24–48 hours to begin populating after being enabled.

To avoid that delay, this workshop uploads a pre-generated static Parquet file S3 bucket, which the `eks-cur-crawler` Glue crawler indexes into the `scad_cca_raw` table.

:::

