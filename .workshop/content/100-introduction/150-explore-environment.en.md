---
title: "Explore Pre-Configured Environment"
weight: 150
---

## What's already prepared for you

Your environment has been pre-configured with the foundational infrastructure needed to build a scalable, multi-tenant SaaS platform on Kubernetes. The diagram below shows the complete architecture that's ready for you to use:

:image[Pre-Configured Infrastructure]{src="/static/images/pre-configured.png" width=1000 disableZoom=true}

:::alert{type="info"}
All commands in this workshop should be run in the VS Code Server terminal.
:::

Explore each component in detail.

### Amazon EKS Clusters with EKS Capabilities

This workshop uses a **multi-cluster architecture** with two specialized EKS Auto Mode clusters:

- **Control Plane Cluster (saas-control-plane)**: Used for fleet control, deploying add-ons, and vending definitions like ResourceGraphDefinitions (kro) or any default configurations clusters should have. 
- **Data Plane Cluster (saas-data-plane)**: The execution environment where tenant workloads run. Has its own Argo CD instance for deploying and managing tenant applications in isolation.

This separation follows the **hub-spoke pattern**, the control plane (hub) acts as the centralized management for multiple data plane clusters (spokes), enabling you to scale tenant capacity by adding more data plane clusters without increasing management complexity.

Open your VS Code server terminal, and follow the below commands to get a full view of the environment.

**Verify both clusters exist:**

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
aws eks list-clusters --region ${AWS_REGION}
:::
<!-- prettier-ignore-end -->

Sample output:

:::code{showCopyAction=false language=json}
{
    "clusters": [
        "saas-control-plane",
        "saas-data-plane"
    ]
}
:::

**Verify EKS Auto Mode:**

You can verify Auto Mode status for both the data and control plane using the CLI:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
aws eks describe-cluster --name saas-control-plane --region ${AWS_REGION} \
 --query 'cluster.{name:name,status:status,version:version,computeConfig:computeConfig,accessConfig:accessConfig}' \
 --output json
:::
<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
aws eks describe-cluster --name saas-data-plane --region ${AWS_REGION} \
 --query 'cluster.{name:name,status:status,version:version,computeConfig:computeConfig,accessConfig:accessConfig}' \
 --output json
:::
<!-- prettier-ignore-end -->

Sample output of control-plane cluster:

:::code{showCopyAction=false language=json}
{
    "name": "saas-control-plane",
    "status": "ACTIVE",
    "version": "1.35",
    "computeConfig": {
        "enabled": true,
        "nodePools": [
            "general-purpose",
            "system"
        ],
        "nodeRoleArn": "arn:aws:iam::123456789012:role/saas-control-plane-eks-auto-..."
    },
    "accessConfig": {
        "authenticationMode": "API_AND_CONFIG_MAP"
    }
}
:::

The `"enabled": true` in `computeConfig` confirms that **EKS Auto Mode is enabled**. Notice the two NodePools:
- **general-purpose**: Used for running your tenant workloads in this workshop
- **system**: Reserved for Kubernetes system components

These NodePools are automatically managed by EKS Auto Mode (which uses a fully managed Karpenter as the scaling engine) to provision and scale nodes based on workload requirements. You can add custom NodePools later by referring to the [Karpenter NodePool configuration](https://karpenter.sh/docs/concepts/nodepools/).

**Verify EKS Capabilities:**

These managed capabilities run in **AWS service-owned accounts**, abstracted from your clusters. AWS handles infrastructure scaling, patching, and updates - eliminating operational overhead so you can focus on building your SaaS platform instead of managing foundational components.

You can also verify managed capabilities using the CLI:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
aws eks list-capabilities --cluster-name saas-data-plane --region ${AWS_REGION}
:::
<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
aws eks list-capabilities --cluster-name saas-control-plane --region ${AWS_REGION}
:::
<!-- prettier-ignore-end -->

Sample output for `saas-data-plane`:

:::code{showCopyAction=false language=json}
{
    "capabilities": [
        {
            "capabilityName": "data-plane-ack",
            "arn": "arn:aws:eks:us-east-1:123456789012:capability/saas-data-plane/ack/data-plane-ack/...",
            "type": "ACK",
            "status": "ACTIVE",
            "version": "46.132.0-eks-1",
            "createdAt": "...",
            "modifiedAt": "..."
        },
        {
            "capabilityName": "data-plane-kro",
            "arn": "arn:aws:eks:us-east-1:123456789012:capability/saas-data-plane/kro/data-plane-kro/...",
            "type": "KRO",
            "status": "ACTIVE",
            "version": "v0.7.0",
            "createdAt": "...",
            "modifiedAt": "..."
        }
    ]
}
:::

Sample output for `saas-control-plane`:

:::code{showCopyAction=false language=json}
{
    "capabilities": [
        {
            "capabilityName": "control-plane-ack",
            "arn": "arn:aws:eks:us-east-1:123456789012:capability/saas-control-plane/ack/control-plane-ack/...",
            "type": "ACK",
            "status": "ACTIVE",
            "version": "46.132.0-eks-1",
            "createdAt": "...",
            "modifiedAt": "..."
        },
        {
            "capabilityName": "control-plane-argocd",
            "arn": "arn:aws:eks:us-east-1:123456789012:capability/saas-control-plane/argocd/control-plane-argocd/...",
            "type": "ARGOCD",
            "status": "ACTIVE",
            "version": "3.1.8-eks-1",
            "createdAt": "...",
            "modifiedAt": "..."
        },
        {
            "capabilityName": "control-plane-kro",
            "arn": "arn:aws:eks:us-east-1:123456789012:capability/saas-control-plane/kro/control-plane-kro/...",
            "type": "KRO",
            "status": "ACTIVE",
            "version": "v0.7.0",
            "createdAt": "...",
            "modifiedAt": "..."
        }
    ]
}
:::

:::alert{type="info"}
Take into account, that only the control-plane EKS cluster has Argo CD EKS Capability enabled. The version numbers shown above are examples. Your environment may show newer versions as AWS continuously updates managed capabilities.
:::

## What you'll do next

The clusters and managed capabilities are running. The other half of the platform is the pair of Git repositories that drive the GitOps workflows, already pushed to CodeCommit and connected to Argo CD. In the next section you'll examine those repositories and verify what Argo CD has deployed from them. After that, you'll sign in to the Argo CD dashboard to see the workflows visually.
