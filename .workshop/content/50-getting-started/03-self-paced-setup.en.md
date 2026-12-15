---
title: "In your AWS account"
weight: 52
---

**Note**: Quick-create links are provided for `us-east-1` and `us-west-2`. To deploy in another supported region (`eu-west-1` or `us-east-2`), download the template at the bottom of this page and run it there.


## Prerequisites

1. Access to an AWS account with permissions to provision these resources: VPC, IAM, EKS, ECR, Identity Center
2. CloudFormation access to execute the installation
3. The IAM Identity Center instance needs to be located on the same region as the deployment target

## Cost

Provisioning this workshop environment in our AWS account will create resources that incur costs. The [cleanup](/1000-cleanup) section provides instructions to remove these resources, preventing further charges.

## Bootstrapping the environment

Let's use the AWS CloudFormation quick-create links below to launch the template in our preferred AWS region. The CloudFormation output will provide the IDE URL and password for the workshop.

:::alert{header="Increase VPC Quota" type=warning}
The CloudFormation stack deploys 2 VPCs and EKS clusters. Since AWS imposes a default limit of 5 VPCs per region, request a VPC quota increase in Service Quotas before deployment to prevent stack creation failures.

:button[Open Service Quotas]{target="\_blank" href="https://console.aws.amazon.com/servicequotas/home/services/vpc/quotas/L-F678F1CE" variant="normal" iconName="external" iconAlign="right"}
:::

Launch the stack in the region you want to use:

:button[Launch in us-east-1]{target="\_blank" href="https://us-east-1.console.aws.amazon.com/cloudformation/home#/stacks/quickcreate?templateUrl=https://ws-assets-prod-iad-r-iad-ed304a55c2ca1aee.s3.us-east-1.amazonaws.com/9ca443ae-a1d7-4292-8068-000002ffce20/workshop-team-stack-self.json&stackName=workshop-team-stack&param_RepositoryRef=VAR::MANIFESTS_REF" variant="primary" iconName="external" iconAlign="right"}

:button[Launch in us-west-2]{target="\_blank" href="https://us-west-2.console.aws.amazon.com/cloudformation/home#/stacks/quickcreate?templateUrl=https://ws-assets-prod-iad-r-pdx-f3b3f9f1a7d6a3d0.s3.us-west-2.amazonaws.com/9ca443ae-a1d7-4292-8068-000002ffce20/workshop-team-stack-self.json&stackName=workshop-team-stack&param_RepositoryRef=VAR::MANIFESTS_REF" variant="primary" iconName="external" iconAlign="right"}

Leave the stack name as `workshop-team-stack`, acknowledge the IAM capabilities checkbox, and create the stack.

:::alert{header=Note type=success}
This process might take approximately 45 minutes to complete.
:::

To deploy in another region, we can download the CloudFormation template and run it in our preferred region.

:button[CloudFormation Template]{variant="primary" href=":assetUrl{path="workshop-team-stack-self.json" source=s3}" download}
