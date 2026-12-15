---
title: "Tiering Architecture with kro"
weight: 200
---


## Tier architecture (shared vs dedicated resources) with kro


![Animated diagram showing kro orchestrating multiple AWS resources and Kubernetes workloads from a single tenant ResourceGraphDefinition](/static/images/200-tenant-blueprints/saas_capabilities_workshop_diagrams_kro.gif)

The diagram illustrates how kro transforms tenant provisioning through `ResourceGraphDefinitions (CRD)`. A single tenant configuration triggers kro to orchestrate multiple AWS resources, DynamoDB tables, S3 buckets, IAM roles, and Kubernetes workloads as a cohesive unit. Instead of managing individual resource manifests, you define the blueprint once and let kro handle the complexity of creating, configuring, and connecting all components for each tenant.

You can check the RGD manifests at `saas-platform-configs/resourceGraphs`

```
resourceGraphs/
├──   ...
├── gaming-application.yaml - Guessing Game App manifests
├── shared-resources.yaml - AWS shared resources for Basic Tier (DynamoDB Table and S3)
├── tenant-basic-tier.yaml - Tier Basic resources
├── tenant-iam-role.yaml - Tenants IAM Roles and Policies
├── tenant-main.yaml - RGD main to orchestrated the others
└── tenant-pro-tier.yaml - Tier Pro resources
```

This folder contains kro ResourceGraphDefinition blueprints that define reusable tenant provisioning patterns. Each file represents a modular component: the main tenant orchestrator, tier-specific configurations (basic/pro), IAM role setup, and the gaming application deployment.


**Key Concepts: Tier-Based Differentiation**:

kro uses [CEL Expressions](https://kro.run/docs/concepts/rgd/cel-expressions) with [Conditionals](https://kro.run/docs/concepts/rgd/resource-definitions/conditional-creation) to handle tier-based differences. These expressions are evaluated at resource creation time based on schema values, allowing you to define resources that are only provisioned when specific conditions are met - for example, deploying different configurations for basic versus pro tier tenants.

The `tenant-main.yaml` ResourceGraphDefinition serves as the orchestrator that routes tenant deployments to the appropriate tier-specific package based on the tenant's tier value:

:::code{language=yaml showLineNumbers=false showCopyAction=false}
# Conditional: Deploy Basic Tier Package
    - id: basicPackage
      includeWhen:
        - ${schema.spec.tier == "basic"}
      template:
        apiVersion: kro.run/v1alpha1
        kind: TenantBasicPackage
        ...

# Conditional: Deploy Pro Tier Package
    - id: proPackage
      includeWhen:
        - ${schema.spec.tier == "pro"}
      template:
        apiVersion: kro.run/v1alpha1
        kind: TenantProPackage
   ...

:::

In this example, the `basicPackage` resource is only provisioned when a tenant's tier is set to "basic", enabling dynamic, tier-specific deployments from a single blueprint. This pattern allows you to maintain one unified tenant interface while automatically provisioning the correct resources (shared for Basic, dedicated for Pro) based on the tier specification.

**Verify the ResourceGraphDefinitions were deployed in the *data-plane* cluster:**

All RGDs are already installed on the Data Plane cluster by the pre-configured GitOps workflow, as you verified in the [GitOps Repositories](/100-introduction/210-gitops-repositories) section.

You can check this at the Argo CD on `Control Plane Cluster` filtering by `saas-data-plane-platform` application.

![argo-rgd-platform](/static/images/300-tenant-tiering-onboarding/argo-rgd-saas-data-place-platform.png)

Or verify by running the command below:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl config use-context data-plane
kubectl get resourcegraphdefinition
:::
<!-- prettier-ignore-end -->

**Sample output:**

:::code{showCopyAction=false language=bash}
NAME                       APIVERSION   KIND                     STATE    READY   AGE
gaming-application         v1alpha1     GamingApplication        Active   True    20m
shared-resources-package   v1alpha1     SharedResourcesPackage   Active   True    20m
tenant-basic-package       v1alpha1     TenantBasicPackage       Active   True    20m
tenant-iam-role            v1alpha1     TenantIAMRole            Active   True    20m
tenant-main                v1alpha1     Tenant                   Active   True    20m
tenant-pro-package         v1alpha1     TenantProPackage         Active   True    20m
:::


Now that you understand the tiering strategy using kro, let's explore how to automate tenant onboarding using a GitOps approach.
