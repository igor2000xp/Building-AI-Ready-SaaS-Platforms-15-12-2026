---
title: "Runtime Guardrails: PSA, Quotas, and Limits"
weight: 500
---

Network policies and IAM roles protect tenants from each other. But what protects the cluster from a tenant's own workload? A misconfigured or malicious pod could request host-level privileges, or a runaway process could consume all CPU on a shared node. The platform addresses this with Pod Security Standards (PSA) and Kubernetes resource controls.

## Inspect the PSA labels

::alert[Make sure your `kubectl` context is set to the data plane cluster before running any commands in this module.]{type="warning"}

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl config use-context data-plane
:::
<!-- prettier-ignore-end -->

Pod Security Admission (PSA) is a built-in Kubernetes admission controller that enforces Pod Security Standards (PSS) at the namespace level, no extra tooling required. It operates in three independent modes simultaneously:

| Mode | What it does |
|---|---|
| `enforce` | **Rejects** pods that violate the policy at admission time |
| `warn` | Allows the pod but emits a **warning** in the API response |
| `audit` | Allows the pod but writes a **violation to the audit log** |

Each mode is set to one of the security levels defined by the PSS: `privileged` (no restrictions), `baseline` (blocks the most dangerous configs), or `restricted` (fully hardened). The platform sets `enforce=baseline` to block dangerous pods outright, while `warn=restricted` and `audit=restricted` give you visibility into workloads that aren't yet fully hardened without breaking them.

Every tenant namespace was created with these labels by the `tenant-main` ResourceGraphDefinition, specifically the `tenantNamespace` resource node. Here's the relevant snippet from `saas-platform-configs/resourceGraphs/tenant-main.yaml`:

:::code{language=yaml showLineNumbers=false showCopyAction=false}
- id: tenantNamespace
  template:
    apiVersion: v1
    kind: Namespace
    metadata:
      name: ${schema.spec.tenantId}
      labels:
        saas-platform/tenant-namespace: "true"
        # Pod Security Standards - enforce baseline, warn on restricted
        pod-security.kubernetes.io/enforce: baseline
        pod-security.kubernetes.io/enforce-version: latest
        pod-security.kubernetes.io/warn: restricted
        pod-security.kubernetes.io/warn-version: latest
        pod-security.kubernetes.io/audit: restricted
        pod-security.kubernetes.io/audit-version: latest
:::

Because this is declared in the RGD, every tenant, regardless of tier, gets the same PSA configuration automatically at onboarding time. Let's verify it's in place:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl get namespace tenant-001 -o jsonpath='{.metadata.labels}' | jq .
:::
<!-- prettier-ignore-end -->

The output includes bookkeeping labels added by kro. The ones that matter here are:

<!-- prettier-ignore-start -->
:::code{language=json showLineNumbers=false showCopyAction=false}
{
  "pod-security.kubernetes.io/audit": "restricted",
  "pod-security.kubernetes.io/enforce": "baseline",
  "pod-security.kubernetes.io/warn": "restricted",
  "saas-platform/tenant-namespace": "true",
  "tenant-id": "tenant-001",
  "tenant-tier": "basic"
}
:::
<!-- prettier-ignore-end -->

`enforce: baseline` rejects pods that violate the baseline profile. `warn` and `audit` are set to `restricted`, so workloads that fall short of the stricter profile are reported without being blocked. The `saas-platform/tenant-namespace` label is what the ClusterNetworkPolicy from the previous page selects on.

The `baseline` profile specifically blocks:
- **Privileged containers** (`securityContext.privileged: true`): gives a container root-equivalent access to the host kernel
- **Host namespace sharing** (`hostPID`, `hostIPC`, `hostNetwork`): lets a container see all processes or network traffic on the node
- **Dangerous capabilities** (`CAP_SYS_ADMIN`, `CAP_NET_ADMIN`, etc.): grants kernel-level privileges

You can also check what the `baseline` and `restricted` profiles cover in the [Kubernetes documentation](https://kubernetes.io/docs/concepts/security/pod-security-standards/).

Now let's prove the enforcement works.

## Attempt to deploy a privileged pod

The helper YAML at `~/environment/saas-workloads/examples/security/privileged-pod.yaml` defines a pod with `securityContext.privileged: true`. Apply it to `tenant-001`'s namespace:

::::expand{header="Click to expand: privileged-pod.yaml" defaultExpanded=false}

:::code{language=yaml showLineNumbers=true showCopyAction=false}
apiVersion: v1
kind: Pod
metadata:
  name: privileged-demo
spec:
  containers:
    - name: privileged-demo
      image: public.ecr.aws/docker/library/busybox:1.36
      command: ["sleep", "3600"]
      securityContext:
        privileged: true
:::

::::

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl apply -f ~/environment/saas-workloads/examples/security/privileged-pod.yaml \
  -n tenant-001
:::
<!-- prettier-ignore-end -->

You should see PSA reject the pod immediately:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
Error from server (Forbidden): error when creating "privileged-pod.yaml":
pods "privileged-demo" is forbidden: violates PodSecurity "baseline:latest":
privileged (container "privileged-demo" must not set securityContext.privileged=true)
:::
<!-- prettier-ignore-end -->

The pod was never created. The API server rejected it at admission. There is nothing to clean up.

::alert[PSA is built into the Kubernetes API server, so it requires no additional admission controller installation. The `baseline` profile is the right default for multi-tenant SaaS: it blocks the most exploitable configurations while remaining compatible with most legitimate workloads.]{type="info"}

::alert[Graduating from `baseline` to `restricted` PSA enforcement is the recommended next step for production workloads. The `restricted` profile additionally requires non-root users, read-only root filesystems, and dropped capabilities. The `warn` and `audit` modes already active on these namespaces will surface any violations before you flip `enforce` to `restricted`.]{type="info"}

## Inspect the ResourceQuota

Each tenant namespace has a `ResourceQuota` that caps total resource consumption. Let's look at `tenant-001`'s:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl describe resourcequota tenant-quota -n tenant-001
:::
<!-- prettier-ignore-end -->

You should see:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
Name:                   tenant-quota
Namespace:              tenant-001
Resource                Used    Hard
--------                ----    ----
configmaps              1       10
limits.cpu              200m    1
limits.memory           256Mi   1Gi
persistentvolumeclaims  0       2
pods                    1       5
requests.cpu            100m    500m
requests.memory         128Mi   512Mi
secrets                 1       10
services                1       3
:::
<!-- prettier-ignore-end -->

The quota enforces both `requests` (what Kubernetes uses for scheduling) and `limits` (the maximum a container can consume). A tenant cannot schedule more than 5 pods or consume more than 500m CPU in requests.

::alert[The `Used` column reflects whatever the tenant is running at the time, so your numbers will differ. The `Hard` column is the tier's ceiling and is what this page is about.]{type="info"}

## Attempt to exceed the quota

The helper YAML at `~/environment/saas-workloads/examples/security/oversized-deployment.yaml` defines a Deployment that requests more CPU than the Basic tier `LimitRange` and `ResourceQuota` allow. Apply it:

::::expand{header="Click to expand: oversized-deployment.yaml" defaultExpanded=false}

:::code{language=yaml showLineNumbers=true showCopyAction=false}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: oversized-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: oversized-demo
  template:
    metadata:
      labels:
        app: oversized-demo
    spec:
      containers:
        - name: oversized-demo
          image: public.ecr.aws/docker/library/busybox:1.36
          command: ["sleep", "3600"]
          resources:
            requests:
              cpu: "2"
              memory: "256Mi"
            limits:
              cpu: "2"
              memory: "256Mi"
:::

::::

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl apply -f ~/environment/saas-workloads/examples/security/oversized-deployment.yaml \
  -n tenant-001
:::
<!-- prettier-ignore-end -->

The apply succeeds, but two things happen worth reading carefully:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false
(container "oversized-demo" must set securityContext.allowPrivilegeEscalation=false),
unrestricted capabilities (container "oversized-demo" must set
securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container
"oversized-demo" must set securityContext.runAsNonRoot=true), seccompProfile (pod or
container "oversized-demo" must set securityContext.seccompProfile.type to
"RuntimeDefault" or "Localhost")
deployment.apps/oversized-demo created
:::
<!-- prettier-ignore-end -->

That warning is the `warn=restricted` label doing its job: this pod does not meet the stricter `restricted` profile, so PSA warns. It does not meet the `baseline` profile's bar for rejection either, so `enforce=baseline` let it through and the Deployment was created. This is the difference between the three PSA modes in practice.

The Deployment object exists, but the ReplicaSet controller cannot create its pods. Check the events:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
OVERSIZED_RS=$(kubectl get rs -n tenant-001 -l app=oversized-demo -o jsonpath='{.items[0].metadata.name}')

kubectl get events -n tenant-001 \
  --field-selector reason=FailedCreate,involvedObject.name=${OVERSIZED_RS}
:::
<!-- prettier-ignore-end -->

Scoping to the ReplicaSet keeps unrelated events out of the way. The ReplicaSet retries with backoff, so you can expect the same failure listed more than once:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
LAST SEEN   TYPE      REASON         OBJECT                                 MESSAGE
75s         Warning   FailedCreate   replicaset/oversized-demo-54748b964b   Error creating: pods "oversized-demo-54748b964b-ndwhv" is forbidden: [maximum cpu usage per Container is 500m, but limit is 2, maximum cpu usage per Pod is 500m, but limit is 2]
:::
<!-- prettier-ignore-end -->

::alert[The `LimitRange` enforces a maximum of 500m CPU per container. Since the oversized deployment requests 2 CPU, which exceeds both the LimitRange max and the ResourceQuota, the LimitRange is evaluated first and blocks the pod. LimitRange and ResourceQuota work together as complementary controls.]{type="info"}

Clean up the failed deployment:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl delete -f ~/environment/saas-workloads/examples/security/oversized-deployment.yaml \
  -n tenant-001
:::
<!-- prettier-ignore-end -->

## Inspect the LimitRange

The `LimitRange` complements the `ResourceQuota` by setting defaults for containers that don't specify resource requests or limits, and by capping per-container maximums:

<!-- prettier-ignore-start -->
:::code{showCopyAction=true showLineNumbers=false language=bash}
kubectl describe limitrange tenant-limits -n tenant-001
:::
<!-- prettier-ignore-end -->

You should see:

<!-- prettier-ignore-start -->
:::code{showCopyAction=false showLineNumbers=false language=bash}
Type        Resource  Min   Max    Default Request  Default Limit  Max Limit/Request Ratio
----        --------  ---   ---    ---------------  -------------  -----------------------
Container   cpu       10m   500m   100m             200m           -
Container   memory    12Mi  512Mi  128Mi            256Mi          -
Pod         cpu       -     500m   -                -              -
Pod         memory    -     512Mi  -                -              -
:::
<!-- prettier-ignore-end -->

Without a `LimitRange`, a container with no resource spec would have no limits and could consume unbounded node resources. The `LimitRange` ensures every container gets sensible defaults automatically.

::alert[The two `Pod` rows can appear in either order depending on how the object is stored, so do not worry if yours are swapped. The values are what matter.]{type="info"}

## Basic vs. Pro tier quota comparison

| Resource | Basic tier | Pro tier |
|---|---|---|
| `requests.cpu` | 500m | 4 |
| `requests.memory` | 512Mi | 8Gi |
| `pods` | 5 | 20 |
| `limits.cpu` | 1 | 8 |
| `limits.memory` | 1Gi | 16Gi |

You've now verified all four isolation planes. The final page summarizes the full isolation scorecard and points to follow-up resources.
