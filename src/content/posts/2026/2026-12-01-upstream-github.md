---
title: "Upstream Github - 2026-12-01"
description: "CNCF upstream activity from github"
pubDate: 2026-12-01
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "sig/node", "needs-triage", "sig/storage", "kind/flake", "needs-sig", "sig/scheduling", "kind/feature", "wg/workload-aware-scheduling", "sig/api-machinery", "wg/device-management", "pr", "area/apiserver", "size/M", "cncf-cla: yes", "needs-ok-to-test", "do-not-merge/release-note-label-needed", "needs-priority", "area/kubectl", "release-note", "sig/cli", "area/test", "kind/cleanup", "size/L", "release-note-none", "sig/testing", "do-not-merge/hold", "size/XXL", "sig/instrumentation", "do-not-merge/work-in-progress", "area/e2e-test-framework", "area/dependency", "sig/architecture", "wg/structured-logging", "do-not-merge/needs-kind", "size/XL", "sig/apps", "cncf-cla: no", "kind/api-change", "size/S", "kind/failing-test", "size/XS", "approved", "lgtm", "ok-to-test", "sig/network", "area/kubelet", "area/kube-proxy", "area/cloudprovider", "sig/cluster-lifecycle", "sig/auth", "do-not-merge/cherry-pick-not-approved", "area/code-generation", "sig/cloud-provider", "kind/dependency", "sig/etcd", "sig/windows", "area/ipvs", "priority/important-soon", "triage/accepted", "sig/k8s-infra", "k8s.io", "area/artifacts", "area/registry.k8s.io", "area/kinder", "kubeadm", "release", "autoscaler", "area/cluster-autoscaler", "area/vertical-pod-autoscaler", "area/addon-resizer", "kind/documentation", "kubectl", "language/en", "website", "sig/docs", "language/zh", "area/localization", "sig/release", "area/release-eng", "area/jobs", "area/provider/ibmcloud", "area/config", "test-infra", "node-problem-detector", "sig/contributor-experience", "kind/kep", "enhancements", "envoyproxy", "gateway"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#144559: PodResources API: report DRA admin access for allocated devices

### What would you like to be added?

Add an optional `admin_access` field to `ClaimResource` in the kubelet PodResources v1 API, reporting whether the device was allocated with admin access (`status.allocation.devices.results[].adminAccess`, KEP-5018):

```proto
message ClaimResource {
    repeated...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144559)

**Metadata:**
- Created: 2026-12-01
- Comments: 3
- State: open

### kubernetes/autoscaler#10771: Expose typed CustomResourceDefinition objects from apis module

#### What type of PR is this?
/kind feature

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
/kind flake
/kind regre...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10771)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/enhancements#6537: sig-contribex: update kep-0000-community-forum number to KEP 6534

fix https://github.com/kubernetes/enhancements/issues/6534

ref: https://github.com/kubernetes/contributor-site/issues/847

/assign @kubernetes/sig-contributor-experience 

🔗 [Link](https://github.com/kubernetes/enhancements/pull/6537)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

## Updates

### kubernetes/kubernetes#144577: memorymanager: uint64 underflow and missing hugepage reservation in AllocatePod when hugepages are only declared at container level

### What happened?

With `PodLevelResources` and `PodLevelResourceManagers` enabled, the Memory Manager `Static` policy, and Topology Manager `pod` scope, admitting a Guaranteed Pod that declares `cpu`/`memory` at `pod.Spec.Resources` while declaring `hugepages-*` only at the container level causes:...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144577)

**Metadata:**
- Created: 2026-12-01
- Comments: 3
- State: open

### kubernetes/kubernetes#144576: [sig-storage] PersistentVolumes NFS with multiple PVs and PVCs all in same ns should create 3 PVs and 3 PVCs: test write access

### Which jobs are flaking?

pull-kubernetes-e2e-kind

### Which tests are flaking?

Kubernetes e2e suite: [It] [sig-storage] PersistentVolumes NFS with multiple PVs and PVCs all in same ns should create 3 PVs and 3 PVCs: test write access 

### Since when has it been flaking?

Not sure. got this fl...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144576)

**Metadata:**
- Created: 2026-12-01
- Comments: 1
- State: open

### kubernetes/kubernetes#144573: Clarify NUMA placement for Guaranteed Pods with fractional CPU requests

### What happened?

On a Linux node configured with the static CPU Manager, the Static Memory Manager, and a non-`none` Topology Manager policy, a Pod can be in the `Guaranteed` QoS class while requesting a fractional CPU amount and memory.

For example, with CPU and memory requests equal to their l...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144573)

**Metadata:**
- Created: 2026-12-01
- Comments: 5
- State: open

### kubernetes/kubernetes#144571: Misleading error message when setting --secure-port to 65536 in kube-scheduler/kube-controller-manager

### What happened?

`kube-scheduler --secure-port=65536` fails with:

```
--secure-port 65536 must be between 1 and 65535, inclusive. **It cannot be turned off with 0**
```

But 0 is allowed for `kube-scheduler`/`kube-controller-manager` as said in `kube-scheduler/kube-controller-manager --help`:

`...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144571)

**Metadata:**
- Created: 2026-12-01
- Comments: 3
- State: open

### kubernetes/kubernetes#144569: Gang PodGroup: opt out of preemption for pods above minCount

Currently the scheduler lets a gang `PodGroup` preempt for all of its pending pods. This includes pods above `minCount`.
Reaching `minCount` does not stop preemption, it only delays it to a later scheduling cycle.
A scenario when this is a problem:

1. An elastic workload (e.g. Ray/PyTorch) needs 3 ...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144569)

**Metadata:**
- Created: 2026-12-01
- Comments: 2
- State: open

### kubernetes/kubernetes#144563: Allow using Lease coordination primitives without the built-in Coordinated Leader Election controller

### What would you like to be added?

/kind feature
/sig api-machinery

I'd like to keep the client contract for coordinated leases separate from the server-side implementation.

Client contract being:
- `Lease` having a `preferredHolder` and `strategy` property
- client-go's `LeaderElectionConfig` ...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144563)

**Metadata:**
- Created: 2026-12-01
- Comments: 5
- State: open

### kubernetes/kubernetes#144575: Fix --secure-port range error when port 0 is allowed

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144575)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144574: kubectl get: return error instead of panicking on unsortable --sort-by fields

#### What type of PR is this?
/kind bug
/sig cli

#### What this PR does / why we need it:
Previously, `kubectl get --sort-by <non-scalar-field>` (such as `.status` or `.metadata.labels`) passed `NewTableSorter` / `SortObjects` validation and only discovered the unsortable type inside `sort.Sort`'s ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144574)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144572: scheduler: add integration tests for pod groups observed after their pods

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144572)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144568: WIP: goroutine leak invariant


#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

This is a fork of https://github.com/kubernetes/kubernetes/pull/141850 to try out some additional changes. Don't review or merge.

#### Which issue(s) this PR is related to:

#### Special notes for your reviewer...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144568)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144567: kube-log-runner: keep backups when the log rotates twice in a second

/kind bug
/sig instrumentation
/wg structured-logging

**What this PR does / why we need it**:

Backups are named from the current time to the second. A log that rotates twice
within one second renames over the first backup, so only the last one survives.

Add a `.N` counter before the extension whe...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144567)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144566: apiserver: Add behavioral tests for request duration

#### What type of PR is this?

/kind cleanup
/sig instrumentation

#### What this PR does / why we need it:

Adds behavioral test coverage for `apiserver_request_duration_seconds` for normal and dry-run POST requests, verifying that total latency includes APF queue waiting time.

#### Which issue(s)...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144566)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144565: kubectl expose: derive selector, labels and ports per object

Fixes #144546.

`kubectl expose deployment alpha beta` built beta's Service from alpha: selector `app: alpha`, port 8080 instead of 9090, so traffic would go to the wrong pods. The derived values sat on the options struct and were never reset between objects.

This saves the user-provided options be...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144565)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144564: kubectl debug: error on unknown --set-image container names

Fixes #144547.

`kubectl debug pod/x --copy-to=x --set-image=nope=busybox` used to create the copy, exit 0 and leave the image untouched. Keys in `--set-image` that don't match a container are skipped silently, and Validate never checks them.

The copy path now checks the keys before applying the ov...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144564)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144562: kubectl: show a dash for unbounded pod limits in describe node

/kind bug
/sig cli

Show a dash when a pod has no effective CPU or memory limit. A pod-level limit still shows its value and percentage.

Fixes kubernetes/kubectl#1385.

The kubectl describe package tests passed, including mixed container limits and a pod-level memory limit.

```release-note
kubectl...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144562)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144561: Separate pod validation defaults from allowances

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144561)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144560: scheduler/cache: compact ImageStates with dense node-ID bitsets and interned image sets

#### What type of PR is this?

/kind cleanup
/sig scheduling

#### What this PR does / why we need it:

1. Replaces per-image `sets.Set[string]` node-name maps inside `pkg/scheduler/backend/cache` with geometrically-grown dense node-ID bitsets (`[]uint64`) and interned per-node image sets, and adds ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144560)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144558: component-helpers/resource: avoid intermediate ResourceList map allocations in PodRequests/PodLimits

#### What type of PR is this?

/kind cleanup
/sig node
/sig scheduling

#### What this PR does / why we need it:

Eliminates per-container intermediate `v1.ResourceList` map clones inside `PodRequests` / `PodLimits` / `AggregateContainerRequests` / `AggregateContainerLimits` by aggregating directly ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144558)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144555: e2e/node: skip HostCleanup NFS tests early when SSH or NodeExternalIP is unavailable


<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/d...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144555)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144554: Add DenyAll policy to kuberc defaults

#### What type of PR is this?

/kind feature
/sig cli

#### What this PR does / why we need it:
Found this while working on a blog post for kuberc GA. We have our defaults documented in https://kubernetes.io/docs/reference/kubectl/kuberc/#suggested-defaults, but our defaulting logic in the code did ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144554)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144553: test: wait for injected stalls before the settled check

#### What type of PR is this?

/kind flake
/sig apps api-machinery

#### What this PR does / why we need it:

`TestDaemonSetReconcileRobustnessMatrix/ExpectationsTimeout` fails sometimes.

in this scenario, the pod watch event is held for 2s. during this time, `EnsureReady` stops each sync, so the c...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144553)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144552: Automated cherry pick of #143461: Bump grpc to 1.85.0

Cherry pick of #143461 on release-1.37.

#143461: Bump grpc to 1.85.0

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind cleanup
/kind dependency


```release-...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144552)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144551: client-go/jsonpath: keep evaluating remaining inputs after an empty range

#### What type of PR is this?

/kind bug
/sig cli
/sig api-machinery

#### What this PR does / why we need it:

`evalArray` in `client-go/util/jsonpath` returned immediately when one of the
input values produced a zero-length range, so the results for the remaining
inputs were dropped silently. An e...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144551)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144549: e2e invariant: make skipping clearer, add label

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

When the invariant checks get skipped because they were not enabled, they still showed up in JUnit as "passed" with no output, which was a bit misleading because that's also what one gets when checking passes wit...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144549)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144548: coordination/v1beta1: defer LeaseCandidate removal to 1.40

#### What type of PR is this?

/kind cleanup
/kind api-change

#### What this PR does / why we need it:

Coordinated leader election is still in beta ([kube_features.go:433-436](https://github.com/kubernetes/kubernetes/blob/master/staging/src/k8s.io/apiserver/pkg/features/kube_features.go#L433-L436)...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144548)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144545: Split out "proxy backend" interface

#### What type of PR is this?
/kind cleanup

#### What this PR does / why we need it:
Reorganizes kube-proxy startup:
- Split `proxy.Provider` into `proxy.Backend` and `proxy.Proxier`, so we can properly distinguish "backend as a whole" state from "single-stack proxier" state.
- Move all non-IP-fami...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144545)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/k8s.io#10270: TLS expiration for *.k8s.io follow-ups

Follow-up to #10269 and #9389. This is the second time this year the `k8s-io-prod` cert expired, for two different reasons (#9389 was a dangling domain in `certificate-prod.yaml`, #10269 was GKE's `managed-certificate-controller` leaving 9-10 duplicate certs in `ingress.gcp.kubernetes.io/pre-shared-...

🔗 [Link](https://github.com/kubernetes/k8s.io/issues/10270)

**Metadata:**
- Created: 2026-12-01
- Comments: 4
- State: open

### kubernetes/k8s.io#10268: slack-infra: promote slack-welcomer to registry.k8s.io

**What this PR does / why we need it**:

Promotes slack-welcomer v20261130-e82f48a from k8s-staging-slack-infra to registry.k8s.io. This is a prerequisite for kubernetes/k8s.io#10267, which bumps the slack-welcomer deployment to this image.

/cc @Priyankasaggu11929

🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10268)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubeadm#3342: kinder: add support for native kube build

Add a new artifact 'source' type called LocalBuildSource. It's the same as LocalRepositorySource but also
calls 'make quick-release-images...' and preps a folder ready for kinder to consume for its node image.

This would allow k/k CI trough kinder-run-kubernetes-ci.sh to build all artifacts per ...

🔗 [Link](https://github.com/kubernetes/kubeadm/pull/3342)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler: cluster-autoscaler-chart-9.61.0

Scales Kubernetes worker nodes within autoscaling groups.

🔗 [Link](https://github.com/kubernetes/autoscaler/releases/tag/cluster-autoscaler-chart-9.61.0)

**Metadata:**
- Version: cluster-autoscaler-chart-9.61.0
- Published: 2026-11-30
- Prerelease: No

### kubernetes/autoscaler#10767: vpa-recommender: zero-alloc Prometheus metrics and cached target/controller lookup

#### What type of PR is this?

/kind cleanup
/area vertical-pod-autoscaler

#### What this PR does / why we need it:

Eliminates per-reconciliation Prometheus label-map allocations and repeated VPA target selector / controller lookups across `pkg/utils/metrics/recommender`, `pkg/utils/metrics/qualit...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10767)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/autoscaler#10766: vpa-recommender: direct VPA status comparison and JSON patch serialization

#### What type of PR is this?

/kind cleanup
/area vertical-pod-autoscaler

#### What this PR does / why we need it:

Replaces reflection-heavy `apiequality.Semantic.DeepEqual` status comparisons and `encoding/json` patch marshaling in `pkg/utils/vpa/api.go` with direct structural equality and buffe...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10766)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/autoscaler#10765: vpa-recommender: adaptive compact histograms and LUT bucket lookup

#### What type of PR is this?

/kind cleanup
/area vertical-pod-autoscaler

#### What this PR does / why we need it:

Replaces eager dense bucket allocations (`176`–`505` `float64`s per histogram) and per-sample `math.Log`/`math.Pow` calls in `pkg/recommender/util` with adaptive compact storage and ...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10765)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/autoscaler#10764: vpa-recommender: streaming pod/metrics input and slab-allocated spec extraction

#### What type of PR is this?

/kind cleanup
/area vertical-pod-autoscaler

#### What this PR does / why we need it:

Eliminates per-tick intermediate allocations across `vpa-recommender` pod spec, metrics, and OOM ingestion (`pkg/recommender/input`, `pkg/utils/resources`, `pkg/utils/metrics/resourc...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10764)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/autoscaler#10763: vpa-recommender: checkpoint active-pod index, unboxed aggregate keys, and worker dispatch

#### What type of PR is this?

/kind cleanup
/area vertical-pod-autoscaler

#### What this PR does / why we need it:

Optimizes `vpa-recommender` checkpoint container lookup, aggregate state map keys, and worker dispatch:

1. **Unboxed `aggregateStateKey` storage**: Replaces interface-keyed `cluster...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10763)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/autoscaler#10761: build(deps): bump actions/setup-go from 7.0.0 to 7.1.0

Bumps [actions/setup-go](https://github.com/actions/setup-go) from 7.0.0 to 7.1.0.
<details>
<summary>Release notes</summary>
<p><em>Sourced from <a href="https://github.com/actions/setup-go/releases">actions/setup-go's releases</a>.</em></p>
<blockquote>
<h2>v7.1.0</h2>
<h2>What's Changed</h2>
<h3>...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10761)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10760: build(deps): bump azure/setup-helm from 5.0.1 to 5.1.0

Bumps [azure/setup-helm](https://github.com/azure/setup-helm) from 5.0.1 to 5.1.0.
<details>
<summary>Release notes</summary>
<p><em>Sourced from <a href="https://github.com/azure/setup-helm/releases">azure/setup-helm's releases</a>.</em></p>
<blockquote>
<h2>v5.1.0</h2>
<h3>Added</h3>
<ul>
<li><a h...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10760)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10759: build(deps): bump k8s.io/client-go from 0.37.2 to 0.37.3 in /addon-resizer

Bumps [k8s.io/client-go](https://github.com/kubernetes/client-go) from 0.37.2 to 0.37.3.
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/kubernetes/client-go/commit/d827c4c2ef5aaf5bdb3d45fd74fae0bb0f6e3ee2"><code>d827c4c</code></a> Update dependencies to v0.37.3 tag</li>
<l...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10759)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10758: build(deps): bump k8s.io/component-base from 0.37.2 to 0.37.3 in /addon-resizer

Bumps [k8s.io/component-base](https://github.com/kubernetes/component-base) from 0.37.2 to 0.37.3.
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/kubernetes/component-base/commit/eb04a8473a8bad1fc3cd51d31bbf960612345e13"><code>eb04a84</code></a> Update dependencies to v0.3...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10758)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10757: VPA: do not cache transient /scale lookup errors in the controller fetcher

#### What type of PR is this?

/kind bug
/area vertical-pod-autoscaler

#### What this PR does / why we need it:

**Issue**

The controller fetcher keeps a cache of `/scale` lookups. It stores errors in that cache too. In the admission controller and the updater, nothing ever refreshes or removes ca...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10757)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10755: Say annotation, not label, in integer CPU flag help

<!-- copilot-assessment:v1 -->
### Agent assessment

Self-reported assessment, not an independent review.

Assessed revision: `2c9ff0f1cc2868522dba72710fdaec15ff1df41e`

| Dimension | Assessment | Rationale |
|---|---|---|
| Change confidence | 9.5/10 | ↑ Only the flag help text and its generated `d...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10755)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubectl#1918: `kubectl get --sort-by` panics when sorting by a non-scalar field

**What happened**:
Running `kubectl get --sort-by` with a non-scalar field (e.g. `.status`) causes kubectl to panic and dump a stack trace instead of returning a descriptive error.

**The command I ran:** `kubectl get pods -A -o wide --sort-by .status`

<details>
<summary>Full stack trace:</summary>...

🔗 [Link](https://github.com/kubernetes/kubectl/issues/1918)

**Metadata:**
- Created: 2026-12-01
- Comments: 1
- State: open

### kubernetes/website#59905: etcd backup: "Verify the snapshot" runs etcdutl snapshot status, which does not check the SHA-256 checksum

**This is a Bug Report**

**Problem:**

Under "Verify the snapshot:", the "Built-in snapshot" section runs `etcdutl --write-out=table snapshot status snapshot.db` and calls it "the usage of the `etcdutl` tool for verifying a snapshot". The `etcdctl` tab says the same about `etcdctl snapshot status`....

🔗 [Link](https://github.com/kubernetes/website/issues/59905)

**Metadata:**
- Created: 2026-12-01
- Comments: 1
- State: open

### kubernetes/website#59863: [zh-cn]sync quickstart

content/zh-cn/docs/contribute/generate-ref-docs/quickstart.md

🔗 [Link](https://github.com/kubernetes/website/pull/59863)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#59861: [zh] sync safely-drain-node configure-projected-volume-storage declarative-config

🔗 [Link](https://github.com/kubernetes/website/pull/59861)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/release#4654: Read the Kubernetes commit of a stage from its first step

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it:

For SLSA build level 3 (#4610), the signing build needs the Kubernetes commit a stage built from the build record, where the stage can't change it. Without a Cloud Build GitHub connection (kubernetes/org#6859), K...

🔗 [Link](https://github.com/kubernetes/release/pull/4654)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/release#4652: Sign mock stages and releases as the mock staging signer

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it:

Mock stages may build forks, so their images, stage provenance and release files are now signed as `krel-staging-mock` instead of `krel-staging`, which the image promoter and the level 1 provenance check trust. P...

🔗 [Link](https://github.com/kubernetes/release/pull/4652)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38376: Change the trigger time of ci-kubernetes-unit-ppc64le and ci-kubernetes-integration-ppc64le-master

To avoid Job Erroring out https://prow.k8s.io/?state=error&cluster=k8s-infra-ppc64le-prow-build

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38376)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/node-problem-detector#1398: make lint fails on master: staticcheck QF1008 in the apiserver-monitor test

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

make lint fails on master: staticcheck QF1008 in the apiserver-monitor test

#### Which issue(s) this PR fixes:

was introduced in #1387

#### Special notes for your reviewer:

Some AI was used

#### Does this PR...

🔗 [Link](https://github.com/kubernetes/node-problem-detector/pull/1398)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### envoyproxy/gateway#10742: egctl translate panics when a Service backend reference omits its port

## Description

In Envoy Gateway v1.9.4 and v1.10.0, `egctl x translate` can panic when `--add-missing-resources` is enabled and an HTTPRoute references a Service that is absent but omits the backend port. In `internal/gatewayapi/resource/load.go`, `addMissingServices` checks the reference kind and ...

🔗 [Link](https://github.com/envoyproxy/gateway/issues/10742)

**Metadata:**
- Created: 2026-11-30
- Comments: 0
- State: open


---

*This content was automatically collected on 2026-12-01 14:13:25*
