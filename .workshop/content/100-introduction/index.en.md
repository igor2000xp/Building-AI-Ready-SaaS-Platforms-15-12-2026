---
title: "Platform Engineering: The Key to SaaS Scale with Amazon EKS"
weight: 100
---

Traditional SaaS platforms struggle with operational overhead, manual processes, and infrastructure complexity. This workshop shows how Platform Engineering principles, combined with AWS managed services, let a small platform team operate a multi-tenant SaaS platform at scale by reducing operational burden.

You take on the role of a platform engineer at AnyGames, a fictional gaming company transforming its standalone Number Guessing Game into a scalable SaaS product. Across the workshop modules you will:

1. Package the gaming application and its AWS infrastructure into reusable tenant blueprints using kro and ACK
2. Onboard basic and pro tier tenants through GitOps, letting Argo CD and kro provision everything automatically
3. Verify tenant isolation across compute, network, identity, data, and runtime layers
4. Attribute per-tenant costs with EKS Split Cost Allocation and QuickSight dashboards

## Three pillars for scalable SaaS platforms

### 1. EKS Auto Mode: Reducing operational overhead
<!-- cspell:disable-next-line -->
:image[Diagram of EKS Auto Mode managing compute, networking, storage, and security so platform teams focus on business value]{src="/static/images/automode.png" width=1000 disableZoom=true}

[EKS Auto Mode](https://aws.amazon.com/eks/auto-mode/) takes responsibility for infrastructure management, eliminating the operational burden of cluster operations. Compute is handled by managed [Karpenter](https://karpenter.sh/) with [Bottlerocket OS](https://aws.amazon.com/bottlerocket/) nodes. Networking components ([AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html), [VPC CNI](https://docs.aws.amazon.com/eks/latest/userguide/managing-vpc-cni.html), [CoreDNS](https://docs.aws.amazon.com/eks/latest/userguide/managing-coredns.html)), the [EBS CSI driver](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html), and [EKS Pod Identity](https://aws.amazon.com/blogs/containers/amazon-eks-pod-identity-a-new-way-for-applications-on-eks-to-obtain-iam-credentials/) are built in and managed by AWS, as is node replacement and component updates during cluster upgrades. Your platform team focuses on business value instead of infrastructure maintenance.

### 2. EKS Capabilities: EKS management beyond core components
:image[Diagram of EKS Capabilities (Argo CD, kro, ACK) running in AWS service-owned accounts, abstracted away from the customer cluster]{src="/static/images/ekscap.png" width=1000 disableZoom=true}

[EKS Capabilities](https://docs.aws.amazon.com/eks/latest/userguide/capabilities.html) run in AWS service-owned accounts, abstracted from your clusters. This workshop uses three of them:

- [Argo CD](https://docs.aws.amazon.com/eks/latest/userguide/argocd.html) drives the GitOps workflows that deploy platform configurations and tenant workloads
- [Kube Resource Orchestrator (kro)](https://docs.aws.amazon.com/eks/latest/userguide/kro.html) turns groups of Kubernetes resources into reusable tenant blueprints
- [AWS Controllers for Kubernetes (ACK)](https://docs.aws.amazon.com/eks/latest/userguide/ack.html) provisions AWS resources (S3, DynamoDB, IAM) directly from Kubernetes manifests

AWS handles scaling, patching, updates, and breaking change analysis for all three, and authentication comes built in through [AWS IAM Identity Center](https://aws.amazon.com/iam/identity-center/). There are no controllers to install or upgrade in your clusters.

### 3. Multi-Tenant SaaS Architecture
:image[Diagram comparing multi-tenant SaaS isolation strategies on EKS: cluster-per-tenant versus namespace-based isolation]{src="/static/images/multi-tenant.png" width=1000 disableZoom=true}

Platform engineers scale SaaS platforms by choosing the right tenant isolation strategy. Whether using cluster-per-tenant for maximum separation or namespace-based isolation for efficiency, the managed capabilities enable automated onboarding for any approach. In this workshop you'll use namespace-based isolation with tier-specific compute placement, network policies, per-tenant IAM roles, and runtime guardrails.

## The workshop architecture

Your environment runs a multi-cluster, hub-spoke architecture:

- The control plane cluster (`saas-control-plane`) is the hub. It runs the managed Argo CD capability and orchestrates deployments to the data plane.
- The data plane cluster (`saas-data-plane`) is the spoke where tenant workloads run, isolated per tenant namespace.

Both clusters use EKS Auto Mode. Two Git repositories in AWS CodeCommit drive the GitOps workflows: `saas-platform-configs` holds shared blueprints and platform policies, and `saas-workloads` holds tenant instances. Argo CD ApplicationSets watch these repositories and keep both clusters in sync. All of this, including the repositories and the Argo CD applications, is already configured and running. Onboarding a tenant later in the workshop is a single Git commit.

## In this module

This module introduces the pre-configured environment. You'll verify the clusters and managed capabilities in [Explore Pre-Configured Environment](150-explore-environment.md), examine the repositories and GitOps workflows in [GitOps Repositories](210-gitops-repositories.md), and sign in to the Argo CD dashboard in [Accessing Argo CD](225-argocd-user-management.md).
