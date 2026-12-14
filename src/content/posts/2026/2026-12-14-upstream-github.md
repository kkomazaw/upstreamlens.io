---
title: "Upstream Github - 2026-12-14"
description: "CNCF upstream activity from github"
pubDate: 2026-12-14
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "pr", "cncf-cla: yes", "size/S", "approved", "sig/testing", "area/jobs", "sig/cloud-provider", "area/config", "area/kro", "test-infra", "issue", "kind/feature", "needs-triage", "website", "size/L", "sig/docs", "language/zh", "area/localization", "kind/bug", "sig/api-machinery", "sig/auth", "area/kubelet", "sig/node", "needs-sig", "sig/storage", "kind/cleanup", "size/XS", "release-note-none", "needs-ok-to-test", "needs-priority", "sig/apps", "release-note", "do-not-merge/needs-sig", "area/test", "sig/scheduling", "wg/device-management", "area/kubectl", "sig/cli", "size/XL", "do-not-merge/release-note-label-needed", "do-not-merge/work-in-progress", "size/M", "ok-to-test", "minikube", "area/vertical-pod-autoscaler", "triage/accepted", "autoscaler", "area/cluster-autoscaler", "area/prow", "sig/k8s-infra", "k8s.io", "cloud-provider-aws", "lgtm", "perf-tests", "containerd", "release", "overlaybd"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## Updates

### kubernetes/test-infra#38449: feat: add performance environment for kro

This is part of a performance run for kro on demand: https://github.com/kubernetes-sigs/kro/issues/610

More information can be read about all the architecture in this pull request:

https://github.com/kubernetes-sigs/kro/pull/1573

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38449)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#60963: Give each edX course link a distinct label on the Training page



**This is a Feature Request**

**What would you like to be added**
On https://kubernetes.io/training/, include the course name in each of the three edX links. For example, change “Go to Course” to “Go to Introduction to Kubernetes.” The link destinations can stay unchanged.

**Why is this needed**...

🔗 [Link](https://github.com/kubernetes/website/issues/60963)

**Metadata:**
- Created: 2026-12-13
- Comments: 1
- State: open

### kubernetes/website#60977: [zh] Add cluster-shutdown-and-restart.md

Add zh text to:

```
content/zh-cn/docs/tasks/administer-cluster/cluster-shutdown-and-restart.md
```

🔗 [Link](https://github.com/kubernetes/website/pull/60977)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144930: client-go/tools/clientcmd: data race and in-place mutation of ExecConfig in DirectClientConfig.ClientConfig()

### What happened?

Calling `ClientConfig()` on a `DirectClientConfig` or `DeferredLoadingClientConfig` whose `AuthInfo` configures an `exec` credential plugin mutates the underlying `*clientcmdapi.ExecConfig` in place without copying it. This causes:

1. **A data race** when `ClientConfig()` is cal...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144930)

**Metadata:**
- Created: 2026-12-14
- Comments: 2
- State: open

### kubernetes/kubernetes#144929: client-go/tools/clientcmd: data race and in-place mutation of ExecConfig in DirectClientConfig.ClientConfig()

### What happened?

Calling `ClientConfig()` on a `DirectClientConfig` or `DeferredLoadingClientConfig` whose `AuthInfo` configures an `exec` credential plugin mutates the underlying `*clientcmdapi.ExecConfig` in place without copying it. This causes:

1. **A data race** when `ClientConfig()` is cal...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144929)

**Metadata:**
- Created: 2026-12-14
- Comments: 2
- State: open

### kubernetes/kubernetes#144927: Pod cgroup left at the default cpu.weight is counted as 2537m by the scheduler and by kubelet admission ("Insufficient cpu" on an idle node, then "OutOfcpu" for running pods on kubelet restart)

### What happened?

On a single-node cluster (v1.37.2), after a reboot the scheduler refused every new pod that had a CPU request. The first such pod was created 29 minutes after the boot, and the refusals went on for 73 minutes, until I restarted k3s and with it the kubelet:

```
0/1 nodes are avai...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144927)

**Metadata:**
- Created: 2026-12-14
- Comments: 1
- State: open

### kubernetes/kubernetes#144924: OIDC authentication in 1.35 to 1.37 rejects every token once the issuer's JWKS holds one key go-jose v2 cannot parse (for example an ML-DSA key from a 1.38 cluster)

### What happened?

When the OIDC issuer's JWK Set contains one key that the API server cannot parse, kube-apiserver 1.35, 1.36 and 1.37 reject every token from that issuer, including RS256 tokens signed by an RSA key in the same set.

I reproduced this with the post-quantum keys that 1.38 can publi...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144924)

**Metadata:**
- Created: 2026-12-14
- Comments: 1
- State: open

### kubernetes/kubernetes#144922: kubectl proxy should reject Pod port-forward requests by default

### What would you like to be added?

Add the Pod `portforward` subresource to `kubectl proxy`'s default rejected
paths, alongside `exec` and `attach`. Users who intentionally need to proxy
this subresource can still supply an explicit `--reject-paths` policy.

### Why is this needed?

A Pod port-fo...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144922)

**Metadata:**
- Created: 2026-12-14
- Comments: 2
- State: open

### kubernetes/kubernetes#144917: Ephemeral volume controller drops PVC deletes that arrive as tombstones

### What happened?

The ephemeral volume controller in kube-controller-manager recreates the PVC of a generic ephemeral volume when someone deletes it while the pod still exists. It does this in `onPVCDelete` (`pkg/controller/volume/ephemeral/controller.go`), which looks up the pods that reference t...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144917)

**Metadata:**
- Created: 2026-12-13
- Comments: 1
- State: open

### kubernetes/kubernetes#144931: fix(addons): replace deprecated serviceAccount with serviceAccountName in volume-snapshot-controller

#### What type of PR is this?
/kind cleanup

#### What this PR does / why we need it:
Replaces the deprecated `pod.spec.serviceAccount` field with canonical `pod.spec.serviceAccountName` in `cluster/addons/volumesnapshots/volume-snapshot-controller/volume-snapshot-controller-deployment.yaml`.

`PodS...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144931)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144928: Avoid fmt.Sprintf allocation in IsExtendedResourceName

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

IsExtendedResourceName in pkg/apis/core/v1/helper/helpers.go and pkg/apis/core/helper/helpers.go shows up prominently in kube-scheduler CPU profiles. Currently, it formats a temporary `"requests." + name` string ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144928)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144926: Fix kube-apiserver startup failure on AlreadyExists in ClusterIP repair

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`kube-apiserver` can exit at startup if `RepairIPAddress.runOnce()` encounters `AlreadyExists` while creating an `IPAddress` object (for example, when `ipAddressLister` lags behind the allocator during startup or a c...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144926)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144925: DRA: require allowMultipleAllocations for nodeAllocatableResources capacityKey

#### What type of PR is this?

/kind bug
/sig node
/sig scheduling

#### What this PR does / why we need it:

Rejects `spec.devices[*].nodeAllocatableResources[*].mapping.capacityKey` in `ResourceSlice` validation unless `spec.devices[*].allowMultipleAllocations` is `true`.

`status.allocation.devic...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144925)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144923: kubectl proxy: reject Pod port-forward by default

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Adds the Pod `portforward` subresource to `kubectl proxy`'s default rejected
paths, alongside `exec` and `attach`. Port-forward is an active bidirectional
subresource and should require an explicit filter override ra...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144923)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144921: quota: allow ephemeral-storage in PriorityClass scope

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it:

Allows `ephemeral-storage`, `requests.ephemeral-storage`, and `limits.ephemeral-storage` to be used in `ResourceQuota` objects scoped by `PriorityClass` via `spec.scopeSelector`.

`IsResourceQuotaScopeValidForRes...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144921)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144920: WIP - scheduler: handle rejected victims in async preemption

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144920)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144918: ephemeral: handle PVC tombstones in onPVCDelete

#### What type of PR is this?

/kind bug
/sig storage

#### What this PR does / why we need it:
`onPVCDelete` in the ephemeral volume controller returned early when the object was not a `*v1.PersistentVolumeClaim`. A PVC delete that the informer delivers as a `cache.DeletedFinalStateUnknown` tombsto...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144918)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24263: Bump Kubernetes version default: v1.37.4 and latest: v1.38.0-rc.1

This PR was auto-generated by `make update-kubernetes-version` using [update-k8s-versions.yml](https://github.com/kubernetes/minikube/tree/master/.github/workflows/update-k8s-versions.yml) CI Workflow.
Please only merge if all the tests pass.

```
 M pkg/minikube/bootstrapper/bsutil/testdata/v1.38/c...

🔗 [Link](https://github.com/kubernetes/minikube/pull/24263)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10873: VPA: cap CPU startup boosts at the container LimitRange maximum

## Summary

VPA CPU startup boost can raise a container's CPU request or proportional limit above the namespace's container `LimitRange` maximum. The recommendation is capped before startup boost is applied, but the boost is not capped against that maximum afterward. The API server can reject the mu...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10873)

**Metadata:**
- Created: 2026-12-14
- Comments: 2
- State: open

### kubernetes/autoscaler#10865: Scaleway: reject target decreases below the existing node count

#### What type of PR is this?

/kind bug
/area cluster-autoscaler

#### What this PR does / why we need it:

When a scale-up from 5 to 8 times out after two nodes join, the autoscaler can ask the original node group to revert the full increase. Scaleway would send a target of 5 even though the pool ...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10865)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10864: civo: don't decrease target size below existing nodes

#### What type of PR is this?

/kind bug
/area provider/civo

#### What this PR does / why we need it:

`DecreaseTargetSize` in the Civo provider only checked the minimum size and then sent `count = target + delta` to the Civo API. The `DecreaseTargetSize` contract says it must not delete existing n...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10864)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: No

### kubernetes/k8s.io#10326: allow community SREs readonly access to argocd

The groups were created in https://github.com/kubernetes/org/pull/6900

ArgoCD granted the default read-only role to all the users in the extras.yaml file, but I turned that off, and users need to be granted permissions explicitly via github teams.

🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10326)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: No

### kubernetes/cloud-provider-aws#1549: Tagging controller panics when a Node delete arrives as a tombstone

**What happened**:
The tagging controller registers this `DeleteFunc` on the Node informer (`pkg/controllers/tagging/tagging_controller.go`):

```go
DeleteFunc: func(obj interface{}) {
	node := obj.(*v1.Node)
	tc.enqueueNode(node, deleteTag)
},
```

When the informer misses a Node delete, for exampl...

🔗 [Link](https://github.com/kubernetes/cloud-provider-aws/issues/1549)

**Metadata:**
- Created: 2026-12-13
- Comments: 1
- State: open

### kubernetes/cloud-provider-aws#1550: tagging: handle node tombstones in the delete handler

**What type of PR is this?**

/kind bug

**What this PR does / why we need it**:
The tagging controller's Node `DeleteFunc` converted the informer object to `*v1.Node` without a check. When the informer misses a delete and finds it on the next relist, it passes a `cache.DeletedFinalStateUnknown` tom...

🔗 [Link](https://github.com/kubernetes/cloud-provider-aws/pull/1550)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: No

### kubernetes/perf-tests#4661: build(deps): bump k8s.io/client-go from 0.37.3 to 0.37.4 in /util-images/watch-list

Bumps [k8s.io/client-go](https://github.com/kubernetes/client-go) from 0.37.3 to 0.37.4.
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/kubernetes/client-go/commit/99bc7961d2f5e9148d3aa5d2c337fd86ca3e9bf8"><code>99bc796</code></a> Update dependencies to v0.37.4 tag</li>
<l...

🔗 [Link](https://github.com/kubernetes/perf-tests/pull/4661)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/perf-tests#4654: build(deps): bump k8s.io/kubernetes from 1.37.3 to 1.37.4 in /benchmark

Bumps [k8s.io/kubernetes](https://github.com/kubernetes/kubernetes) from 1.37.3 to 1.37.4.
<details>
<summary>Release notes</summary>
<p><em>Sourced from <a href="https://github.com/kubernetes/kubernetes/releases">k8s.io/kubernetes's releases</a>.</em></p>
<blockquote>
<h2>v1.37.4</h2>
<p>See <a hre...

🔗 [Link](https://github.com/kubernetes/perf-tests/pull/4654)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/perf-tests#4651: build(deps): bump k8s.io/kubernetes from 1.37.3 to 1.37.4 in /dns/jsonify

Bumps [k8s.io/kubernetes](https://github.com/kubernetes/kubernetes) from 1.37.3 to 1.37.4.
<details>
<summary>Release notes</summary>
<p><em>Sourced from <a href="https://github.com/kubernetes/kubernetes/releases">k8s.io/kubernetes's releases</a>.</em></p>
<blockquote>
<h2>v1.37.4</h2>
<p>See <a hre...

🔗 [Link](https://github.com/kubernetes/perf-tests/pull/4651)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/perf-tests#4647: build(deps): bump k8s.io/client-go from 0.37.3 to 0.37.4 in /util-images/probes

Bumps [k8s.io/client-go](https://github.com/kubernetes/client-go) from 0.37.3 to 0.37.4.
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/kubernetes/client-go/commit/99bc7961d2f5e9148d3aa5d2c337fd86ca3e9bf8"><code>99bc796</code></a> Update dependencies to v0.37.4 tag</li>
<l...

🔗 [Link](https://github.com/kubernetes/perf-tests/pull/4647)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### containerd/overlaybd: Development Build

## Commits
- parallelize appends, serialize resize and restack against in-flight writes (#481) [#481](https://github.com/containerd/overlaybd/pull/481) ([Zhaoxiang Huang](https://github.com/containerd/overlaybd/commit/bbcc2b3cda59438976984d54b850a619211ed990))

🔗 [Link](https://github.com/containerd/overlaybd/releases/tag/latest)

**Metadata:**
- Version: latest
- Published: 2026-12-14
- Prerelease: Yes


---

*This content was automatically collected on 2026-12-14 12:23:39*
