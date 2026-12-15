---
title: "Tenant Tiering and Onboarding"
weight: 300
---

In this section, you'll learn the Tiering strategy and how to implement automated tenant onboarding for multi-tenant SaaS applications using GitOps principles with Argo CD ApplicationSets and kro ResourceGraphDefinitions. You'll gain hands-on experience provisioning tenant infrastructure across different tiers through declarative Git-based workflows.

## What You'll Learn

- **Argo CD ApplicationSets**: How to automate tenant deployments across multiple clusters using the cluster generator pattern
- **kro ResourceGraphDefinitions**: Creating reusable tenant infrastructure templates that generate multiple Kubernetes resources from a single custom resource
- **GitOps Workflow**: Implementing end-to-end tenant onboarding from Git commit to running workload
- **Tenant Tier Differentiation**: Configuring different resource allocations and scaling behaviors for Basic and Pro tenant tiers

## Overview: GitOps-Based Tenant Onboarding

Traditional tenant onboarding often involves manual steps, custom scripts, or imperative API calls that can be error-prone and difficult to audit. GitOps transforms this process by treating tenant configurations as declarative code stored in Git, enabling:

**Declarative Infrastructure**: Each tenant is defined as a YAML configuration file in a Git repository. The desired state is explicit and version-controlled.

**Automated Synchronization**: Argo CD continuously monitors the Git repository and automatically applies changes to your Kubernetes clusters, eliminating manual deployment steps.

**Audit Trail**: Every tenant onboarding, modification, or deletion is tracked through Git commits, providing complete visibility into who changed what and when.

**Self-Service Capabilities**: Platform teams can enable developers to onboard tenants by simply committing configuration files, without requiring deep Kubernetes expertise.

**Consistency and Repeatability**: The same process works identically across development, staging, and production environments, reducing configuration drift.

### How It Works

When you commit a new tenant configuration file to Git, the following automated workflow executes:

1. Argo CD detects the change through webhooks or polling
1. Argo CD synchronizes the tenant configuration to the target cluster
1. kro receives the `Tenant` custom resource and routes it to the tier-specific package
1. kro resolves the dependency graph and creates all required Kubernetes resources in the correct order, so each resource has what it needs before it's created
1. ACK provisions AWS resources like S3 buckets, DynamoDB tables and IAM roles
1. Kubernetes schedules the tenant workload pods
1. EKS Auto Mode provisions compute nodes if additional capacity is needed
1. The tenant application becomes available at its ingress endpoint

This entire process happens automatically, with full visibility through Argo CD's UI and CLI.

You'll now practice onboarding Basic and Pro tenants to a multi-tenant SaaS platform using GitOps, then we'll explain what happened behind the scenes and help you understand the system through practical experience.


## What You'll Build

By the end of this section, you'll have:
- Onboarded a Basic tier tenant using a shared S3 bucket and DynamoDB table
- Onboarded a Pro tier tenant with dedicated resources
- Learned how tenant tiers enable different service levels
- Understood how GitOps automates infrastructure provisioning

## Let's Get Started!

Let's provision our first tenant using GitOps!


