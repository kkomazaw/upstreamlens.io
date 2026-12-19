---
title: "Upstream Github - 2026-12-19"
description: "CNCF upstream activity from github"
pubDate: 2026-12-19
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "area/kubectl", "sig/cli", "needs-triage", "sig/scheduling", "sig/node", "wg/device-management", "sig/apps", "triage/accepted", "pr", "release-note", "size/L", "cncf-cla: yes", "needs-ok-to-test", "needs-priority", "size/M", "area/test", "area/kubelet", "sig/windows", "sig/testing", "size/XS", "release-note-none", "ok-to-test", "sig/storage", "size/XL", "do-not-merge/cherry-pick-not-approved", "size/S", "kind/flake", "kind/cleanup", "size/XXL", "kind/failing-test", "sig/auth", "area/build-release", "co/kic-base", "minikube", "do-not-merge/work-in-progress", "approved", "website", "area/cluster-autoscaler", "area/provider/aws", "autoscaler", "area/vertical-pod-autoscaler", "kind/documentation", "lgtm", "do-not-merge/hold", "area/dependency", "cloud-provider-aws", "sig/contributor-experience", "area/label_sync", "test-infra", "area/jobs", "area/config", "release", "cloud-provider-vsphere", "containerd", "rust-extensions", "accelerated-container-image", "cncf", "review/governance", "needs-group", "kind/review", "toc"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#145121: KEP-5040: Remove gitRepo volume driver and GitRepoVolumeDriver feature gate

KEP-5040:
The gitRepo field and GitRepoVolumeSource type stay in the API. Pods that still set gitRepo get a warning that it is deprecated since v1.11 and non-functional in v1.39+.

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145121)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/cloud-provider-vsphere: v1.38.0

## What's Changed
* fix release-helm-chart action by @zhanggbj in https://github.com/kubernetes/cloud-provider-vsphere/pull/1863
* Enable security scan for release-1.37 by @chenlin07 in https://github.com/kubernetes/cloud-provider-vsphere/pull/1864
* Update Dependabot config to track release-1.37 to release-1.34  by @chenlin07 in https://github.com/kubernetes/cloud-provider-vsphere/pull/1865
* :seedling: (chore): Bump github.com/onsi/gomega from 1.42.1 to 1.43.0 in /test/e2e in the onsi group by...

🔗 [Link](https://github.com/kubernetes/cloud-provider-vsphere/releases/tag/v1.38.0)

**Metadata:**
- Version: v1.38.0
- Published: 2026-12-18
- Prerelease: No

### cncf/toc#2418: [Gov. Review]: OVN-Kubernetes

### Project name

OVN-Kubernetes

### Project link

https://github.com/ovn-kubernetes/ovn-kubernetes

### Due diligence link

N/A - opening before we submit our application for project incubation

### Project contact information

@tssurya (suryaseetharaman.9@gmail.com)
@npinaeva (n.m.pinaeva@gmail.c...

🔗 [Link](https://github.com/cncf/toc/issues/2418)

**Metadata:**
- Created: 2026-12-18
- Comments: 1
- State: open

## Updates

### kubernetes/kubernetes#145142: kubectl set subject --serviceaccount=:NAME uses the current namespace instead of the RoleBinding's namespace

### What happened?

`kubectl set subject` accepts `--serviceaccount=:NAME` (empty namespace) for RoleBindings. kubectl then fills in the current namespace from the kubeconfig or `-n`, not the namespace of the RoleBinding being edited.

When the RoleBinding comes from `-f`, its manifest sets a differ...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145142)

**Metadata:**
- Created: 2026-12-19
- Comments: 1
- State: open

### kubernetes/kubernetes#145131: DRA scheduler: with DRAConsumableCapacity disabled, deleting one of two claims that share a device makes the device look free

/kind bug
/sig scheduling
/sig node
/wg device-management

### What happened?

The DRA scheduler plugin keeps the IDs of allocated devices in a set ([`allocateddevices.go` L92](https://github.com/kubernetes/kubernetes/blob/678b75cf6fab3733cd8268f76ae301302e74a1ba/pkg/scheduler/framework/plugins/dyna...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145131)

**Metadata:**
- Created: 2026-12-18
- Comments: 1
- State: open

### kubernetes/kubernetes#145127: Job controller: suspended Job gets stuck at FailureTarget/SuccessCriteriaMet ("startTime is required for finished job")

### What happened?

This is the separate issue discussed in https://github.com/kubernetes/kubernetes/issues/144544#issuecomment-7442367069, which I also mentioned in #144696.

When a Job is suspended, the Job controller clears `status.startTime` (`MutableSchedulingDirectivesForSuspendedJobs`, enable...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145127)

**Metadata:**
- Created: 2026-12-18
- Comments: 3
- State: open

### kubernetes/kubernetes#145143: kubectl set subject: use the binding's namespace for :NAME

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

`kubectl set subject --serviceaccount=:NAME` filled the empty namespace with the current namespace from the kubeconfig or `-n`, not with the namespace of the RoleBinding being edited. When the RoleBinding ca...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145143)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145141: ReplicaSet: make the scale-down pod ranking transitive

#### What type of PR is this?

/kind bug
/sig apps

#### What this PR does / why we need it:

`ActivePodsWithRanks.Less` is not transitive when `Now` is set, and the ReplicaSet controller always sets it.

Rules 6 (ready time) and 8 (creation time) treat two kinds of ties differently:

- Different ti...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145141)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145140: kubelet: use committed memory for Windows eviction ranking and reporting

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145140)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145139: e2e_node: restore uncore metrics coverage for requests larger than one cache group

#### What type of PR is this?

/kind bug
/sig node

#### What this PR does / why we need it:

The CPU Manager metrics spec for a request larger than one uncore cache group skips even when the node has enough CPUs. Both images in [this N2 run](https://prow.k8s.io/view/gs/kubernetes-ci-logs/pr-logs/pu...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145139)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145138: DRA scheduler: report binding failures while another device is pending

#### What type of PR is this?

/kind bug
/sig scheduling
/wg device-management

#### What this PR does / why we need it:

`isClaimReadyForBinding` returns as soon as one device of the claim has no status entry or a binding condition that is not true yet. A binding failure condition on a later device...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145138)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145133: kubelet: reset container memory.high to max when request equals limit



<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145133)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145132: DRA scheduler: keep shared device allocated until the last claim releases it

#### What type of PR is this?

/kind bug
/sig scheduling
/wg device-management

#### What this PR does / why we need it:

When multiple `ResourceClaim`s hold shares of the same device and `DRAConsumableCapacity` is disabled, `allocatedDevices` treats each share as a dedicated allocation of that devi...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145132)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145130: Requeue Pods with PVCs when their CSI driver disables capacity tracking

#### What type of PR is this?

/kind bug
/sig scheduling
/sig storage

#### What this PR does / why we need it:

For dynamic provisioning, VolumeBinding checks capacity using the provisioner named in the claim's StorageClass. The CSIDriver update hint only looked at inline CSI volumes. A Pod with ju...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145130)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145129: Requeue Pods when a node label change affects topology spread

#### What type of PR is this?

/kind bug
/sig scheduling

#### What this PR does / why we need it:

A node can leave a Pod's selected pool without changing its zone label. If it was the only node in an empty zone, that zone can drop out of the skew calculation and the Pod can fit elsewhere.

The nod...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145129)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145128: Requeue Pods when an anti-affinity match is lost for one topology key

#### What type of PR is this?

/kind bug
/sig scheduling

#### What this PR does / why we need it:

Two nodes share a zone. An assigned Pod on node 1 matches both the zone and hostname anti-affinity terms of a pending Pod. When it loses the label for the zone term, node 2 becomes usable. The hint st...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145128)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145126: Automated cherry pick of #144696: Job: don't apply FailJob rules to Pods deleted by the Job controller

Cherry pick of #144696 on release-1.38.

#144696: Job: don't apply FailJob rules to Pods deleted by the Job controller

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

Without this fix, suspend...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145126)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145125: Automated cherry pick of #144696: Job: don't apply FailJob rules to Pods deleted by the Job controller

Cherry pick of #144696 on release-1.37.

#144696: Job: don't apply FailJob rules to Pods deleted by the Job controller

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

Without this fix, suspend...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145125)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145124: Automated cherry pick of #144696: Job: don't apply FailJob rules to Pods deleted by the Job controller

Cherry pick of #144696 on release-1.36.

#144696: Job: don't apply FailJob rules to Pods deleted by the Job controller

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

Without this fix, suspend...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145124)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145123: kubelet/dra: return early in UnprepareResources when no claims are cached

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Remove the dead fallback in kubelet's DRA `unprepareResourcesForPod` that derived claim names from `pod.Spec.ResourceClaims` and `pod.Status` when the claim info cache had no entries for the pod. Because `unprepareRe...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145123)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145122: test/integration/dra: pass initial taints to createNode

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145122)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145120: scheduler: return the popped pod object for a nominated pod group member

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

With `DRAPreemption` enabled, `nominatedPodToInfo` returns an in-flight nominated pod with the object it was popped with. It skipped members of a popped pod group, because their nomination is not tracked in memory, s...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145120)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145119: Pair Workload PodGroupTemplates by name when dropping disabled fields

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`dropDisabledPodGroupTemplatesFields` took the old template by index. `podGroupTemplates` is a map keyed by name, so with `TopologyAwareWorkloadScheduling` or `DRAWorkloadResourceClaims` disabled, an update that only...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145119)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145116: Fix the Memory Manager pod-level resources e2e test on multi-NUMA nodes

#### What type of PR is this?

/kind failing-test
/sig node
/area test

#### What this PR does / why we need it:

The node e2e test "should admit multiple pods with pod-level resources and many non-guaranteed containers" of the Memory Manager fails on a node with 2 NUMA nodes. The full analysis is i...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145116)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145114: feat: pass context to token manager - part2

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

This PR is the second part of the second round of replacing the appropriate context with `context.TODO()` or `context.Background()` or `klog.TODO()` in `./pkg/kubelet/`. 
I break it down into multiple part...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145114)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24301: Support partial re-runs in kicbase workflow

## Status: based on code inspection, not yet reproduced

**Verified by code inspection:** The current attempt’s URL cannot match a status URL written by `start` in a different attempt. For example, if `start` runs in attempt 1, it writes `/actions/runs/123/attempts/1`. A job in attempt 2 would get `...

🔗 [Link](https://github.com/kubernetes/minikube/issues/24301)

**Metadata:**
- Created: 2026-12-18
- Comments: 0
- State: open

### kubernetes/minikube#24300: kicbase: Push to quay.io/minikube/build/kicbase

Work in progress, switching kicbase repository and secrets to quay.io.

Tested in https://github.com/nirs/minikube/pull/26
Based on #24297 for testing.

🔗 [Link](https://github.com/kubernetes/minikube/pull/24300)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/website#61487: RBAC docs do not say kubectl exec over WebSocket is authorized as get on pods/exec

**This is a Bug Report**

**Problem:**

Since kubectl opens exec over WebSocket first (default since 1.30), the API server authorizes that request as verb `get` on `pods/exec`, not `create`. A Role that grants only `create` on `pods/exec` gets one 403 per exec; kubectl then falls back to SPDY, which...

🔗 [Link](https://github.com/kubernetes/website/issues/61487)

**Metadata:**
- Created: 2026-12-19
- Comments: 1
- State: open

### kubernetes/autoscaler#10922: [AWS] A node removed by scale-down counts as Unready while its instance is still terminating, so a scale-up of the same ASG in that window is doubled

**Which component are you using?**:

/area cluster-autoscaler
/area provider/aws

**What version of the component are you using?**:

Component version: cluster-autoscaler v1.35.3 (Helm). The same logic is in the code of 1.36.2, 1.37.0 and `kubernetes-sigs/cluster-autoscaler` `main` (`pkg/clusterstat...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10922)

**Metadata:**
- Created: 2026-12-19
- Comments: 1
- State: open

### kubernetes/autoscaler#10916: VPA: the recommender can record an eviction OOM again when its event watch restarts


/kind bug
/area vertical-pod-autoscaler

**What happens**
- With default API server settings, an eviction OOM can be delivered to the recommender again: once when the event arrives, and again when the recommender's event watch next restarts, as long as the event is still stored (one hour by default...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10916)

**Metadata:**
- Created: 2026-12-18
- Comments: 1
- State: open

### kubernetes/autoscaler#10915: VPA docs: sidecar-containers.md orders webhooks by webhook name, but the API server orders them by MutatingWebhookConfiguration name

**Which component are you asking about?** Vertical Pod Autoscaler (documentation)

**Page:** `vertical-pod-autoscaler/docs/sidecar-containers.md` at commit e3cf0c1 (17 Dec 2026): "Webhook Ordering Importance" (line 83), "Option 1: Webhook Ordering" (line 106 and the block at line 108) and "Example 1...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10915)

**Metadata:**
- Created: 2026-12-18
- Comments: 2
- State: open

### kubernetes/autoscaler#10920: dependabot(deps): bump golang.org/x/crypto from 0.61.0 to 0.62.0 in /cluster-autoscaler

Bumps [golang.org/x/crypto](https://github.com/golang/crypto) from 0.61.0 to 0.62.0.
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/golang/crypto/commit/e3d827ec689428c63f8691979ac3058a4b1a4cb9"><code>e3d827e</code></a> go.mod: update golang.org/x dependencies</li>
<li><a ...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10920)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10918: VPA: stop the eviction event informer on the pod informer's stop channel


#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

`NewPodListerAndOOMObserver` gets both `ctx` and `stopCh`. It stops the pod informer on `stopCh`, but the eviction event watch only on `ctx`. That was true on master, and it stays true after #10917, which moves ...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10918)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10917: VPA: count each out-of-memory eviction only once


#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

The recommender watched eviction events with no resource version and started a new watch the same way whenever one ended. A watch with no resource version begins with an `Added` event for every stored event, and the...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10917)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/cloud-provider-aws#1561: Use the kOps latest-ci marker in e2e

**What type of PR is this?**

/kind cleanup

**What this PR does / why we need it**:

`hack/e2e/run.sh` passes `latest-ci-updown-green.txt` to kubetest2 as the kOps version marker. That file was a copy of `latest-ci.txt` made by the kOps updown Prow jobs after a successful cluster up/down. Those job...

🔗 [Link](https://github.com/kubernetes/cloud-provider-aws/pull/1561)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38496: label_sync writeTemplate drops the file opened for a missing output path

**What happened**:

From reading [`label_sync/main.go`](https://github.com/kubernetes/test-infra/blob/master/label_sync/main.go) on `master`, function `writeTemplate`. I did not run `label_sync`.

When the output path does not exist, `writeTemplate` calls `os.Create` and discards the `*os.File`. Tha...

🔗 [Link](https://github.com/kubernetes/test-infra/issues/38496)

**Metadata:**
- Created: 2026-12-18
- Comments: 1
- State: open

### kubernetes/test-infra#38509: Update Linux SMB e2e Kubernetes version and node SKU

### What this PR does / why we need it

Update only the Linux SMB presubmits `pull-csi-driver-smb-e2e` and `pull-csi-driver-smb-external-e2e`:
- `KUBERNETES_VERSION`: `v1.30.2` → `v1.35.2`, matching the existing Windows 2022 jobs.
- `NODE_MACHINE_TYPE`: `Standard_D2s_v3` → `Standard_D2s_v5`.

This i...

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38509)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38495: kueue-addons: push images for release branches and tags

Run `post-kueue-addons-push-images` for release branches and semver tags too, as `post-kueue-push-images` does, so that a kueue-addons release branch pushes its `release-X.Y` images and a release tag pushes its images and Helm charts to staging.

Part of kubernetes-sigs/kueue#20918

🤖 Generated wit...

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38495)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/cloud-provider-vsphere: vsphere-cpi-chart-1.38.0

A Helm chart for vSphere Cloud Provider Interface Manager (CPI)

🔗 [Link](https://github.com/kubernetes/cloud-provider-vsphere/releases/tag/vsphere-cpi-chart-1.38.0)

**Metadata:**
- Version: vsphere-cpi-chart-1.38.0
- Published: 2026-12-18
- Prerelease: No

### kubernetes/cloud-provider-vsphere#1980: Update Dependabot branches for v1.38

**What this PR does / why we need it**:

Updates Dependabot to track the four supported CPI release branches,
from release-1.38 through release-1.35. It adds release-1.38 and
drops release-1.34.

**Which issue this PR fixes**: None

**Special notes for your reviewer**:

The master branch update conf...

🔗 [Link](https://github.com/kubernetes/cloud-provider-vsphere/pull/1980)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### containerd/rust-extensions: shim-v0.13.0

<!-- Release notes generated using configuration in .github/release.yml at shim-v0.13.0 -->

## What's Changed

### Shim crate
* shim: read a console's hangup as EOF by @mxpv in https://github.com/containerd/rust-extensions/commit/a3996bd800148553ae9440212fed5ce6dd33cab2
* shim: don't kill the named pipe logger on a failed disconnect by @mxpv in https://github.com/containerd/rust-extensions/commit/1fb899993bb76505b675db5766c586e3d86d3dac
* runc-shim: update resources with runc update by @mxpv in...

🔗 [Link](https://github.com/containerd/rust-extensions/releases/tag/shim-v0.13.0)

**Metadata:**
- Version: shim-v0.13.0
- Published: 2026-12-18
- Prerelease: No

### containerd/rust-extensions: runc-v0.5.0

<!-- Release notes generated using configuration in .github/release.yml at runc-v0.5.0 -->

## What's Changed
### Runc crate
* runc: parse the JSON that runc actually prints for state, list and events by @milantracy in https://github.com/containerd/rust-extensions/pull/517
* runc: accept null or missing hugetlb stats by @mxpv in https://github.com/containerd/rust-extensions/commit/ab8dc7e5f6641360c30000314259cc456e627ca3


**Full Changelog**: https://github.com/containerd/rust-extensions/compare...

🔗 [Link](https://github.com/containerd/rust-extensions/releases/tag/runc-v0.5.0)

**Metadata:**
- Version: runc-v0.5.0
- Published: 2026-12-18
- Prerelease: No

### containerd/rust-extensions: runc-shim-v0.3.0

<!-- Release notes generated using configuration in .github/release.yml at runc-shim-v0.3.0 -->

## What's Changed
### Runc shim crate
* runc-shim: update resources with runc update by @mxpv in https://github.com/containerd/rust-extensions/pull/508
* runc-shim: don't return from Wait while the task is paused by @milantracy in https://github.com/containerd/rust-extensions/pull/514
* runc-shim: publish TaskOOM on cgroup v2 hosts by @milantracy in https://github.com/containerd/rust-extensions/pull/...

🔗 [Link](https://github.com/containerd/rust-extensions/releases/tag/runc-shim-v0.3.0)

**Metadata:**
- Version: runc-shim-v0.3.0
- Published: 2026-12-18
- Prerelease: No

### containerd/accelerated-container-image: Development Build

## Builds
- **deps**: bump github.com/klauspost/compress in /ci/e2e [#424](https://github.com/containerd/accelerated-container-image/pull/424) ([dependabot[bot]](https://github.com/containerd/accelerated-container-image/commit/e5f6f509113c73898ce283e6c75bd09338d6ba3f))

🔗 [Link](https://github.com/containerd/accelerated-container-image/releases/tag/latest)

**Metadata:**
- Version: latest
- Published: 2026-12-18
- Prerelease: Yes


---

*This content was automatically collected on 2026-12-19 03:49:52*
