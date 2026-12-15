---
title: "GitOps Repositories"
weight: 210
---

Your workshop uses three repositories hosted on [AWS CodeCommit](https://aws.amazon.com/codecommit/). Two of them drive the GitOps workflows for the platform, and all three were pushed during environment provisioning:

| Repository | Purpose | Managed by |
|------------|---------|------------|
| `saas-platform-configs` | Tenant blueprints (kro RGDs) and platform automation | Platform team |
| `saas-workloads` | Tenant instances and isolation policies | Onboarding workflow |
| `saas-gaming-app` | Gaming application source code (built into the tenant container image) | App team |

Keeping platform configuration and tenant workloads in separate repositories means platform updates don't trigger tenant redeployments, and you can add thousands of tenants without touching platform code.

Local working copies live in `/home/ec2-user/environment` in your VS Code server. List them:

:::code{showCopyAction=true showLineNumbers=false language=bash}
ls -l /home/ec2-user/environment
:::

You can expect the following output:

:::code{showCopyAction=false language=bash}
-----Omitted output
drwxr-xr-x.  2 ec2-user ec2-user     6 Jan 13 22:24 saas-gaming-app
drwxr-xr-x.  6 ec2-user ec2-user    82 Jan 13 22:25 saas-platform-configs
drwxr-xr-x.  4 ec2-user ec2-user    44 Jan 13 22:25 saas-workloads
:::

## What's inside the repositories

The `saas-platform-configs` repository holds the six kro ResourceGraphDefinitions (the tenant blueprints) and the Argo CD ApplicationSet that deploys them. The `saas-workloads` repository holds the `tenants/` directory (where tenant onboarding happens), lab examples for later modules, and the ApplicationSet that syncs tenants to the data plane:

:::code{showCopyAction=false language=bash}
saas-platform-configs/                    saas-workloads/
├── applicationsets                       ├── applicationsets
│   └── platform-configs.yaml             │   └── tenant-config.yaml
└── resourceGraphs                        ├── examples        # lab files for later modules
    ├── gaming-application.yaml           │   ├── ack
    ├── shared-resources.yaml             │   ├── app
    ├── tenant-basic-tier.yaml            │   ├── kro
    ├── tenant-iam-role.yaml              │   └── security
    ├── tenant-main.yaml                  └── tenants         # tenant onboarding happens here
    └── tenant-pro-tier.yaml                  └── cluster-policies.yaml
:::

The key idea: when you drop a `Tenant` custom resource into `saas-workloads/tenants/` and push, Argo CD deploys it to the data plane and kro provisions the full tenant environment (namespace, application, IAM role, and AWS resources via ACK) based on the tenant's tier. You'll do exactly that in the :link[Tenant Tiering and Onboarding]{href="/300-tenant-tiering-onboarding"} module.

::::expand{header="How the tenant blueprints compose (optional deep dive)"}

Each ResourceGraphDefinition registers a custom resource on the data plane cluster:

| File | Custom Resource | Purpose |
|------|----------------|---------|
| `tenant-main.yaml` | `Tenant` | Top-level orchestrator, routes to the basic or pro package based on tier |
| `tenant-basic-tier.yaml` | `TenantBasicPackage` | Basic tier: references shared S3/DynamoDB, creates IAM + app |
| `tenant-pro-tier.yaml` | `TenantProPackage` | Pro tier: creates dedicated S3/DynamoDB/NodePool, IAM + app |
| `tenant-iam-role.yaml` | `TenantIAMRole` | IAM Role, Policies, ServiceAccount, PodIdentityAssociation |
| `gaming-application.yaml` | `GamingApplication` | Deployment, Service, Ingress, ConfigMap, HPA |
| `shared-resources.yaml` | `SharedResourcesPackage` | Shared S3 bucket and DynamoDB table for basic tier tenants |

Creating a `Tenant` with a tier makes kro process `tenant-main`, which conditionally creates either a `TenantBasicPackage` or `TenantProPackage`. Those in turn create `TenantIAMRole` and `GamingApplication` resources, all resolved through the dependency graph.

:image[kro Blueprint Concept]{src="/static/images/kro-blueprint-concept.png" width=800 disableZoom=true}

*Platform Engineers create ResourceGraph blueprints (center), Dev Teams instantiate them (left), and kro orchestrates resource creation including AWS services via ACK (right).*

::::

::::expand{header="How the ApplicationSets work (optional deep dive)"}

Both `applicationsets/` files were applied to the control plane cluster (where Argo CD runs) during provisioning. Each is an [Argo CD ApplicationSet](https://argo-cd.readthedocs.io/en/latest/user-guide/application-set/), a template that generates one Application per matching cluster:

- `platform-configs.yaml` matches clusters labeled `cluster.saas.aws/type: data-plane` and syncs the `resourceGraphs/` directory to them, generating the `saas-data-plane-platform` Application.
- `tenant-config.yaml` matches the same clusters and syncs the `tenants/` directory, generating the `saas-data-plane-tenants` Application. The `examples/` directory is excluded, so lab files are never deployed automatically.

Because the generators select clusters by label, adding a new data plane cluster to the platform requires no new Argo CD configuration. Registering the cluster with Argo CD is enough, and the ApplicationSets generate its Applications automatically. That's the hub-spoke model: one Argo CD on the control plane managing any number of data plane clusters.

The `tenants/cluster-policies.yaml` file already synced by the tenants Application defines two cluster-scoped network policies: one blocks cross-tenant ingress traffic, the other allows platform egress (DNS and Pod Identity) for all tenant namespaces. You'll test both in the :link[Tenant Isolation]{href="/400-tenant-isolation"} module.

::::

## Verify the GitOps workflows

Your terminal has `kubectl` contexts pre-configured for both clusters. Check them:

:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl config get-contexts
:::

You can expect both contexts, with aliases `control-plane` and `data-plane`:

:::code{showCopyAction=false language=bash}
CURRENT   NAME            CLUSTER                                                         AUTHINFO
*         control-plane   arn:aws:eks:us-east-1:123456789012:cluster/saas-control-plane   ...
          data-plane      arn:aws:eks:us-east-1:123456789012:cluster/saas-data-plane      ...
:::

List the Argo CD Applications on the control plane cluster:

:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl --context control-plane get applications -n argocd
:::

You can expect both Applications synced and healthy:

:::code{showCopyAction=false language=bash}
NAME                       SYNC STATUS   HEALTH STATUS
saas-data-plane-platform   Synced        Healthy
saas-data-plane-tenants    Synced        Healthy
:::

Confirm the six tenant blueprints are active on the data plane cluster:

:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl --context data-plane get resourcegraphdefinition
:::

You can expect all six RGDs in `Active` state:

:::code{showCopyAction=false language=bash}
NAME                       APIVERSION   KIND                     STATE    READY   AGE
gaming-application         v1alpha1     GamingApplication        Active   True    20m
shared-resources-package   v1alpha1     SharedResourcesPackage   Active   True    20m
tenant-basic-package       v1alpha1     TenantBasicPackage       Active   True    20m
tenant-iam-role            v1alpha1     TenantIAMRole            Active   True    20m
tenant-main                v1alpha1     Tenant                   Active   True    20m
tenant-pro-package         v1alpha1     TenantProPackage         Active   True    20m
:::

The platform foundation is in place: blueprints deployed, isolation policies applied, and tenant onboarding one Git commit away. Next, you'll sign in to the Argo CD dashboard to see these workflows visually.
