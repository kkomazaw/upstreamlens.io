---
title: "Upstream Github - 2026-12-18"
description: "CNCF upstream activity from github"
pubDate: 2026-12-18
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "sig/autoscaling", "needs-triage", "sig/api-machinery", "area/kubelet", "sig/node", "kind/feature", "priority/important-longterm", "pr", "sig/network", "area/kube-proxy", "release-note", "size/L", "cncf-cla: yes", "needs-ok-to-test", "needs-priority", "area/test", "sig/testing", "approved", "size/XL", "sig/apps", "do-not-merge/release-note-label-needed", "do-not-merge/work-in-progress", "do-not-merge/needs-kind", "kind/cleanup", "size/XS", "release-note-none", "sig/auth", "size/M", "sig/cloud-provider", "ok-to-test", "sig/storage", "wg/device-management", "priority/important-soon", "lgtm", "do-not-merge/cherry-pick-not-approved", "do-not-merge/hold", "triage/accepted", "sig/scheduling", "sig/windows", "kind/flake", "size/S", "sig/contributor-experience", "area/apiserver", "size/XXL", "kind/api-change", "area/code-generation", "do-not-merge/contains-merge-commits", "wg/node-lifecycle", "minikube", "needs-kind", "cloud-provider-aws", "website", "priority/awaiting-more-evidence", "kubeadm", "priority/backlog", "area/vertical-pod-autoscaler", "autoscaler", "area/cluster-autoscaler", "area/dependency", "cloud-provider-vsphere", "containerd", "release", "overlaybd", "cncf", "prow-github-actions", "needs-group", "toc"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#145077: DRA: remove v1beta1 kubelet gRPC API and fix version selection

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

v1beta1 was deprecated in 1.34 when v1 was introduced. It is safe (all current     DRA drivers and supported kubelet releases should support v1) and    allowed (because of the deprecation) to remove it now.

v1be...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145077)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10913: feat(buffers): implement shared buffer conditions and reasons AEP

#### What type of PR is this?
/kind feature
/kind api-change

<!--
Add one of the following kinds:
/kind bug
/kind dependency
/kind cleanup
/kind documentation
/kind feature

Optionally add one or more of the following kinds if applicable:
/kind api-change
/kind deprecation
/kind failing-test
/kind ...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10913)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/cloud-provider-vsphere#1974: Update Go to 1.27.5 for net/http security fixes

Use Go 1.27.5 for the weekly security scan and other Makefile targets. It includes the net/http HTTP/2 fixes reported by govulncheck (GO-2026-7052): https://pkg.go.dev/vuln/GO-2026-7052

🔗 [Link](https://github.com/kubernetes/cloud-provider-vsphere/pull/1974)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### cncf/toc#2416: das: map the Cloud Native Agentic Standards to the initiative chapters (standards-mapping.md)

Part of the Distributed Agentic Systems initiative (#1746). Follow-up from #2370, as proposed there by @caldeirav.

The Cloud Native Agentic Standards cover five areas (general; control and communication; observability; governance; security) that cut across the initiative's chapters, so the mapping ...

🔗 [Link](https://github.com/cncf/toc/issues/2416)

**Metadata:**
- Created: 2026-12-17
- Comments: 0
- State: open

## Updates

### kubernetes/kubernetes#145100: HPA counts unmatched CPU samples when calculating the desired replica count

### What happened?

`GetResourceUtilizationRatio` skips a sample if it can't find a matching CPU request. The sample stays in `metrics`, though, so `GetResourceReplicas` counts it again when it uses `len(metrics)` after filling in missing samples.

Say three pods have equal CPU requests and a 50% ta...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145100)

**Metadata:**
- Created: 2026-12-18
- Comments: 2
- State: open

### kubernetes/kubernetes#145097: [Umbrella] Declarative In-Use Detection and Field Dropping

Adding new feature-gated fields is one of the most common API changes. When adding new fields, the largest source of toil for both API authors and reviewers is deciding how to handle objects that already use a feature gate when the feature gate is disabled. This, combined with declarative field drop...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145097)

**Metadata:**
- Created: 2026-12-18
- Comments: 2
- State: open

### kubernetes/kubernetes#145096: Topology Manager: the `numa_node` alignment metrics are not reported until the first alignment is counted

### What happened?

The Topology Manager does not report its alignment metrics with the value 0 after the kubelet starts. The series with `boundary="numa_node"` of

* `kubelet_container_aligned_compute_resources_count`
* `kubelet_container_aligned_compute_resources_failure_count`

do not exist until...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145096)

**Metadata:**
- Created: 2026-12-18
- Comments: 2
- State: open

### kubernetes/kubernetes#145090: faster node status update on device plugin signals

Today kubelet will resync node status periodically (once in 10s) - this means that devices, reported by Device Plugin, that appeared or become unhealthy are not reported back immediately, introducing up to 10s delay in scheduling decisions.

triggering node status resync from device manager will mak...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145090)

**Metadata:**
- Created: 2026-12-17
- Comments: 1
- State: open

### kubernetes/kubernetes#145099: kube-proxy: probe iptables nfacct match support

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

kube-proxy currently checks only whether the nfacct netlink subsystem can create counters. On kernels that support netlink nfacct but lack the iptables `xt_nfacct` match extension, kube-proxy still emits `-m nfacct` ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145099)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145098: Initialize the Topology Manager metrics after they are registered

#### What type of PR is this?

/kind bug
/sig node
/area kubelet

#### What this PR does / why we need it:

The Topology Manager set its alignment metrics to 0 in `NewManager`. The kubelet creates the manager before it registers its metrics, and a metric that is not registered yet drops the values i...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145098)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145095: Sync node status as soon as device plugin device counts change

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Devices that a device plugin registers, or marks unhealthy, reach the node's capacity and allocatable only on the next periodic node status update, up to `nodeStatusUpdateFrequency` (10s by default) later. Until then...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145095)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145094: fix(remotecommand): wait for ContextWriter after cancel

During StreamWithContext execution, after the context was cancelled, writers could still write into Stdout and Stderr.

Waiting for every Write would hang the call if Write blocks. Stdout and Stderr may implement ContextWriter. StreamWithContext passes its context to WriteContext and does not return...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145094)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145093: [WIP] Disruption batch pod events

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145093)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145092: Test that TokenRequest stays at Metadata in the GCE audit policy

#### What type of PR is this?

/kind cleanup
/sig auth

#### What this PR does / why we need it:

#102040 added `serviceaccounts/token` to the `Metadata` rule of the GCE master audit policy. That keeps TokenRequest responses, which contain the issued token, out of the audit log. Thanks for that fix!...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145092)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145091: deployment: look up ReplicaSets by owner index instead of listing the namespace

#### What type of PR is this?

/kind feature
/sig apps

#### What this PR does / why we need it:

On every sync, the Deployment controller lists every ReplicaSet in the Deployment's namespace, then `ClaimReplicaSets` keeps the ones it owns and adopts matching orphans. Each Deployment keeps up...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145091)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145089: kube-controller-manager: reduce startup time

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

The primary motivation is to reduce time-to-ready for a new `kind` cluster.

The kube-controller-manager creates a service account for each controller at startup.

Use a separate client with higher burs...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145089)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145088: Count the Topology Manager alignment metric of a pod update when it is committed

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

The Topology Manager counted `container_aligned_compute_resources_count{boundary="numa_node"}` in `Admit`.
For an update of a pod (e.g. an in-place resize) this is too early. The Topology Manager admit handler runs
b...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145088)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145087: k8s can accidently format remote disks

k8s can sometimes accidently format a remote disk if blkid returned error code 2 while disk was not fully available on the node.

This could result in bugs like
https://github.com/kubernetes/kubernetes/issues/95183

This PR improves the situation by doing following things (but MAY not fully res...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145087)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145086: DRA: apply DeviceTaintRules in a fixed order in the ResourceSlice tracker

#### What type of PR is this?

/kind bug
/sig node
/wg device-management

#### What this PR does / why we need it:

`syncSlice` passes the DeviceTaintRules from `GetIndexer().List()` to `applyPatches`, and that list is in random order. When two rules taint the same device, the taints of the patched ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145086)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145085: DRA kubelet: checkpoint claims once before NodePrepareResources

#### What type of PR is this?

/kind bug
/sig node
/wg device-management

#### What this PR does / why we need it:

`prepareResources` adds all claims of a pod to the claim info cache in one `withLock` call. Inside that call, it wrote the checkpoint after each claim. The checkpoint holds every claim...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145085)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145084: Automated cherry pick of #144769: Job controller: look for PG templates in CPG templates as well

Cherry pick of #144769 on release-1.38.

#144769: Job controller: look for PG templates in CPG templates as well

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is t...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145084)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145083: nodedeclaredfeatures: filter Linux-only features on Windows nodes

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145083)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145082: kubelet/stats: fix Windows HNS multi-interface deduplication and ordering

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145082)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145081: scheduler: skip zero atomic adds in PodTopologySpread PreScore

#### What type of PR is this?

/kind cleanup
/sig scheduling
/hold
Waiting on https://github.com/kubernetes/kubernetes/pull/144743 to merge before rebasing onto `master`.

#### What this PR does / why we need it:

In `PodTopologySpread.PreScore`, each worker scans its assigned nodes via `pl.parallel...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145081)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145080: AGENTS.md: discourage proxying and lengthy text



<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145080)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145079: kubelet/cm: implement Windows PodResources memory getters

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145079)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145078: kubelet/eviction: make Windows memory threshold notifier cancellation-safe

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Make `windowsMemoryThresholdNotifier.Start` cancellation-safe so cancelling the eviction manager context stops memory threshold polling cleanly without leaking goroutines or deadlocking:

- Replace the endless `for t...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145078)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24297: WIP: Kicbase fixes

Work in progress, address review comments from #24204 and simplify things.

🔗 [Link](https://github.com/kubernetes/minikube/pull/24297)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/cloud-provider-aws#1559: Automated cherry pick of #1558: Update the k8s dependencies to 1.38.0

Cherry pick of #1558 on release-1.38.

#1558: Update the k8s dependencies to 1.38.0

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

```release-note

```

/kind cleanup

```release-note
NONE
``...

🔗 [Link](https://github.com/kubernetes/cloud-provider-aws/pull/1559)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: No

### kubernetes/cloud-provider-aws#1552: Automated cherry pick of #1550: tagging: handle node tombstones in the delete handler

Cherry pick of #1550 on release-1.33.

#1550: tagging: handle node tombstones in the delete handler

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

```release-note
Fixed a panic in the tagging...

🔗 [Link](https://github.com/kubernetes/cloud-provider-aws/pull/1552)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#61304: [en] Improve external documentation links in the Network Plugins page

### Description

The [Network Plugins](https://kubernetes.io/docs/concepts/cluster-administration/networking/#network-plugins) documentation page contains external links that direct readers to GitHub repositories, source files, or project READMEs instead of official documentation websites.

These de...

🔗 [Link](https://github.com/kubernetes/website/issues/61304)

**Metadata:**
- Created: 2026-12-17
- Comments: 2
- State: open

### kubernetes/kubeadm#3351: kubeadm upgrade: etcd cannot start after the etcd rollback on 1.36 to 1.37

## What keywords did you search in kubeadm issues before filing this one?

`etcd rollback`, `rollbackEtcdData`, `did not change after`, `previous etcd`, `etcd downgrade`, `is not supported`, and the same in kubernetes/kubernetes.

#3297 and kubernetes/kubernetes#138413 are about why kubeadm times ou...

🔗 [Link](https://github.com/kubernetes/kubeadm/issues/3351)

**Metadata:**
- Created: 2026-12-17
- Comments: 1
- State: open

### kubernetes/kubeadm#3352: kubeadm rejects valid false spellings of allocate-node-cidrs

### What happened?

`kubeadm config validate` rejects a `/25` pod subnet with `allocate-node-cidrs: "False"` or `"0"` in `controllerManager.extraArgs`. The error says the pod subnet is smaller than the default `/24` node subnet. Changing only that argument to `"false"` makes the same config pass.

#...

🔗 [Link](https://github.com/kubernetes/kubeadm/issues/3352)

**Metadata:**
- Created: 2026-12-17
- Comments: 2
- State: open

### kubernetes/autoscaler#10914: VPA: add in-place resize timeout flags to the updater

#### What type of PR is this?

/kind feature
/area vertical-pod-autoscaler

#### What this PR does / why we need it:

Adds the two updater flags specified in AEP-4016 to configure when a stalled in-place resize falls back to eviction in `InPlaceOrRecreate` mode:

- `--in-place-deferred-resize-timeou...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10914)

**Metadata:**
- Created: 2026-12-18
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/autoscaler#10912: dependabot(deps): bump sigs.k8s.io/cloud-provider-azure/pkg/azclient from 0.26.6 to 0.27.0 in /cluster-autoscaler

Bumps [sigs.k8s.io/cloud-provider-azure/pkg/azclient](https://github.com/kubernetes-sigs/cloud-provider-azure) from 0.26.6 to 0.27.0.
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/kubernetes-sigs/cloud-provider-azure/commit/f4a3e5e65fb7e8e27bf53dad6b280f23c2e69177"><code>...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10912)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10911: Add CapacityBuffer v1 API and generated clients

#### What type of PR is this?

/kind feature
/kind api-change

#### What this PR does / why we need it:

Introduces the GA `autoscaling.x-k8s.io/v1` API package for `CapacityBuffer` along with generated clients, informers, listers, applyconfigurations, deepcopy methods, and the updated multi-version...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10911)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/cloud-provider-vsphere#1975: :book:[docs]: pre v1.38.0 release document update

This is an auto generated PR to update cloud-provider-vsphere repo document to v1.38.0

🔗 [Link](https://github.com/kubernetes/cloud-provider-vsphere/pull/1975)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### containerd/containerd#14796: filters.Parse rejects a valid literal U+FFFD in a quoted value but accepts its escape

### Description

`filters.Parse` accepts `labels.note=="abc\uFFFDxyz"` but rejects `labels.note=="abc�xyz"`. The second form is what Go's `%q` produces.

### Steps to reproduce the issue

Save the following as `filters_test.go` at the root of a containerd checkout and run `go test -mod=vendor -count...

🔗 [Link](https://github.com/containerd/containerd/issues/14796)

**Metadata:**
- Created: 2026-12-17
- Comments: 0
- State: open

### containerd/containerd#14795: oci.WithoutMounts leaves an existing mount when the requested destination ends in a slash

### Description

`oci.WithoutMounts("/data/")` leaves `/data/` in the spec. Replacing the mount the way [ctr run](https://github.com/containerd/containerd/blob/15e392667a93c0d99dd57066f00cd4cd72c6fd8b/cmd/ctr/commands/run/run.go#L46-L59) does then leaves both the old and new entries.

### Steps to r...

🔗 [Link](https://github.com/containerd/containerd/issues/14795)

**Metadata:**
- Created: 2026-12-17
- Comments: 0
- State: open

### containerd/containerd#14794: WithCheckpointTask returns success when it cannot marshal checkpoint options

### Description

`WithCheckpointTask` returns `nil` if it can't encode the options. No checkpoint RPC is sent and the index stays empty.

### Steps to reproduce the issue

Save the following as `checkpoint_test.go` at the root of a containerd checkout and run `go test -mod=vendor -count=1 -v checkpo...

🔗 [Link](https://github.com/containerd/containerd/issues/14794)

**Metadata:**
- Created: 2026-12-17
- Comments: 0
- State: open

### containerd/overlaybd: Development Build

## Commits
- zero-initialize SegmentMapping default constructor (#499) [#499](https://github.com/containerd/overlaybd/pull/499) ([zhenjiaseu](https://github.com/containerd/overlaybd/commit/388a645f0361d77098214bb2cb7041679b0799b6))

🔗 [Link](https://github.com/containerd/overlaybd/releases/tag/latest)

**Metadata:**
- Version: latest
- Published: 2026-12-17
- Prerelease: Yes

### cncf/prow-github-actions#808: feat: support commands in opened issue and pr bodies

# Description

Run configured `/commands` from the body when an issue or pull request is `opened` (before `require_matching_label` and `blunderbuss`), so labels or assignments like `/kind` or `/assign` in templates apply right on open without needing a follow-up comment.

- Extract `parseCommandConf...

🔗 [Link](https://github.com/cncf/prow-github-actions/pull/808)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No


---

*This content was automatically collected on 2026-12-18 03:54:24*
