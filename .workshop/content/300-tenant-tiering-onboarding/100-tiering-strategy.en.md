---
title: "Tenant Tiering Strategy"
weight: 100
---


## Tenant Tiering structure


The workshop implements a two-tier SaaS architecture where Basic tier tenants share infrastructure resources (a common S3 bucket with tenant-specific prefixes and a shared DynamoDB table with partition key isolation) and run with minimal compute resources, while Pro tier tenants receive dedicated AWS resources (their own S3 bucket and DynamoDB table), enhanced compute capacity.

Tiering also extends to the **AI model**: the gaming app's AI Game Host calls an Amazon Bedrock model whose identity is set per tier, so the tier a tenant is on decides its compute, its data layout, **and** which AI model powers its Game Host. In this workshop Basic tenants use **Amazon Nova Micro** (fast, low cost) and Pro tenants use **Amazon Nova Lite** (higher quality), as shown below.

![Two-tier SaaS architecture diagram contrasting Basic tier tenants sharing an S3 bucket and DynamoDB table versus Pro tier tenants with dedicated resources](/static/images/200-tenant-blueprints/tenant-tiering-structure.png)

### Tiering the AI Game Host

Tiering is not only about compute and data. The gaming app includes an AI Game Host that generates a natural-language clue after each guess using an Amazon Bedrock model, and the tier decides which model a tenant gets. Basic tenants use Amazon Nova Micro, which is fast and low cost and returns a single plain clue. Pro tenants use Amazon Nova Lite, which produces richer, riddle-style clues. Both tiers reach Bedrock through a cross-Region inference profile, so the same blueprint works in every supported Region. You set the model per tier in the blueprint, so onboarding a Pro tenant provisions a more capable Game Host with no application code change. (The per-tier IAM policy allows either the Nova model or the equivalent Anthropic Claude model, Haiku for Basic, Sonnet for Pro, so you can switch the model family by changing only the tier's model ID.)

### Why tiering the AI agent matters for SaaS

The same container image and the same game logic run in both tiers. Only the model behind the AI Game Host changes. That single configuration lever has outsized business impact:

- **Monetization**: a stronger model (Nova Lite) is a visible, priceable premium feature that differentiates Pro from Basic without a separate codebase or pipeline.
- **Cost-to-serve aligned with revenue**: Nova Lite costs more per token than Nova Micro, so the tenants who pay more also cost more to serve. Bedrock usage is a distinct line item in the Cost and Usage Report, so AI spend is attributable per tenant alongside compute and data, keeping per-tenant unit economics honest.
- **Isolation extends to AI**: each tenant invokes Bedrock with its own per-tenant IAM role and network-policy egress, so one tenant's AI usage, throttling, or cost never affects another's.
- **Capability as configuration**: the differentiator lives in the tenant blueprint (kro `ResourceGraphDefinition`), not the app. Onboarding a Pro tenant provisions the more capable agent automatically from a single `Tenant` commit.
- **AI stays additive, never load-bearing**: if the model is slow or unavailable, the game falls back to plain higher/lower feedback, so a premium AI feature can never take down the core product.

Now that you understand the tiering strategy and how Basic and Pro tiers differ in resource allocation, let's explore how kro implements this tiering through ResourceGraphDefinitions, enabling you to define reusable blueprints that automatically provision the right resources based on a tenant's tier.
