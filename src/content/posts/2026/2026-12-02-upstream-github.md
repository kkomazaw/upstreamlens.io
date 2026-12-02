---
title: "Upstream Github - 2026-12-02"
description: "CNCF upstream activity from github"
pubDate: 2026-12-02
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "sig/node", "needs-triage", "kind/flake", "help wanted", "priority/important-longterm", "triage/accepted", "kind/feature", "sig/instrumentation", "sig/scalability", "pr", "kind/cleanup", "size/XL", "release-note-none", "cncf-cla: yes", "do-not-merge/work-in-progress", "needs-priority", "do-not-merge/needs-sig", "area/kubectl", "size/XS", "sig/cli", "needs-ok-to-test", "do-not-merge/release-note-label-needed", "do-not-merge/needs-kind", "area/test", "sig/scheduling", "size/XXL", "approved", "sig/testing", "wg/device-management", "sig/network", "area/kubelet", "area/kube-proxy", "area/apiserver", "area/cloudprovider", "sig/storage", "sig/api-machinery", "sig/cluster-lifecycle", "sig/auth", "sig/architecture", "do-not-merge/cherry-pick-not-approved", "do-not-merge/hold", "area/code-generation", "sig/cloud-provider", "area/dependency", "kind/dependency", "size/M", "release-note", "size/L", "lgtm", "size/S", "ok-to-test", "cncf-cla: no", "sig/apps", "kube-state-metrics", "website", "language/en", "node-problem-detector", "area/vertical-pod-autoscaler", "autoscaler", "area/cluster-autoscaler", "kind/api-change", "prometheus", "component/tsdb", "envoyproxy", "release", "go-control-plane", "containerd", "overlaybd", "cncf", "review/tech", "needs-group", "kind/review", "toc", "prow-github-actions", "landscape2"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#144624: kubectl: Avoid nil Pod SecurityContext panic in debug warnings

## Summary
- Guard `displayWarning` against a nil `pod.Spec.SecurityContext` before reading `RunAsUser`.
- Add a regression test for a locally supplied Pod manifest without `spec.securityContext`.

Fixes [kubernetes/kubectl#1915](https://github.com/kubernetes/kubectl/issues/1915).

## Validation
- C...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144624)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/website#59966: KEP-6268: Document WatchCacheStallResume feature gate

### Description

Documents the `WatchCacheStallResume` feature gate (KEP-6268) for Kubernetes v1.38 as Beta (enabled by default), replacing draft PR #58469.

- Documents the `WatchCacheStallResume` feature gate stage (`beta`, `defaultValue: true`, `fromVersion: "1.38"`).
- Clarifies that this is a s...

🔗 [Link](https://github.com/kubernetes/website/pull/59966)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10779: cluster-autoscaler/apis: require podTemplateRef or scalableRef in CapacityBuffer CRD

#### What type of PR is this?
/kind bug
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
/kind failing-te...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10779)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### envoyproxy/go-control-plane: v0.15.0

## Highlights

### Breaking changes

- The stream callbacks now take a `context.Context` as their first parameter. This change affects `OnStreamRequest`, `OnStreamClosed`, `OnStreamDeltaRequest`, `OnStreamDeltaResponse`, and `OnDeltaStreamClosed`. If your code implements the `server.Callbacks`, `sotw.Callbacks`, or `delta.Callbacks` interface, add the parameter. (#1587)
- `LinearCache.SetResources` now returns an `error`. If you call `LinearCache.SetResources`, handle the returned error. (#1466)...

🔗 [Link](https://github.com/envoyproxy/go-control-plane/releases/tag/v0.15.0)

**Metadata:**
- Version: v0.15.0
- Published: 2026-12-02
- Prerelease: No

### cncf/toc#2384: [Tech Review]: Cadence General Tech Review for Incubation Application

### Project name

Cadence

### Project link

https://github.com/cadence-workflow/cadence

### Due diligence link

_No response_

### Project contact information

list of emails, GitHub, or slack handles etc that the reviewers can reach out to

Email: enderd@uber.com
GitHub: @demirkayaender
CNCF Slac...

🔗 [Link](https://github.com/cncf/toc/issues/2384)

**Metadata:**
- Created: 2026-12-02
- Comments: 0
- State: open

### cncf/landscape2: 1.2.0 - 2026-12-02

## Release Notes

### Added

- Stats generation time (`generated_at`) in the stats dataset, used as the anchor of the landscape-wide charts
- Warnings for unknown keys in the data, settings, guide and games files (the files are still accepted): `build` logs them, and `validate` prints them, along with any other warning found, to stderr as `warning: <message>`
- Per-item warnings for item `second_path` entries that are malformed (ignored) or reference unknown categories or subcategories (kept)
- ...

🔗 [Link](https://github.com/cncf/landscape2/releases/tag/v1.2.0)

**Metadata:**
- Version: v1.2.0
- Published: 2026-12-02
- Prerelease: No

## Updates

### kubernetes/kubernetes#144623: Kubelet image GC aborts when a listed container is removed before ContainerStatus

### What happened?

On a K3s node, kubelet intermittently aborted both an image garbage collection pass and an image monitoring pass after a completed CronJob container was removed. In one incident, containerd logged a successful removal, then returned gRPC `NotFound` for two `ContainerStatus` calls...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144623)

**Metadata:**
- Created: 2026-12-02
- Comments: 2
- State: open

### kubernetes/kubernetes#144622: [Flaking Test] [sig-node] [Feature:CriProxy] specs fail when they run right after "should handle streaming timeout" or "Cgroup Driver From CRI ... CRI is outdated"

### Which jobs are flaking?

- `ci-kubernetes-node-e2e-cri-proxy-all-alpha-serial` ([node-kubelet-cri-proxy-all-alpha](https://testgrid.k8s.io/sig-node-kubelet#node-kubelet-cri-proxy-all-alpha)): 5 of the last 15 runs failed
- `ci-kubernetes-node-e2e-cri-proxy-serial` ([node-kubelet-cri-proxy](https...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144622)

**Metadata:**
- Created: 2026-12-02
- Comments: 6
- State: open

### kubernetes/kubernetes#144618: [Flaking Test] [sig-node] MirrorPod when recreating a static pod (volume failing to unmount): NFS mount does not return, static pod stays Pending

### Which jobs are flaking?

- `ci-kubernetes-node-e2e-containerd-slow` ([TestGrid](https://testgrid.k8s.io/sig-node-containerd#ci-node-e2e-slow))
- `ci-cos-containerd-node-e2e-serial` ([TestGrid](https://testgrid.k8s.io/sig-node-containerd#cos-containerd-node-e2e-serial))
- `ci-kubernetes-node-kube...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144618)

**Metadata:**
- Created: 2026-12-02
- Comments: 6
- State: open

### kubernetes/kubernetes#144615: [Flaking Test] ci-kubernetes-node-kubelet-containerd-hugepages: 1Gi hugepage tests fail with "expected hugepages 1, but found 0" since #142837

### Which jobs are flaking?

`ci-kubernetes-node-kubelet-containerd-hugepages` ([TestGrid](https://testgrid.k8s.io/sig-node-containerd#node-kubelet-containerd-hugepages))

### Which tests are flaking?

- `[sig-node] HugePages [Feature:HugePages] when start the pod with the resources requests that co...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144615)

**Metadata:**
- Created: 2026-12-02
- Comments: 5
- State: open

### kubernetes/kubernetes#144611: client-go/tools/record: allow configuring maxQueuedEvents via BroadcasterOption

### What would you like to be added?

Add a `BroadcasterOption` (e.g., `WithMaxQueuedEvents(int)`) in [record/event.go](https://github.com/kubernetes/kubernetes/blob/7a108ae989c4bdbfe1b2b66e024ce4c1536eb90e/staging/src/k8s.io/client-go/tools/record/event.go#L280) so callers of `record.NewBroadcaster...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144611)

**Metadata:**
- Created: 2026-12-02
- Comments: 2
- State: open

### kubernetes/kubernetes#144608: [Flaking Test] [sig-scalability] ci-kubernetes-e2e-ec2-scale-performance-5000: ClusterLoaderV2 times out setting up prometheus stack

### Which jobs are flaking?

[ci-kubernetes-e2e-ec2-scale-performance-5000](https://prow.k8s.io/job-history/gs/kubernetes-ci-logs/logs/ci-kubernetes-e2e-ec2-scale-performance-5000)

### Which tests are flaking?

ClusterLoaderV2 fails to set up the prometheus stack (the job fails before any measureme...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144608)

**Metadata:**
- Created: 2026-12-02
- Comments: 3
- State: open

### kubernetes/kubernetes#144607: [Flaking Test] [sig-node] k8s.io/kubernetes/pkg/kubelet: prober - TestNewWorkerActiveProbesGauge

### Which jobs are flaking?

[ci-kubernetes-unit](https://prow.k8s.io/job-history/gs/kubernetes-ci-logs/logs/ci-kubernetes-unit)

### Which tests are flaking?

[sig-node] k8s.io/kubernetes/pkg/kubelet prober: TestNewWorkerActiveProbesGauge
[Triage](https://storage.googleapis.com/k8s-triage/index.htm...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144607)

**Metadata:**
- Created: 2026-12-02
- Comments: 4
- State: open

### kubernetes/kubernetes#144625: WIP: Test Go runtime per-P sweep tracking

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Tests [Go CL 868624](https://go-review.googlesource.com/c/go/+/868624) and [Go CL 868981](https://go-review.googlesource.com/c/go/+/868981) for https://go.dev/issue/83553 on scalability benchmarks.

#### Which is...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144625)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144621: scheduler_perf: update all thresholds

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

This completes https://github.com/kubernetes/kubernetes/pull/144543 by setting the thresholds to "median += range percentage". This enables detection of thresholds that are too low, which in turn would mean that ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144621)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144620: Automated cherry pick of #143461: Bump grpc to 1.85.0

Cherry pick of #143461 on release-1.35.

#143461: Bump grpc to 1.85.0

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind cleanup
/kind dependency


```release-...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144620)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144619: Automated cherry pick of #143461: Bump grpc to 1.85.0

Cherry pick of #143461 on release-1.36.

#143461: Bump grpc to 1.85.0

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind cleanup
/kind dependency


```release-...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144619)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144617: DRA: deep-copy semver Pre and Build slices

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`DeviceAttributes.DeepCopy` copies a `semver.Version` attribute value by assignment, so the copy shares the `Pre` and `Build` slices with the original. For a list of versions it clones the list, but each version in t...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144617)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144616: memorymanager: account for container-only hugepages in AllocatePod

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

When `PodLevelResources` and `PodLevelResourceManagers` are enabled with Memory Manager `Static` policy and Topology Manager `pod` scope, a Guaranteed Pod may declare `cpu`/`memory` in `pod.Spec.Resources` while decl...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144616)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144613: test: verify the workqueue retry counter increments

#### What type of PR is this?
/kind cleanup
/sig instrumentation
/cc @dgrisonnet

#### What this PR does / why we need it

Adds a focused test that verifies one retry increments the exported `workqueue_retries_total` counter for a named queue from 0 to 1. The test uses a fake clock and reads ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144613)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144612: component-base/tracing: move NewProvider to component-base/tracing/provider

NOTE: this will be ready for review after https://github.com/kubernetes/kubernetes/pull/142988 is merged

#### What type of PR is this?

/kind cleanup

/sig instrumentation
/sig api-machinery
/sig node

#### What this PR does / why we need it:

`k8s.io/component-base/tracing` contains two kinds of c...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144612)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144610: test: use agnhost instead of nginx in apply e2e tests

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Replaces all 8 usages of `imageutils.NginxNew` with `imageutils.Agnhost` in `test/e2e/apimachinery/apply.go`.

These Server-Side Apply tests only apply Pod and Deployment manifests and verify field management / c...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144610)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144609: kubectl config: fail when the file to embed cannot be read

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

`kubectl config set-cluster --embed-certs` and `kubectl config set-credentials --embed-certs` only check that the file path exists. A path that exists but cannot be read, such as a directory or a file withou...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144609)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144605: Add behavioral tests for APF executing seats metric

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Adds behavioral tests for `apiserver_flowcontrol_current_executing_seats` using the real recorder and gathered metric samples. The tests cover multi-seat increments, accumulation, partial and complete release, an...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144605)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144604: jsonpath: compare numeric filter values across kinds

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

JSONPath filters compare values with the forked text/template helpers. encoding/json decodes numbers as float64, and a filter literal such as 1 is parsed as int. Those kinds were rejected with "incompatible types for...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144604)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144603: kubelet: set memory.swap.max=0 on every pod cgroup under NoSwap

#### What type of PR is this?

/kind bug

/sig node

#### What this PR does / why we need it:

With `swapBehavior: NoSwap` (the default) on cgroup v2 with the swap controller available, the kubelet writes `memory.swap.max=0` on each container cgroup. Since #143760 it also writes it on the pod cgroup...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144603)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144602: scheduler/nodevolumelimits: precompute pod CSI volume limits in PreFilter CycleState

#### What type of PR is this?

/kind cleanup
/sig storage
/sig scheduling

#### What this PR does / why we need it:

Hoists pod-scoped CSI volume, PVC/PV/StorageClass, and cluster-scoped `CSIDriver` (`PreventPodSchedulingIfMissing`) resolution in `NodeVolumeLimits` (`CSILimits`) from per-node `Filte...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144602)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144600: kube-controller-manager: use server-filtered Secret/ConfigMap informers and metadata-only GC/Quota routing

#### What type of PR is this?

/kind cleanup
/sig auth
/sig api-machinery

#### What this PR does / why we need it:

`kube-controller-manager` currently instantiates cluster-wide, unfiltered typed `v1/Secret` and `v1/ConfigMap` shared informers—receiving, decoding, and caching full `Data` payloads o...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144600)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144599: nodelifecycle, controller, kcm: emit minimal taint/condition patches and trim unused Node.Status.Images on shared informer

#### What type of PR is this?

/kind cleanup
/sig node
/sig api-machinery

#### What this PR does / why we need it:

Eliminates unnecessary full-`Node` deep-copying, JSON marshaling, and unused `Node.Status.Images` cache retention inside `kube-controller-manager`:
1. **Minimal `PatchNodeTaints` (`pk...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144599)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144598: kube-controller-manager: lazily initialize and idle-evict ValidatingAdmissionPolicyStatus OpenAPI schema resolver

#### What type of PR is this?

/kind cleanup
/sig api-machinery

#### What this PR does / why we need it:

`newValidatingAdmissionPolicyStatusController` in `cmd/kube-controller-manager/app/validatingadmissionpolicystatus.go` eagerly invokes `resolver.NewDefinitionsSchemaResolver(openapi.GetOpenAPID...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144598)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144597: deployment, replicaset: eliminate PodTemplateSpec DeepCopy reflection and speculative object copies on syncs

#### What type of PR is this?

/kind cleanup
/sig apps

#### What this PR does / why we need it:

`DeploymentController.syncDeployment` previously accounted for ~41 MB (`16.7%`) of KCM's cumulative allocations—dominated by `deploymentutil.EqualIgnoreHash` DeepCopying two `PodTemplateSpec` trees and ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144597)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144596: resourcequota: implement targeted per-GroupResource replenishment, coalesced QuotaMonitor events, and fastObjectCountEvaluator

#### What type of PR is this?

/kind cleanup
/sig api-machinery
/sig apps

#### What this PR does / why we need it:

In `pkg/controller/resourcequota/resource_quota_controller.go`, `replenishQuota` previously carried `// TODO: make this support targeted replenishment to a specific kind, right now it...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144596)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kube-state-metrics#3242: Filter KSM object watches by label selectors

<!-- Please only use this template for submitting feature requests -->

**What would you like to be added:**
I would like to be able to pass in a new CLI argument like `--label-selector` who's value would be a string Kubernetes [label selector](https://kubernetes.io/docs/concepts/overview/working-wi...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/issues/3242)

**Metadata:**
- Created: 2026-12-02
- Comments: 1
- State: open

### kubernetes/website#59959: Two CRD docs links point to #openapi-and-swagger-definitions; the anchor is now #openapi-interface-definition

Two links in `content/en/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions.md` (lines 1528 and 1541) point to `/docs/concepts/overview/kubernetes-api/#openapi-and-swagger-definitions`.

That anchor no longer exists. The section was renamed "OpenAPI interface definition", with...

🔗 [Link](https://github.com/kubernetes/website/issues/59959)

**Metadata:**
- Created: 2026-12-02
- Comments: 1
- State: open

### kubernetes/website#59957: cgroup v2 blog post links twice to the deleted configure-cgroup-driver page (404)

The blog post "The Shift to cgroup v2 in Kubernetes" (`content/en/blog/_posts/2026/kubernetes-cgroups-v2-shift.md`) links twice to `/docs/tasks/administer-cluster/kubeadm/configure-cgroup-driver/` — at lines 187 and 214.

That page has been removed and the URL returns 404. The cgroup driver content ...

🔗 [Link](https://github.com/kubernetes/website/issues/59957)

**Metadata:**
- Created: 2026-12-02
- Comments: 1
- State: open

### kubernetes/website#59948: Three docs pages still link to the removed #swap-memory anchor on the Nodes page

Three English docs pages link to `/docs/concepts/architecture/nodes/#swap-memory`:

- `content/en/docs/reference/command-line-tools-reference/feature-gates/NodeSwap.md`
- `content/en/docs/reference/node/kernel-version-requirements.md`
- `content/en/docs/tasks/configure-pod-container/resize-container...

🔗 [Link](https://github.com/kubernetes/website/issues/59948)

**Metadata:**
- Created: 2026-12-02
- Comments: 1
- State: open

### kubernetes/website#59960: Fix OpenAPI anchor in CustomResourceDefinitions page

Fixes #59959

Two links in the CustomResourceDefinitions page pointed to `/docs/concepts/overview/kubernetes-api/#openapi-and-swagger-definitions`, which no longer exists. Both now point to `#openapi-interface-definition`, the renamed section, which covers both OpenAPI v2 and v3.

🔗 [Link](https://github.com/kubernetes/website/pull/59960)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#59942: Clarify how to preserve existing image pull secrets on a ServiceAccount

### Description

The `kubectl patch` example replaces the default ServiceAccount’s entire `imagePullSecrets` list. If the account already references another registry secret, copying the example removes that reference from the list that new Pods inherit.

This change explains how to retain existing e...

🔗 [Link](https://github.com/kubernetes/website/pull/59942)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/node-problem-detector#1402: Add curl and jq to the node-problem-detector image

Fixes #1401

Installs `curl` and `jq` in the image so custom plugins can call node-local HTTP endpoints
and parse JSON without host-mounted tools or a derived image.

Change: one line in `Dockerfile`, adding `curl jq` to the existing `clean-install` in the
`base` stage (Debian bookworm packages: cur...

🔗 [Link](https://github.com/kubernetes/node-problem-detector/pull/1402)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10782: VPA: one usage sample stamped in the future stops the recommender learning for that container

**What happens**
- After one usage sample whose timestamp is ahead of the real time, the recommender refuses every later sample for that container, logging `sample discarded (invalid or out of order)` on every loop until the real time passes that timestamp. For that long the recommendation doesn't f...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10782)

**Metadata:**
- Created: 2026-12-02
- Comments: 2
- State: open

### kubernetes/autoscaler#10780: VPA: a container with no usage samples gets an upper bound equal to the minimum

**What happens**
- For a container with no usage sample yet, the recommender reports target, lower bound and upper bound all at the minimum (25m and 250Mi by default), and says a recommendation is provided.
- The code means the upper bound to be unbounded then: `No history : *INF (do not force pod e...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10780)

**Metadata:**
- Created: 2026-12-02
- Comments: 2
- State: open

### kubernetes/autoscaler#10783: VPA: skip samples stamped in the future

**What type of PR is this?**
/kind bug

**What this PR does:** the recommender takes a usage sample's time from the metrics API, which is the node's clock, and never compares it with its own. A container's state drops samples that are older than the last one it took, so one sample stamped in the fut...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10783)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10781: VPA: with no history the upper bound is 0 times infinity, which is NaN

**What type of PR is this?**
/kind bug

**What this PR does:** keeps the VPA upper bound unbounded for a container that has no usage sample yet, as the code's comment intends, and maps NaN to 0 in `resourceAmountFromFloat`. Without it, 0 * +Inf gives NaN, and the upper bound collapses to the pod min...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10781)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10776: vpa-recommender: compact ContainerState/PodState layout and podBlock slab allocation

#### What type of PR is this?

/kind cleanup
/area vertical-pod-autoscaler
/hold

#### What this PR does / why we need it:

Packs `model.ContainerState` (`80 B` value struct) and `model.PodState` (`96 B` struct) into contiguous `podBlock1`/`podBlock2` slab allocations with lazy container-map materia...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10776)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/autoscaler#10775: vpa-recommender: per-worker scratch aggregation and fused copy-on-write capping

#### What type of PR is this?

/kind cleanup
/area vertical-pod-autoscaler
/hold

#### What this PR does / why we need it:

Eliminates per-VPA histogram cloning, `ResourceList` deep copies, and intermediate checkpoint structs across `UpdateVPAs` and `StoreCheckpoints`:

1. **Pooled per-worker `Aggre...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10775)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: Yes

### prometheus/prometheus#20675: tsdb: compacted out-of-order chunks reload on restart and revive deleted samples

Out-of-order samples that were already compacted into a block are reloaded into the head on restart. If those samples were deleted with `DB.Delete` (or `/api/v1/admin/tsdb/delete_series`), they reappear after reopening the TSDB.

### Cause

In `Head.loadMmappedChunks` (`tsdb/head.go` at `f211ea680f`...

🔗 [Link](https://github.com/prometheus/prometheus/issues/20675)

**Metadata:**
- Created: 2026-12-02
- Comments: 1
- State: open

### containerd/overlaybd: Development Build

## Features
- **upper**: support in-process upper layer creation via upper.createIfMissing (#487) [#487](https://github.com/containerd/overlaybd/pull/487) ([epha](https://github.com/containerd/overlaybd/commit/0f24ae2c577f71b811e72fd223a6b0818854881b))

🔗 [Link](https://github.com/containerd/overlaybd/releases/tag/latest)

**Metadata:**
- Version: latest
- Published: 2026-12-02
- Prerelease: Yes

### cncf/prow-github-actions#790: [feat] add CLA signing and verification functionality

This adds CLA verification and signing functionality.

It does not rely on EasyCLA or CLA Assistant. The check occurs when a PR is opened or updated, and the CLA is signed via comment on the PR. Signatures are stored in JSON in a repo defined by the user, and allowlisting an entire domain to account...

🔗 [Link](https://github.com/cncf/prow-github-actions/pull/790)

**Metadata:**
- Created: 2026-12-01
- Comments: undefined
- State: open
- Draft: No


---

*This content was automatically collected on 2026-12-02 20:02:10*
