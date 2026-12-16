---
title: "Upstream Github - 2026-12-16"
description: "CNCF upstream activity from github"
pubDate: 2026-12-16
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "sig/apps", "needs-triage", "sig/node", "sig/api-machinery", "priority/important-soon", "pr", "area/test", "sig/scheduling", "size/L", "kind/feature", "release-note-none", "cncf-cla: yes", "sig/testing", "needs-ok-to-test", "needs-priority", "wg/workload-aware-scheduling", "release-note", "size/XL", "sig/windows", "kind/failing-test", "sig/architecture", "area/dependency", "kind/dependency", "priority/backlog", "area/kubelet", "size/S", "kind/cleanup", "size/M", "sig/cluster-lifecycle", "size/XS", "area/kubeadm", "area/apiserver", "approved", "do-not-merge/release-note-label-needed", "kind/flake", "sig/instrumentation", "lgtm", "sig/auth", "do-not-merge/cherry-pick-not-approved", "triage/accepted", "help wanted", "mode/none-paravirtual", "cloud-provider-vsphere", "ok-to-test", "language/en", "website", "size/XXL", "sig/docs", "language/zh", "area/blog", "area/localization", "area/cluster-autoscaler", "area/provider/azure", "autoscaler", "area/vertical-pod-autoscaler", "area/jobs", "area/config", "test-infra", "do-not-merge/hold", "sig/release", "kind/documentation", "area/release-eng", "sig-release", "node-problem-detector", "prometheus", "release", "client_python", "cncf", "kind/initiative", "needs-group", "toc"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#144965: Automated cherry pick of #144959: KEP-6060: improve json decode for webhook submission

Cherry pick of #144959 on release-1.38.

#144959: KEP-6060: improve json decode for webhook submission

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind bug

...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144965)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10898: E2E: inherit role assignment for Azure E2E

#### What type of PR is this?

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
/kind regression
-->

/ki...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10898)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10895: Bump sigs cluster autoscaler to b9187968decb 

#### What type of PR is this?
/kind dependency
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
/kind reg...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10895)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

## Updates

### kubernetes/kubernetes#144987: StatefulSet PVCs are deleted although persistentVolumeClaimRetentionPolicy says to retain them

### What happened?

After changing `persistentVolumeClaimRetentionPolicy.whenDeleted` from `Delete` to `Retain`, deleting the StatefulSet can still delete its PVCs.

The controller implements the policy with ownerRefs on the PVCs, but only updates them while processing a Pod (`processReplica` and `p...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144987)

**Metadata:**
- Created: 2026-12-16
- Comments: 1
- State: open

### kubernetes/kubernetes#144972: kubelet rewrites `actuated_pods_state` checkpoint 3x per pod start in v1.38

/kind bug
/sig node

### What happened?

On v1.38 with default gates (master `b63bb470`), kubelet rewrites `/var/lib/kubelet/actuated_pods_state` 3 times per single-container pod start (2 + K for K containers) and 2 times per memory-limit resize, up from 1 each in v1.37.4. The checkpoint files are a...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144972)

**Metadata:**
- Created: 2026-12-16
- Comments: 5
- State: open

### kubernetes/kubernetes#144971: [FG:ConsistentGetFromCache] Consistent GETs from the watch cache wait up to 100ms after unrelated writes, delaying kubelet pod status updates

/kind bug
/sig api-machinery
/sig node

### What happened?

On v1.38 with default gates, pods created less than 100ms apart can wait up to about 100ms for kubelet's first status update, and their Running status arrives later. Kubelet syncs statuses one pod at a time, so each stalled read also delays...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144971)

**Metadata:**
- Created: 2026-12-16
- Comments: 2
- State: open

### kubernetes/kubernetes#144970: DynamicNodeLocalEphemeralVolumes adds ~1s when pods are deleted right after Running

/kind bug
/sig node
/priority important-soon

### What happened?

Enabling the alpha `DynamicNodeLocalEphemeralVolumes` feature gate ([#143709](https://github.com/kubernetes/kubernetes/pull/143709), off by default) adds about 1s to deletion latency when standard pods (with no user volumes) are **del...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144970)

**Metadata:**
- Created: 2026-12-16
- Comments: 2
- State: open

### kubernetes/kubernetes#144989: Add GangPreemptionManySmallVictims benchmark to scheduler_perf

#### What type of PR is this?

/kind feature
/sig scheduling
/wg workload-aware-scheduling

#### What this PR does / why we need it:

This PR adds a new workload-aware preemption benchmark scenario, `GangPreemptionManySmallVictims`, to `test/integration/scheduler_perf/workload_preemption/performance...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144989)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144988: statefulset: release retained PVCs that have no ready Pod

#### What type of PR is this?

/kind bug
/sig apps

#### What this PR does / why we need it:

The StatefulSet controller implements `persistentVolumeClaimRetentionPolicy` with ownerRefs on the PVCs, but only updated them while processing a Pod. After changing `whenDeleted` from `Delete` to `Retain`,...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144988)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144986: e2e/windows: fix kubectl exec args and panic in GMSA SMB test

#### What type of PR is this?

/kind failing-test
/kind bug
/sig windows
/area test
/priority important-soon

#### What this PR does / why we need it:

Fixes the 100% (14/14) panic in `[sig-windows] [Feature:Windows] GMSA Full GMSA support can read and write file to remote SMB folder [Seri...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144986)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144985: Bump golangci-lint to v2.16.0

#### What type of PR is this?

/kind dependency

#### What this PR does / why we need it:

This bumps golangci-lint to v2.16.0. This doesn't require any changes to the linting configuration and doesn't identify any new deficiencies.

#### Which issue(s) this PR is related to:

N/A

#### Special note...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144985)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144984: kubelet(windows): populate FsInfo.Device in GetDirFsInfo

#### What type of PR is this?

/kind bug
/sig windows
/sig node
/area kubelet
/priority backlog

#### What this PR does / why we need it:

Populates `cadvisorapi.FsInfo.Device` in `StatsClient.GetDirFsInfo` (`pkg/kubelet/winstats/winstats.go`) using `windows.GetVolumePathName` + `windows.G...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144984)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144983: client-go/reflector: reuse WatchList initialization snapshot

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144983)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144982: kubelet(windows): fix multi-NUMA CPU topology mapping in winstats

#### What type of PR is this?

/kind bug
/sig windows
/sig node
/area kubelet
/priority backlog

#### What this PR does / why we need it:

Fixes multi-NUMA Windows CPU topology discovery in `pkg/kubelet/winstats/cpu_topology.go`:

1. **Use processor IDs instead of slice indices when assi...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144982)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144980: kubeadm: raise the API client burst to 20

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Raises the burst of kubeadm's API client from the client-go default of 10 to 20. The QPS limit is unchanged.

kubeadm builds all its API clients in `ToClientSet`. In the last phases of `kubeadm init` (upload-conf...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144980)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144979: kubelet: avoid reporting default cgroup v2 cpu.weight as 2537m CPU

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

On cgroup v2 nodes, a pod cgroup left at the kernel default `cpu.weight=100` (for example after a transient `cgroup manager.Set` failure at boot or for a pod without a CPU request) reads back via `GetPodCgroupConfig(...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144979)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144978: Bump crictl to v1.38.0

#### What type of PR is this?

/kind dependency

#### What this PR does / why we need it:

Bump crictl (cri-tools) from v1.37.0 to v1.38.0, updating the version and SHA512 checksums.

#### Which issue(s) this PR is related to:

N/A

#### Special notes for your reviewer:

Release: https://github.com/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144978)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144977: kubelet(windows): pass NUMA topology and prune allocated devices in containerManager

#### What type of PR is this?

/kind bug
/sig windows
/sig node
/area kubelet

#### What this PR does / why we need it:

Fixes two Windows `containerManagerImpl` device-manager parity gaps in `pkg/kubelet/cm/container_manager_windows.go` (matching `container_manager_linux.go`):

1. **Pass...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144977)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144976: apiserver/admission/cel: lazily initialize compiler environments per option set

#### What type of PR is this?
/kind cleanup
/sig api-machinery

#### What this PR does / why we need it:
`NewCompiler` in `staging/src/k8s.io/apiserver/pkg/admission/plugin/cel/compile.go` previously called `mustBuildEnvs`, eagerly cloning all 8 `OptionalVariableDeclarations` (`HasParams × HasAuthor...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144976)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144975: apiserver/cel: fast-path Unescape when no double underscore is present

#### What type of PR is this?
/kind cleanup
/sig api-machinery

#### What this PR does / why we need it:
`apiserver/pkg/cel.Unescape` is called on every object property lookup in `unstructuredMap.Find` during CRD CEL validation. Currently it unconditionally runs `unexpandMatcher.ReplaceAllStringFunc...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144975)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144974: Add scheme in-use detection registration support

#### What type of PR is this?

/kind feature

This is part of a series of PRs to add in-use detection:

- Register functions to scheme
- Automatic wire in-use detection to DV
- Generate in-use detection functions

A feature gate is considered in-use when any of the fields marked with `+k8s:featureGa...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144974)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144973: fake dynamic client: apply on unstructured objects fails looking up struct fields

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it

Fixes #133549.

Failing input: a fake dynamic client seeded with an unstructured object

```json
{"apiVersion":"testgroup/testversion","kind":"TestKind","metadata":{"name":"testname","namespace":"testns","labels":{"ap...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144973)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144969: kubelet/stats: guard nil network interfaces in CRI pod sandbox stats

#### What type of PR is this?

/kind bug
/kind failing-test
/sig node
/area kubelet

#### What this PR does / why we need it:

When `PodAndContainerStatsFromCRI` is enabled, kubelet panics with a nil pointer dereference if a runtime returns `PodSandboxStats` with a non-nil `Network` message and a ni...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144969)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144967: test/e2e: increase CPU limits in pod resize tests to avoid exec throt…

#### What type of PR is this?

/kind flake
/sig node

#### What this PR does / why we need it:

The 63 `[Feature:InPlacePodVerticalScaling]` test containers currently use `15m`–`35m` CPU limits, which heavily CFS-throttle every `kubectl exec` cgroup check (2.8–4.3s median vs ~0.15–0.3s at `200m`).

...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144967)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144966: Add TLS connection state metrics for apiserver and client-go

Record negotiated TLS version, curve ID, and cipher suite via tls.Config.VerifyConnection in two new ALPHA counters: apiserver_tls_connection_state_total and rest_client_transport_tls_connection_state_total.

#### What type of PR is this?

/kind feature
/sig api-machinery
/sig instrumentation

#### ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144966)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144963: Fix node authorizer refcounting

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144963)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/cloud-provider-vsphere#1972: Node is deleted after CPI restart while its VM is inaccessible

### What happened?
When the NFS datastore backing a control-plane VM is unmounted, the VM becomes inaccessible to CPI. If CPI is restarted while the VM is inaccessible, CPI logs `NOT CACHED`, followed by `deleting node since it is no longer present in cloud provider`. The Node is deleted. After the ...

🔗 [Link](https://github.com/kubernetes/cloud-provider-vsphere/issues/1972)

**Metadata:**
- Created: 2026-12-16
- Comments: 0
- State: open

### kubernetes/cloud-provider-vsphere#1971: :seedling: (chore): Bump golang.org/x/crypto from 0.60.0 to 0.61.0 in /test/e2e

Bumps [golang.org/x/crypto](https://github.com/golang/crypto) from 0.60.0 to 0.61.0.
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/golang/crypto/commit/f33c338f61b1cad377791ecdce4b6579c668a2cc"><code>f33c338</code></a> go.mod: update golang.org/x dependencies</li>
<li>See...

🔗 [Link](https://github.com/kubernetes/cloud-provider-vsphere/pull/1971)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#61121: Eight feature gate pages link to anchors that no longer exist

**This is a Bug Report**

**Problem:**

Eight feature gate pages link to anchors that no longer exist, so the links land at the top of the target page instead of the relevant section.

| Feature gate | Broken link | Section now |
|---|---|---|
| AdvancedAuditing | `/docs/tasks/debug/debug-cluster/au...

🔗 [Link](https://github.com/kubernetes/website/issues/61121)

**Metadata:**
- Created: 2026-12-16
- Comments: 1
- State: open

### kubernetes/website#61120: Kubernetes documentation search returns 403 Forbidden due to Netlify WAF false positive (Rule 932250)

**Problem:**

The Kubernetes documentation search returns HTTP 403 Forbidden for certain legitimate search queries.

**Steps to Reproduce:**

1. Navigate to https://kubernetes.io/
2. Search for `env variables from secrets` or `env valueFrom`.
3. Observe the HTTP 403 Forbidden response.

Single-keywo...

🔗 [Link](https://github.com/kubernetes/website/issues/61120)

**Metadata:**
- Created: 2026-12-16
- Comments: 1
- State: open

### kubernetes/website#61119: [zh-cn] Add blog: Kubernetes v1.38 Workload-Aware Scheduling


### Description

translate https://github.com/kubernetes/website/pull/58179/ into Chinese

### Issue


Closes: None

🔗 [Link](https://github.com/kubernetes/website/pull/61119)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10897: VPA: cap CPU startup boost at the container LimitRange maximum

#### What type of PR is this?

/kind bug
/area vertical-pod-autoscaler

#### What this PR does / why we need it:

The CPU startup boost is applied after the recommendation has been capped to the container LimitRange, and the boosted values were never checked against it again. A boost could therefore...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10897)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10896: dependabot(deps): bump github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/compute/armcompute/v9 from 9.0.0 to 9.0.1 in /cluster-autoscaler

Bumps [github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/compute/armcompute/v9](https://github.com/Azure/azure-sdk-for-go) from 9.0.0 to 9.0.1.
<details>
<summary>Release notes</summary>
<p><em>Sourced from <a href="https://github.com/Azure/azure-sdk-for-go/releases">github.com/Azure/azure-sdk-f...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10896)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38471: kueue-addons: run verify with docker-in-docker

Run `pull-kueue-addons-verify-main` in kubekins-e2e with docker-in-docker, using the same image and setup as `pull-kueue-verify-main`. kueue-addons is moving shell-lint (shellcheck in docker) and the release script tests (Python venv) from kueue into `make verify`, and neither works in golang:1.27.
...

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38471)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38468: azure: drop ASO auth CRDs in CA tests

The cluster-autoscaler Azure e2e jobs no longer create role assignments through Azure Service Operator (ASO), so they no longer need ASO's `authorization.azure.com` CRDs.

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38468)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38462: releng: release-1.38 Code Thaw and milestone applier for 1.39

The Kubernetes v1.38 Code Thaw is scheduled for Wednesday 16th December 2026.

/hold

The hold should ONLY be cancelled by the Release Team Leads when the v1.38 Release Team is ready to lift the code freeze

/sig release
cc: @sreeram-venkitesh
/cc @kubernetes/release-team-leads
/cc @kubernetes/relea...

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38462)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/sig-release#3159: Cut v1.38.0 release

## Scheduled to happen: Wednesday 16th December 2026

_Note for v1.x.0 releases: Having this issue in open state will stop the
periodic run of [`krel fast-forward`](https://testgrid.k8s.io/sig-release-releng-blocking#git-repo-kubernetes-fast-forward)
to avoid conflicts with releases running in paral...

🔗 [Link](https://github.com/kubernetes/sig-release/issues/3159)

**Metadata:**
- Created: 2026-12-16
- Comments: 1
- State: open

### kubernetes/node-problem-detector#1417: Add ArpCacheOverflow kernel monitor rule

#### What type of PR is this?
/kind feature

#### What this PR does / why we need it:
Adds a temporary `ArpCacheOverflow` kernel-monitor rule to `config/kernel-monitor.json` and `config/kernel-monitor-filelog.json` matching Linux kernel IPv4 neighbor cache exhaustion logs (`neighbour: arp_cache: nei...

🔗 [Link](https://github.com/kubernetes/node-problem-detector/pull/1417)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### prometheus/client_python: v0.27.0

## 0.27.0 / 2026-12-15

- [CHANGE] Python: Drop support for Python 3.9. The minimum supported version is now 3.10. #1246
- [CHANGE] Labels: Reject duplicate label names when a metric is created. They used to collapse into one label and export clashing series. #1217
- [CHANGE] Labels: Reject an empty label name under UTF-8 validation. It produced output such as `{="v"}` that scrapers reject. #1239
- [CHANGE] Histogram: Reject NaN and repeated bucket bounds. Bounds must now be strictly increa...

🔗 [Link](https://github.com/prometheus/client_python/releases/tag/v0.27.0)

**Metadata:**
- Version: v0.27.0
- Published: 2026-12-15
- Prerelease: No

### cncf/toc#2414: [Initiative]: RISC-V support

### Name

RISC-V Support in the CNCF Ecosystem

### Short description

Comprehensively research and map the current support status and key technical challenges of the RISC-V across core CNCF ecosystem, publish a whitepaper, and provide an actionable roadmap for further RISC-V support.hnical whitepap...

🔗 [Link](https://github.com/cncf/toc/issues/2414)

**Metadata:**
- Created: 2026-12-16
- Comments: 0
- State: open


---

*This content was automatically collected on 2026-12-16 10:59:35*
