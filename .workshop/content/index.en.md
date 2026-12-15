---
title: "SaaS on Amazon EKS"
weight: 0
terminalLocation: editor
---

**The Challenge:** When SaaS providers modernize to scale, they quickly discover that automation and platform engineering become essential enablers for growth, helping address these challenges:

1. **Platform setup complexity** - Manual infrastructure provisioning and toolchain integration
2. **Slow tenant onboarding** - Manual provisioning processes that don't scale
3. **Security isolation challenges** - Shared environments without proper tenant boundaries
4. **Unknown per-tenant costs** - No visibility into resource consumption and profitability

This workshop showcases how [Amazon EKS managed capabilities](https://docs.aws.amazon.com/eks/latest/userguide/capabilities.html) transform these challenges into automated, scalable operations.

## What will I learn

In this workshop, you'll learn how to build and scale multi-tenant SaaS platforms using [Amazon EKS Auto Mode](https://aws.amazon.com/eks/auto-mode/) and Amazon EKS managed capabilities (Argo CD, kro, ACK). Through hands-on labs, you'll systematically address each of these pain points with modern platform engineering practices.

You'll focus on multi-tenant deployment orchestration, environment management, and operational governance at scale, delivering developer productivity as an outcome while achieving operational scale for SaaS platforms.

:image[Architecture diagram of the complete multi-cluster SaaS platform built throughout this workshop, spanning control plane and data plane EKS clusters]{src="/static/images/intro.png" width=1000 disableZoom=true}

*Throughout this workshop, you'll build this complete multi-cluster SaaS platform step by step, learning how each component contributes to solving the challenges outlined above.*

:::alert{type="info"}
**Note:** The add-ons shown in the diagram may not be deployed in this workshop. They're included to demonstrate how the platform architecture supports various tools and capabilities.
:::

## Target audience

This workshop is intended for Platform Engineers, DevOps Engineers, SaaS Architects, Cloud Engineers, and technical leaders building **multi-tenant SaaS platforms** at scale.

## Prerequisites

This is a 300-level workshop focusing on **Amazon EKS managed capabilities**. It is recommended that the audience have:

- Basic understanding of Kubernetes concepts and Amazon EKS
- Experience with GitOps workflows
- Understanding of multi-tenant architecture patterns
- Basic knowledge of AWS services

**Recommended preparation:**
- If you want to learn more about EKS fundamentals, visit the [EKS Workshop](https://www.eksworkshop.com/)
- For Amazon EKS Auto Mode, see the [EKS Auto Mode Workshop](https://catalog.workshops.aws/eks-auto-mode/en-US)

## AWS Account Requirements and Costs

:::alert{type="warning"}
**Important:** This workshop deploys resources that incur AWS charges. Be sure to clean up all resources after completing the workshop to avoid ongoing costs.
:::

### Account Requirements

To run this workshop in your own AWS account, you need:

- An AWS account with **AdministratorAccess** permissions
- **AWS IAM Identity Center** enabled in your account (required for Argo CD and QuickSight integration)
- The ability to deploy resources in your chosen region (default: your current region)
- No existing QuickSight subscription (the workshop provisions one with Enterprise edition)

### Services Deployed

| Category | AWS Services |
| --- | --- |
| **Compute** | Amazon EKS (2 clusters in Auto Mode), AWS CodeBuild |
| **Networking** | Amazon VPC (3 AZs, NAT Gateway), Application Load Balancers |
| **Storage** | Amazon S3 (4 buckets), Amazon ECR |
| **Source Control** | AWS CodeCommit (3 repositories) |
| **Analytics** | Amazon QuickSight (Enterprise), Amazon Athena, AWS Glue |
| **Identity** | AWS IAM Identity Center, AWS Secrets Manager |
| **Orchestration** | EKS Capabilities (Argo CD, ACK, kro) |
| **Tenant Resources** | Amazon DynamoDB, Amazon S3 (provisioned dynamically per tenant via ACK) |

### Estimated Costs

The estimated cost to run this workshop is **~$7–10 per hour** with all resources deployed. The primary cost drivers are:

| Service | Estimated Hourly Cost | Notes |
| --- | --- | --- |
| Amazon EKS (2 clusters) | ~$0.20 | $0.10/hr per cluster control plane |
| EKS Auto Mode compute | ~$3.00–5.00 | Varies based on tenant workloads deployed |
| NAT Gateway | ~$0.045 + data | Single NAT Gateway |
| Amazon QuickSight | ~$0.30 | Enterprise edition (per-session pricing) |
| CodeBuild, ECR, S3, Glue | ~$0.50 | Minimal usage during workshop |
| Application Load Balancers | ~$0.50 | Per ALB-hour + LCU charges |

:::alert{type="info"}
**Cost optimization:** EKS Auto Mode automatically scales compute based on workload demand. Costs will be lower during initial setup and increase as you deploy tenant workloads in later modules. The single NAT Gateway configuration keeps networking costs minimal for a workshop environment.
:::

## Workshop Labs

The hands-on labs take about 1 hour 40 minutes in total, split across five modules. Allow longer if you are running the workshop in your own account, since the infrastructure deployment adds roughly 45 minutes.

### Getting Started

Follow one of these two pages, not both.

| Page | Description | Duration |
| --- | --- | --- |
| **At an AWS Event** | Access the IDE and AWS console for an AWS-hosted event. | ⏱️ 5 min |
| **In your AWS account** | Deploy the workshop infrastructure yourself with CloudFormation. | ⏱️ 45 min |

### Module 0: Platform Engineering & Scaling Operational Efficiency (~10 min)

| Page | Description | Duration |
| --- | --- | --- |
| **Explore Pre-Configured Environment** | Verify the two EKS Auto Mode clusters and the managed Argo CD, kro and ACK capabilities. | ⏱️ 4 min |
| **GitOps Repositories** | Examine the two CodeCommit repositories and the Argo CD Applications already syncing from them. | ⏱️ 3 min |
| **Accessing Argo CD** | Set up the Identity Center user and sign in to the Argo CD dashboard. | ⏱️ 3 min |

### Module 1: Tenant Blueprints (~20 min)

| Page | Description | Duration |
| --- | --- | --- |
| **The Number Guessing Game** | Deploy the gaming application in mock-data mode. | ⏱️ 5 min |
| **Services Integration with ACK** | Provision a DynamoDB table, S3 bucket, IAM role and Pod Identity from Kubernetes manifests, then switch the app onto real AWS services. | ⏱️ 5 min |
| **Streamlining Blueprints with kro** | Package the application and its infrastructure into one reusable ResourceGraphDefinition. | ⏱️ 10 min |

### Module 2: Tenant Tiering and Onboarding (~35 min)

| Page | Description | Duration |
| --- | --- | --- |
| **Tenant Tiering Strategy** | Compare what Basic and Pro tiers get across compute, data and AI model. | ⏱️ 10 min |
| **Tiering Architecture with kro** | See how conditional resources in a ResourceGraphDefinition route a tenant to its tier. | ⏱️ 10 min |
| **Onboard a Basic Tier Tenant** | Commit a `Tenant` resource and watch Argo CD and kro provision three Basic tenants on shared infrastructure. | ⏱️ 5 min |
| **Onboard a Pro Tier Tenant** | Onboard a Pro tenant and compare its dedicated bucket, table, NodePool and HPA against the Basic tier. | ⏱️ 5 min |
| **Offboarding tenants** | Remove a tenant with a single Git commit. | ⏱️ 5 min |

### Module 3: Tenant Isolation & Security (~20 min)

| Page | Description | Duration |
| --- | --- | --- |
| **Shared vs. Dedicated Compute** | Observe pool versus silo node placement and the taints that enforce it. | ⏱️ 4 min |
| **Cluster-Scope Network Policies** | Prove that one tenant cannot reach another's pods, even on a shared node. | ⏱️ 4 min |
| **Namespace-Scope Network Policies & DNS Egress** | Prove that tenant pods reach AWS endpoints but not the public internet. | ⏱️ 4 min |
| **Identity & Data Isolation with Pod Identity** | Prove that per-tenant IAM roles block cross-tenant S3, DynamoDB and Bedrock access. | ⏱️ 4 min |
| **Runtime Guardrails: PSA, Quotas, and Limits** | Watch Pod Security Admission reject a privileged pod and a quota cap an oversized one. | ⏱️ 4 min |

### Module 4: Tenant Cost Allocation (~10 min)

| Page | Description | Duration |
| --- | --- | --- |
| **EKS Split Cost Allocation** | Understand per-tenant unit economics and how pod-level cost attribution works. | ⏱️ 5 min |
| **Cost Allocation Architecture** | Follow the CUR, Athena and QuickSight pipeline and open the per-tenant cost dashboard. | ⏱️ 5 min |
