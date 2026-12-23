---
title: "Upstream Github - 2026-12-23"
description: "CNCF upstream activity from github"
pubDate: 2026-12-23
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "needs-sig", "needs-triage", "sig/network", "sig/node", "sig/storage", "kind/flake", "sig/scheduling", "kind/feature", "sig/api-machinery", "sig/instrumentation", "sig/etcd", "pr", "size/L", "release-note-none", "cncf-cla: yes", "needs-ok-to-test", "needs-priority", "release-note", "size/S", "sig/apps", "area/test", "kind/cleanup", "size/M", "kind/api-change", "sig/testing", "area/kubelet", "size/XL", "sig/auth", "do-not-merge/release-note-label-needed", "area/code-generation", "size/XS", "area/apiserver", "area/api-validation", "do-not-merge/work-in-progress", "wg/workload-aware-scheduling", "area/kubectl", "sig/cli", "wg/device-management", "do-not-merge/needs-sig", "sig/docs", "language/en", "website", "do-not-merge/hold", "approved", "area/prow", "sig/k8s-infra", "k8s.io", "kube-state-metrics", "lgtm", "ok-to-test", "area/github-management", "org", "sig/autoscaling", "area/github-membership", "sig/cluster-lifecycle", "area/jobs", "area/config", "test-infra", "area/vertical-pod-autoscaler", "autoscaler", "area/cluster-autoscaler", "containerd", "release"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#145284: Dv termination message policy

(KEP=5073)
commit 1:
* `required` tag for terminationMessagePolicy
* old check is marked covered by tag
* new test for an empty value on all three container kinds
* generated code
commit2:
* enum tag added to the policy in commit 1
* unsupported value check is also covered by tag 
* updated...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145284)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145262: emptydir: apply mode to memory-backed volumes

#### What type of PR is this?

/kind bug
/sig storage

#### What this PR does / why we need it:

`emptyDir.mode` (KEP-5502, `EmptyDirVolumeMode`, beta and on by default in 1.38) is ignored for `medium: Memory`.

`setupDir` chmods the volume directory, and `setupTmpfs` then mounts tmpfs over...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145262)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#62072: kubectl reference: Resource types table still lists PodSecurityPolicy (removed in v1.25)

**This is a Bug Report**

**Problem:**
The "Resource types" table on the kubectl reference page still lists:

| `podsecuritypolicies` | `psp` | policy/v1beta1 | false | PodSecurityPolicy |

PodSecurityPolicy (`policy/v1beta1`) is no longer served as of v1.25, as the
[Deprecated API Migration Guide](...

🔗 [Link](https://github.com/kubernetes/website/issues/62072)

**Metadata:**
- Created: 2026-12-22
- Comments: 1
- State: open

### kubernetes/test-infra#38518: Add experimental kOps Cilium and Calico jobs for NetworkIsolatedPods

Add two experimental kOps periodic jobs (`e2e-kops-aws-sig-network-isolated-cilium` and `e2e-kops-aws-sig-network-isolated-calico`) in `config/jobs/kubernetes/kops/build_jobs.py` and regenerate `kops-periodics-misc2.yaml`.

### Why
KEP-6313 (`NetworkIsolatedPods`, kubernetes/enhancements#6597, kuber...

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38518)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### containerd/containerd: containerd 2.4.4

Welcome to the v2.4.4 release of containerd!

The fourth patch release for containerd 2.4 contains various fixes and updates including security patches.

### Security Updates

* **containerd**
  * [**CVE-2026-53490**](https://github.com/containerd/containerd/security/advisories/GHSA-f8w3-6xjc-xvf6)
  * [**CVE-2026-156993**](https://github.com/containerd/containerd/security/advisories/GHSA-mg9q-2m7w-vv47)
  * [**CVE-2026-156994**](https://github.com/containerd/containerd/security/advisories/GHSA-...

🔗 [Link](https://github.com/containerd/containerd/releases/tag/v2.4.4)

**Metadata:**
- Version: v2.4.4
- Published: 2026-12-22
- Prerelease: No

### containerd/containerd: containerd 2.3.9

Welcome to the v2.3.9 release of containerd!

The ninth patch release for containerd 2.3 contains various fixes and updates including security patches.

### Security Updates

* **containerd**
  * [**CVE-2026-53490**](https://github.com/containerd/containerd/security/advisories/GHSA-f8w3-6xjc-xvf6)
  * [**CVE-2026-156993**](https://github.com/containerd/containerd/security/advisories/GHSA-mg9q-2m7w-vv47)
  * [**CVE-2026-156994**](https://github.com/containerd/containerd/security/advisori...

🔗 [Link](https://github.com/containerd/containerd/releases/tag/v2.3.9)

**Metadata:**
- Version: v2.3.9
- Published: 2026-12-22
- Prerelease: No

### containerd/containerd: containerd 2.0.15

Welcome to the v2.0.15 release of containerd!

The fifteenth patch release for containerd 2.0 contains various fixes and updates including security patches.

### Security Updates

* **containerd**
  * [**CVE-2026-53490**](https://github.com/containerd/containerd/security/advisories/GHSA-f8w3-6xjc-xvf6)
  * [**CVE-2026-156993**](https://github.com/containerd/containerd/security/advisories/GHSA-mg9q-2m7w-vv47)
  * [**CVE-2026-156994**](https://github.com/containerd/containerd/security/adv...

🔗 [Link](https://github.com/containerd/containerd/releases/tag/v2.0.15)

**Metadata:**
- Version: v2.0.15
- Published: 2026-12-22
- Prerelease: No

## Updates

### kubernetes/kubernetes#145288: HPA cannot scale out when all pods are unready: metrics unavailable and cpu-initialization-period (5m) amplifies the deadlock

### What happened?

In a production cluster, a Deployment’s pods all crashed simultaneously under extreme load (CPU saturation → OOM / CrashLoopBackOff). When this happened, **the HPA stopped making any scaling decisions**, even though external traffic continued to rise.

Two conditions combined to ...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145288)

**Metadata:**
- Created: 2026-12-23
- Comments: 2
- State: open

### kubernetes/kubernetes#145285: EndpointSliceMirroring: recycling a slice can drop the wrong pending create, leaving mirrored slices stale

/kind bug
/sig network

### What happened?

For a selector-less Service, an update to its Endpoints that needs new slices for both IPv4 and IPv6
while an old slice is being removed can fail with:

```
failed to create EndpointSlice for Endpoints t-12/example: endpointslices.discovery.k8s.io "example...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145285)

**Metadata:**
- Created: 2026-12-22
- Comments: 1
- State: open

### kubernetes/kubernetes#145283: kubelet abandons a container in Created state after restart, leaking its process and cgroup

### What happened?

If kubelet restarts between CreateContainer and StartContainer, the created container is never adopted and never cleaned up. kubelet starts a replacement and leaves the original in Created state with its runtime init process and conmon alive, holding their cgroups, for the lifeti...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145283)

**Metadata:**
- Created: 2026-12-22
- Comments: 4
- State: open

### kubernetes/kubernetes#145282: SELinux mount option: pod with seLinuxOptions.type but no level cannot write to its own volume

### What happened?

A pod that sets only `seLinuxOptions.type` gets its persistent volume mounted with `context=` at one random category pair, while CRI-O runs the container at a different random pair, so the pod cannot write to its own volume:

```
$ kubectl apply --filename=typeonly.yaml
pod/typeo...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145282)

**Metadata:**
- Created: 2026-12-22
- Comments: 1
- State: open

### kubernetes/kubernetes#145279: [Flaking Test] [sig-node] Containers Lifecycle image update during termination specs fail with pod not found (ci-kubernetes-node-e2e-containerd)

### Which jobs are flaking?

3 builds of 3 periodic jobs from 2026-12-14 to 2026-12-22 ([triage](https://storage.googleapis.com/k8s-triage/index.html#2f0099578c0049a82556)), 3 of 864 runs of those jobs since 2026-12-08:

- [2135194971437797376](https://prow.k8s.io/view/gs/kubernetes-ci-logs/logs/ci-...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145279)

**Metadata:**
- Created: 2026-12-22
- Comments: 2
- State: open

### kubernetes/kubernetes#145275: EndpointSlice controller retains stale named port mappings after dynamic container removal

### What happened?

When a container exposing a named port is removed from a running Pod via the pods/dynamic subresource, the EndpointSlice controller can retain the stale port mapping if the Pod remains Ready.

As a result, Service traffic continues to be forwarded to a port that is no longer list...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145275)

**Metadata:**
- Created: 2026-12-22
- Comments: 3
- State: open

### kubernetes/kubernetes#145273: Make scheduler aware of node sysctl allowlists to avoid kubelet rejections

### What would you like to be added?

Make kube-scheduler aware of the sysctls each node allows, so that pods requesting sysctls are only placed on nodes whose kubelet will admit them.

Concretely:

1. Kubelet reports its effective sysctl allowlist (the kernel-dependent safe sysctls plus `allowedUns...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145273)

**Metadata:**
- Created: 2026-12-22
- Comments: 1
- State: open

### kubernetes/kubernetes#145271: `apiserver_resource_size_estimate_bytes` for events keeps a stale explicit timestamp, and Prometheus fails the whole apiserver scrape

### What happened?

Kubernetes v1.38 exposes `apiserver_resource_objects` and `apiserver_resource_size_estimate_bytes` with explicit sample timestamps (#142007).

For a resource that has no watch cache, the size-estimate sample stops updating when the resource has one or more objects. By default, th...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145271)

**Metadata:**
- Created: 2026-12-22
- Comments: 2
- State: open

### kubernetes/kubernetes#145269: client-go/tools/cache: MutationCache.ByIndex returns non-matching mutated objects and stale mutations when indexed fields change

### What happened?

In `staging/src/k8s.io/client-go/tools/cache/mutation_cache.go`, `mutationCache.ByIndex` (lines 203–264) has two correctness bugs when a cached mutation has a different indexed value than the backing `Indexer`:

1. **Mutated objects are returned even when they no longer match `in...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145269)

**Metadata:**
- Created: 2026-12-22
- Comments: 2
- State: open

### kubernetes/kubernetes#145287: scheduler: return an error from RunScorePlugins on a canceled context

Return an error status from `RunScorePlugins` and `NormalizeScores` when the context is canceled instead of returning `Success` with unset node names or unweighted scores.

Follow-up to #144856.
/kind bug
/release-note-none


🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145287)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145286: Fix EndpointSliceMirroring slice recycling removing the wrong pending create

#### What type of PR is this?

/kind bug
/sig network

#### What this PR does / why we need it:

recycleSlices removes the recycled slice from toCreate by Name. Pending creates use generateName, so
all their names are empty and the first one is removed, possibly of another address type. Compare the
...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145286)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145281: Add sysctl-aware scheduling via node sysctl allowlists

## Summary

Relates to #145273.

Kubelet now reports its effective sysctl allowlist in `Node.Status.SysctlAllowlist`, and a new `NodeSysctls` scheduler filter keeps pods that request sysctls off nodes that would reject them. Pods stay `Pending` with a clear `FailedScheduling` event instead of being ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145281)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145280: test/e2e/node: allow an unset start time for a force-killed container

#### What type of PR is this?

/kind bug
/kind flake
/sig node

#### What this PR does / why we need it:

With #113883, deleting a Pod can cancel in-flight CRI calls, and the kubelet treats a CRI start time of zero as unset. If deletion interrupts startup after the container has been created, the ru...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145280)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145278: Fix stale named ports in EndpointSlices after dynamic container removal

#### What type of PR is this?

/kind bug
/sig network
/sig node

#### What this PR does / why we need it

Removing a container via `pods/dynamic` can leave stale named port mappings in EndpointSlices and Endpoints when the Pod remains Ready.

This PR detects changes to named container ports and trig...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145278)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145277: Fix stale apiserver_resource_size_estimate_bytes for resources without a size estimator

#### What type of PR is this?

/kind bug
/sig api-machinery
/sig instrumentation

#### What this PR does / why we need it:

For a resource whose storage has no size estimator, which is the case for events because they have no watch cache, apiserver_resource_size_estimate_bytes keeps the value and th...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145277)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145274: api: migrate PodSpec.ServiceAccountName to declarative validation

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145274)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145272: Align Job and CronJob parent-compositepodgroup validation and controller

#### What type of PR is this?
/kind bug
/kind cleanup

#### What this PR does / why we need it:
Follow-up to #145058.

This PR aligns Job and CronJob handling of the `scheduling.k8s.io/parent-compositepodgroup` annotation with Deployment and ReplicaSet:
- Reject `spec.scheduling` together with `sche...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145272)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#145270: api: migrate PodSpec.RuntimeClassName to declarative validation

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it

Adds alpha declarative validation for `PodSpec.RuntimeClassName` in 1.39 using `+k8s:optional` and `+k8s:format=k8s-long-name`. The existing handwritten DNS subdomain check remains in place and marks its errors as...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145270)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145268: kubectl: reject replace --force with --subresource

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

`kubectl replace --force --subresource=status` deletes the whole object and recreates it from the file, with a new UID. The spec in the file is applied and the status in it is lost, which is the opposite of ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145268)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145264: Migrate PodStatus.ObservedGeneration minimum to declarative validation

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Migrates the non-negative check for `PodStatus.ObservedGeneration` from handwritten
validation to declarative validation, as part of the Pod types migration.

- Adds `+k8s:alpha(since: "1.38")=+k8s:optional` and
...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145264)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145263: api: migrate PodSpec.ReadinessGates to declarative validation

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Migrates the validation of `PodReadinessGate.conditionType` to declarative validation tags at alpha:
`+k8s:required` and `+k8s:format=k8s-label-key`. `PodSpec.ReadinessGates` gets `+k8s:optional`.

The format rul...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145263)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145261: podcertificate: shut down the queue when Run returns early

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

IssuingManager.Run shut down its projection queue only after the context ended, so it did not shut it down when it returned because the caches did not sync. The queue has a goroutine that ends only when the queue...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145261)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145260: replicaset: pass the sync context to the status update

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

updateReplicaSetStatus called the API with context.TODO(), so the Get and the UpdateStatus of a sync did not stop when the context of the sync was canceled.
The daemonset and deployment controllers already pass t...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145260)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145258: kubectl: reject --raw with --dry-run in create, replace and delete

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

`kubectl create`, `replace` and `delete` ignore `--dry-run` when `--raw` is set, so the request is sent for real. `kubectl delete --raw <url> --dry-run=server` deletes the object and exits 0. This returns an...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145258)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145256: vacprotection: handle tombstones in PVC and PV delete handlers

#### What type of PR is this?

/kind bug
/sig storage

#### What this PR does / why we need it:

When the informer misses a delete event and only notices it on relist, the delete handler receives a `cache.DeletedFinalStateUnknown` instead of the object. `pvcDeleted` and `pvDeleted` in the VAC protec...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145256)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145255: dra: add CDI device IDs to device metadata

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it:

The device metadata file that DRA mounts into a pod lists the driver, pool and name of each device. It doesn't list the CDI device IDs the driver returned for that device.

Some workloads need those IDs. ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145255)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145254: Add API convention and verifier for selector nil/empty semantics

#### What type of PR is this?

/kind documentation\
/kind cleanup

#### What this PR does / why we need it:

This adds the API convention and the API linter requested in\
[kubernetes/kubernetes#25836](https://github.com/kubernetes/kubernetes/issues/25836), plus a machine-readable audit of every sele...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145254)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/k8s.io#10364: harden oauth2/argocd configuration

/hold



🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10364)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kube-state-metrics#3276: Rename kube_serviceaccount_deleted to kube_serviceaccount_deletion_timestamp

**What would you like to be added:**

A `kube_serviceaccount_deletion_timestamp` metric that replaces `kube_serviceaccount_deleted`.

**Why is this needed:**

`kube_serviceaccount_deleted` exposes the Unix deletion timestamp of a ServiceAccount. Every other resource with this metric calls it `kube_<...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/issues/3276)

**Metadata:**
- Created: 2026-12-22
- Comments: 1
- State: open

### kubernetes/kube-state-metrics#3272: Attach the SBOM to the container image

**What would you like to be added:**

An SBOM attached to `registry.k8s.io/kube-state-metrics/kube-state-metrics` in the registry. `sbom.yaml` already generates one with `bom` and uploads it to the GitHub release, but v2.20.0 has nothing attached to the image itself.

**Why is this needed:**

My dep...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/issues/3272)

**Metadata:**
- Created: 2026-12-22
- Comments: 1
- State: open

### kubernetes/kube-state-metrics#3275: feat: add Lease creation, Namespace deletion and PDB generation metrics

**What this PR does / why we need it:**

Adds three experimental metrics that fill gaps in otherwise common object metadata:

* `kube_namespace_deletion_timestamp`: `kube_namespace_status_phase` shows that a namespace is terminating, but not for how long. This makes it possible to alert on stuck nam...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/pull/3275)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kube-state-metrics#3274: feat: add missing labels and annotations metrics, apply the allowlist to kube_volumeattachment_labels

**What this PR does / why we need it:**

*Fix:* `kube_volumeattachment_labels` exposed every label of a VolumeAttachment and ignored `--metric-labels-allowlist`. Its documentation says the flag controls it, and the other labels metrics already work that way. This PR applies the allowlist, so the met...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/pull/3274)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kube-state-metrics#3273: fix: respect the StatefulSet start ordinal in autosharding

**What this PR does / why we need it:**

Autosharding used the Pod's ordinal directly as its shard index. When the StatefulSet sets `spec.ordinals.start`, Pods are numbered from that value, but shards are numbered from zero.

With `start: 1` and 2 replicas, the Pods took shards 1 and 2 of 2. No Pod ...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/pull/3273)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/org#6938: Add RyanRosario to kubernetes, kubernetes-sigs

Adds `RyanRosario` to the `kubernetes` and `kubernetes-sigs` GitHub organizations per approved membership request (both sponsors approved on the issue).

Fixes #6932


🔗 [Link](https://github.com/kubernetes/org/pull/6938)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/org#6937: Update karpenter team membership to match current OWNERS_ALIASES

The `karpenter-admins`, `karpenter-maintainers`, and `karpenter-reviewers` teams have drifted from the approver lists in [kubernetes-sigs/karpenter `OWNERS_ALIASES`](https://github.com/kubernetes-sigs/karpenter/blob/main/OWNERS_ALIASES). None of the current Karpenter maintainers are in `karpenter-ad...

🔗 [Link](https://github.com/kubernetes/org/pull/6937)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38517: kueue: remove the kueue-priority-booster presubmits on main

Remove `pull-kueue-priority-booster-{test-unit,test-integration}-main`. The kueue-priority-booster moved to kubernetes-sigs/kueue-addons (kubernetes-sigs/kueue-addons#20), and kubernetes-sigs/kueue#21546 removes it and its Make targets from kueue main. These jobs would fail on every kueue PR after t...

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38517)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10939: VPA recommender loses a finished pod's memory peak if it restarts before the pod is deleted

**Which component are you using?**:

/area vertical-pod-autoscaler

**What version of the component are you using?**:

Component version: recommender built from master ([e4a5f370b](https://github.com/kubernetes/autoscaler/commit/e4a5f370bde24b0e1c54289bc50ff017fb7fdb39)). Same result with #10213 on ...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10939)

**Metadata:**
- Created: 2026-12-22
- Comments: 2
- State: open

### kubernetes/autoscaler#10938: [Azure] Clarify plans for enabling dynamic SKU discovery by default on self-hosted clusters

/area cluster-autoscaler

**Which component are you using?**

Cluster Autoscaler v1.37.0, Azure cloud provider, self-hosted
Kubernetes cluster using Azure VMSS.

**Describe the problem**

There appears to be a discrepancy between the intended behavior,
documentation and implementation of dynamic Azu...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10938)

**Metadata:**
- Created: 2026-12-22
- Comments: 1
- State: open


---

*This content was automatically collected on 2026-12-23 04:45:31*
