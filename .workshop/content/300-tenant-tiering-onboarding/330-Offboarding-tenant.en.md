---
title: "Offboarding tenants"
weight: 330
---

### Deleting a Tenant

Offboarding is just as simple as removing the tenant definition from the git repository. This example offboards the basic tenant `tenant-003`:

<!-- prettier-ignore-start -->
:::code{language=bash showLineNumbers=false showCopyAction=true}
cd ~/environment/saas-workloads

git rm tenants/tenant-basic-03.yaml
git commit -m "chore: offboard tenants"
git push origin main
:::
<!-- prettier-ignore-end -->

Trigger the Argo CD sync now to remove all tenant resources from the data plane. This deletes the following resources for the offboarded tenant:
- Namespace, Deployment, Pods, Service, Ingress (and the ALB)
- HPA (Pro tier only)
- S3 Bucket and DynamoDB Table (Pro tier only)

::alert[ACK cannot delete an S3 bucket that still contains objects. If you are offboarding a Pro tenant whose players uploaded avatars, empty its bucket first, which is why the :link[Cleanup]{href="/1000-cleanup"} module starts by emptying buckets.]{type="warning"}

The deletion takes 1-2 minutes to complete:

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl config use-context control-plane

kubectl patch applications.argoproj.io saas-data-plane-tenants -n argocd --type merge \
  -p '{"metadata":{"annotations":{"argocd.argoproj.io/refresh":"hard"}}}' 2>/dev/null || true
kubectl wait applications.argoproj.io saas-data-plane-tenants -n argocd \
  --for=jsonpath='{.status.health.status}'=Healthy \
  --timeout=120s
:::

Verify the tenant has been removed from the data plane:

:::code{language=bash showLineNumbers=true showCopyAction=true}
kubectl config use-context data-plane

until ! kubectl get tenant tenant-003 -n tenants &>/dev/null; do sleep 5; done
kubectl get tenant -n tenants
:::

Sample output, `tenant-003` is gone:

:::code{showCopyAction=false showLineNumbers=false language=bash}
NAME         STATE    READY   AGE
tenant-001   ACTIVE   True    10m
tenant-002   ACTIVE   True    10m
tenant-004   ACTIVE   True    5m
:::

:::alert{type="warning" header="Data Loss"}
Deleting a pro tenant deletes all its resources from the data plane, including the S3 bucket and Dynamodb table for pro tier tenants. Make sure to backup any important data first!

Deleting a basic tenant requires a separate workflow to delete the tenant's data from the shared pool of resources.
:::

## Summary

Congratulations! You've learned how to onboard tenants using GitOps. Here's what you accomplished:

**What You Did**:
- ✅ Onboarded a Basic tier tenant with a simple Git commit
- ✅ Onboarded a Pro tier tenant with higher resource allocations
- ✅ Verified all resources were created automatically
- ✅ Tested your tenants and confirmed they're accessible
- ✅ Learned how to offboard tenants

**Key Concepts**:
- **GitOps**: Git is the single source of truth. Commit to deploy, delete to remove.
- **Argo CD**: Watches Git and automatically syncs changes to Kubernetes
- **kro**: Creates Kubernetes resources respecting dependency order, using RGD (Resource Graph Definition) as the packaging strategy.
- **Tenant Tiers**: Different service levels with different resource allocations

**The Power of This Approach**:
- **Simple**: Onboard tenants with a single file commit
- **Automated**: No manual kubectl commands or scripts
- **Auditable**: Every change is tracked in Git
- **Scalable**: Same process works for 10 or 10,000 tenants

**Next Steps**:
- Explore the [Tenant Isolation](/400-tenant-isolation/) section to learn about security
- Learn about [Tenant Cost Allocation](/500-tenant-cost-allocation/) for billing
- Check out the [Cleanup](/1000-cleanup/) section when you're done
