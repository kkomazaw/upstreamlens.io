---
title: "Upstream Github - 2026-12-07"
description: "CNCF upstream activity from github"
pubDate: 2026-12-07
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "sig/cli", "needs-triage", "sig/api-machinery", "sig/node", "triage/accepted", "wg/node-lifecycle", "wg/device-management", "pr", "area/kubectl", "release-note", "size/L", "cncf-cla: yes", "needs-ok-to-test", "needs-priority", "size/M", "size/XS", "release-note-none", "approved", "sig/instrumentation", "kind/failing-test", "area/code-organization", "do-not-merge/hold", "do-not-merge/needs-kind", "area/test", "sig/scheduling", "sig/testing", "wg/workload-aware-scheduling", "kind/cleanup", "kind/flake", "sig/apps", "help wanted", "area/build-release", "area/testing", "minikube", "size/S", "do-not-merge/work-in-progress", "release", "autoscaler", "area/vertical-pod-autoscaler", "kind/feature", "ok-to-test", "kind/dependency", "lgtm", "area/provider/gcp", "kops", "sig/cluster-lifecycle", "area/jobs", "area/config", "test-infra", "size/XXL", "sig/k8s-infra", "registry.k8s.io", "containerd", "kind/test", "kind/resource-leak"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/autoscaler#10800: VPA: account for CPU and memory that pods get from DRA claims (KEP-5517)

<!--
Thanks for taking the time to raise a feature request! Please answer these questions as best you can before submitting.
-->

**Which component are you using?**:

/area vertical-pod-autoscaler

**Is your feature request designed to solve a problem? If so describe the problem this feature should ...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10800)

**Metadata:**
- Created: 2026-12-07
- Comments: 2
- State: open

### containerd/containerd#14724: proposal: Add integration/chaos tests for CRI

Hi, community, 

I would like to propose new test package `integration/chaos` that runs concurrent CRI pod workloads while randomly injecting faults (cgroup freeze/throttle/kill and shim/CNI failpoints). 

Over the past few years, I've learned a lot from the etcd community about using fault injectio...

🔗 [Link](https://github.com/containerd/containerd/issues/14724)

**Metadata:**
- Created: 2026-12-06
- Comments: 0
- State: open

## Updates

### kubernetes/kubernetes#144720: kubectl diff: concurrent map writes crash when using --prune with --concurrency > 1

### What happened?

Running `kubectl diff` with both `--prune` and `--concurrency > 1` across multiple manifest files causes unsynchronized concurrent writes to Go maps inside `tracker.MarkVisited`, resulting in a data race and an unrecoverable `fatal error: concurrent map writes` crash.

In `stagin...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144720)

**Metadata:**
- Created: 2026-12-07
- Comments: 1
- State: open

### kubernetes/kubernetes#144718: client-go/rest: CopyConfig aliases ExecProvider, causing Config.String() to corrupt ExecProvider.Config in place and concurrent CopyConfig to data race

### What happened?

In `staging/src/k8s.io/client-go/rest/config.go`, `CopyConfig` shallow-copies `ExecProvider` (line 698) and then assigns `c.ExecProvider.Config = config.ExecProvider.Config.DeepCopyObject()` (lines 724–726). Because `c.ExecProvider` points to the same `*clientcmdapi.ExecConfig` a...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144718)

**Metadata:**
- Created: 2026-12-07
- Comments: 2
- State: open

### kubernetes/kubernetes#144716: Memory Manager fails to start after a downgrade from v1.37 or after disabling PodLevelResourceManagers

### What happened?

With `PodLevelResourceManagers` enabled on v1.37, the static Memory Manager allocates a pod with pod-level resources in `AllocatePod`. It adds the total memory of the pod to the machine state once ([policy_static.go#L396-L399](https://github.com/kubernetes/kubernetes/blob/df21f90...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144716)

**Metadata:**
- Created: 2026-12-06
- Comments: 1
- State: open

### kubernetes/kubernetes#144715: EvictionRequest controller can overwrite an existing Eviction’s owner during concurrent creation

### What happened?

Two EvictionRequests target the same Pod. Worker A creates an Eviction. Before the informer sees it, worker B chooses the same name and applies its own owner reference and requester label. If request B is deleted before metadata reconciliation, the Eviction can be garbage-collect...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144715)

**Metadata:**
- Created: 2026-12-06
- Comments: 1
- State: open

### kubernetes/kubernetes#144711: DRA kubelet: a new pod gets the old devices of a ResourceClaim that was reallocated after a force delete

### What happened?

A pod `p1` used the ResourceClaim `shared-gpu`, which was allocated `gpu-0`. I force-deleted `p1`. While kubelet was still stopping `p1`, the resourceclaim controller saw that the pod object was gone, removed `p1` from `status.reservedFor`, and cleared the allocation. A new pod `...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144711)

**Metadata:**
- Created: 2026-12-06
- Comments: 2
- State: open

### kubernetes/kubernetes#144709: client-go/jsonpath: reusing a parsed range template fails on the second execution

### What happened?

Calling `Execute` twice on the same parsed JSONPath instance fails on the second call with `not in range, nothing to end`. Both inputs are nonempty and produce the expected output when evaluated with fresh instances.

### What did you expect to happen?

Each call should evaluate ...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144709)

**Metadata:**
- Created: 2026-12-06
- Comments: 2
- State: open

### kubernetes/kubernetes#144705: Foreground deletion removes the owner while a dependent with blockOwnerDeletion=true still exists (dependent watch lag)

### What happened?

With `propagationPolicy: Foreground`, the garbage collector removed the owner (and its `foregroundDeletion` finalizer) while a live dependent still had an ownerReference to it with `blockOwnerDeletion: true`. This happens when the garbage collector's watch for the dependent's res...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144705)

**Metadata:**
- Created: 2026-12-06
- Comments: 1
- State: open

### kubernetes/kubernetes#144721: kubectl/diff: synchronize tracker.MarkVisited for concurrent diffing

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

When `kubectl diff` runs with both `--prune` and `--concurrency > 1` across multiple manifest files, `resource.Builder.VisitorConcurrency` wraps the file visitors in `ConcurrentVisitorList` (`staging/src/k8s...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144721)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144719: client-go/rest: deep-copy ExecProvider in CopyConfig

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`CopyConfig` in `staging/src/k8s.io/client-go/rest/config.go` previously shallow-copied `ExecProvider` and then reassigned `c.ExecProvider.Config = config.ExecProvider.Config.DeepCopyObject()`, mutating the caller's ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144719)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144717: kube-aggregator: accept both otelhttp client span names in TestTracerProvider

#### What type of PR is this?

/kind failing-test
/sig api-machinery
/sig instrumentation
/area code-organization

#### What this PR does / why we need it:

[ci-kubernetes-unit-dependencies](https://testgrid.k8s.io/sig-arch-code-organization#unit-master-dependencies) runs the unit tests with the new...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144717)

**Metadata:**
- Created: 2026-12-06
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144712: fix(remotecommand): close stream readers on deadline error

Fixes #142673. The WebSocket deadline error path now closes all stream readers to prevent goroutine leaks. `go test ./tools/remotecommand/ -run 'TestWebSocketClient_' -count=1 -v` passed.

Special notes for your reviewer:
This change was drafted with assistance from Codex, an AI coding agent. I revi...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144712)

**Metadata:**
- Created: 2026-12-06
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144710: client-go/jsonpath: preserve parsed templates across range evaluations

#### What type of PR is this?

/kind bug
/sig api-machinery
/sig cli

#### What this PR does / why we need it:

Evaluating a `range` overwrites the parsed JSONPath template's root node list. Reusing that instance can then fail with `not in range, nothing to end` even when both inputs are valid.

Kee...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144710)

**Metadata:**
- Created: 2026-12-06
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144706: gangscheduling: fix readiness counts in a CompositePodGroup cycle

#### What type of PR is this?

/kind bug
/sig scheduling
/wg workload-aware-scheduling

#### What this PR does / why we need it:

In a cycle of CompositePodGroup parent references, `propagateReadinessDelta` returned when it came back to a group it had already changed, without applying the delta to t...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144706)

**Metadata:**
- Created: 2026-12-06
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144704: kubectl get: copy less when printing non-table output

#### What type of PR is this?

/kind cleanup
/sig cli

#### What this PR does / why we need it:

`kubectl get` with `-o json`, `yaml`, `kyaml`, `name`, jsonpath or templates copies every object at least twice before printing:

- `printGeneric` marshals the items into a `v1.List` and decodes it back ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144704)

**Metadata:**
- Created: 2026-12-06
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144703: resourcequota: confirm downward usage updates during periodic resync

#### What type of PR is this?

/kind bug
/kind flake

#### What this PR does / why we need it:

In both linked CI failures for `ReplicationController should surface a failure condition on a common issue like exceeded quota`, `kube-apiserver` quota admission bumps `Status.Used` to `2` and reje...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144703)

**Metadata:**
- Created: 2026-12-06
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24207: ci: Make automated containerd, runc, and crun updates ISO-only

## Problem

The [`containerd`](https://github.com/kubernetes/minikube/blob/25bc3be00ea4ecf2e8a7bd2c5645c20456bff411/.github/workflows/update-containerd-version.yml#L39-L77), [`runc`](https://github.com/kubernetes/minikube/blob/25bc3be00ea4ecf2e8a7bd2c5645c20456bff411/.github/workflows/update-runc-ve...

🔗 [Link](https://github.com/kubernetes/minikube/issues/24207)

**Metadata:**
- Created: 2026-12-07
- Comments: 11
- State: open

### kubernetes/minikube#24206: ci: Make automated Docker updates ISO-only

The Docker updater changes only the Buildroot package versions and checksums under deploy/iso. kicbase installs unpinned Docker packages from Docker’s Debian APT repository and does not use the ISO version settings. The Kicbase/ISO prefix therefore misstates the scope of these PRs, and the ok-to-bui...

🔗 [Link](https://github.com/kubernetes/minikube/pull/24206)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24204: kicbase: Separate workflow privileges and prepare for reusable build actions

**Work in progress:** This PR establishes the five-job workflow and separates job permissions. More changes are needed to match the design, including extracting shared composite actions, fetching the approved commit without credentials, and moving package-list generation out of the job that writes t...

🔗 [Link](https://github.com/kubernetes/minikube/pull/24204)

**Metadata:**
- Created: 2026-12-06
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/autoscaler: vertical-pod-autoscaler-chart-0.18.0

Automatically adjust resources for your workloads

🔗 [Link](https://github.com/kubernetes/autoscaler/releases/tag/vertical-pod-autoscaler-chart-0.18.0)

**Metadata:**
- Version: vertical-pod-autoscaler-chart-0.18.0
- Published: 2026-12-06
- Prerelease: No

### kubernetes/autoscaler#10806: [VPA] Bump module golang.org/x/crypto to v0.60.0 (vpa-release-1.7)

This PR contains the following updates:

| Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) |
|---|---|---|---|
| [golang.org/x/crypto](https://pkg.go.dev/golang.org/x/crypto) | [`v0.59.0` → `v0.60.0`](https://cs....

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10806)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10805: [VPA] Bump module github.com/moby/sys/mountinfo to v0.7.4 (vpa-release-1.7)

This PR contains the following updates:

| Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) |
|---|---|---|---|
| [github.com/moby/sys/mountinfo](https://redirect.github.com/moby/sys) | `v0.7.3` → `v0.7.4` | ![age...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10805)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10804: [VPA] Bump module golang.org/x/crypto to v0.60.0 (vpa-release-1.8)

This PR contains the following updates:

| Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) |
|---|---|---|---|
| [golang.org/x/crypto](https://pkg.go.dev/golang.org/x/crypto) | [`v0.59.0` → `v0.60.0`](https://cs....

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10804)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10803: [VPA] Bump go deps (vpa-release-1.8) (patch)

This PR contains the following updates:

| Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) |
|---|---|---|---|
| [github.com/go-openapi/swag](https://redirect.github.com/go-openapi/swag) | `v0.29.2` → `v0.29.3` |...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10803)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10802: [VPA] Bump go deps (master)

> [!NOTE]
> This PR body was truncated due to platform limits.

This PR contains the following updates:

| Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) | Type | Update |
|---|---|---|---|---|---|
| [github.com...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10802)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10801: [VPA] Bump go tools (master)

This PR contains the following updates:

| Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) | Type | Update |
|---|---|---|---|---|---|
| [github.com/go-openapi/swag](https://redirect.github.com/go-openapi/swag) |...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10801)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kops#19127: feat(gce): track all cluster regions on GCECloud and GetZones

BuildCloud previously overwrote region with the last GCE subnet and GetZones filtered zones strictly to cloud.Region(), which hides MIGs in secondary regions from GetCloudGroups, validate, and rolling-update.

Keep the first subnet's region as the primary (control-plane) Region(), expose Regions() a...

🔗 [Link](https://github.com/kubernetes/kops/pull/19127)

**Metadata:**
- Created: 2026-12-06
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38406: kubeadm: drop 1.34 test jobs, add 1.38

See https://github.com/kubernetes/kubeadm/pull/3345

xref https://github.com/kubernetes/kubeadm/issues/3329

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38406)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/registry.k8s.io#342: Improve archeio hot-path performance and reduce allocations

### Summary

Optimize `archeio` request handling, IP/CIDR lookup, existence caching, and analytics logging, and bump Go to `1.26.11`.

### Changes

- **`pkg/net/cidrs` & `pkg/net/cloudcidrs`**: Replace the pointer-heavy binary trie with a pointer-free 12-bit IPv4 / 8-bit IPv6 root table and 64-byte ...

🔗 [Link](https://github.com/kubernetes/registry.k8s.io/pull/342)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: Yes


---

*This content was automatically collected on 2026-12-07 06:07:29*
