---
title: "Upstream Github - 2026-12-20"
description: "CNCF upstream activity from github"
pubDate: 2026-12-20
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "sig/node", "sig/autoscaling", "sig/instrumentation", "needs-triage", "area/kubelet", "wg/device-management", "pr", "kind/cleanup", "area/apiserver", "sig/api-machinery", "release-note", "size/L", "sig/auth", "cncf-cla: yes", "needs-ok-to-test", "needs-priority", "area/stable-metrics", "sig/apps", "size/M", "release-note-none", "do-not-merge/cherry-pick-not-approved", "size/XL", "sig/network", "kind/feature", "kind/documentation", "area/kubectl", "size/S", "sig/cli", "size/XS", "lgtm", "approved", "ok-to-test", "minikube", "area/vertical-pod-autoscaler", "autoscaler", "area/cluster-autoscaler", "kind/api-change", "sig/docs", "language/en", "website", "containerd", "release", "accelerated-container-image"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/autoscaler#10923: cluster-autoscaler/apis: tighten CapacityBufferSpec CRD validation

#### What type of PR is this?

/kind bug
/kind api-change

#### What this PR does / why we need it:

Tightens `CapacityBufferSpec` CRD admission validation across `v1beta1` and `v1alpha1` ahead of GA `v1` graduation (#10911), closing validation gaps that currently allow specs the controller rejects ...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10923)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

## Updates

### kubernetes/kubernetes#145183: Pod CPU usage (and so HPA) counts hypervisor steal as container usage when CONFIG_PARAVIRT_TIME_ACCOUNTING is unset; HPA over-scales on CPU-starved VMs and under-scales when it is set



### What happened?

On VM nodes whose hypervisor withholds CPU (burstable instances after their CPU credits run out), the pod CPU usage that metrics-server reports, and the HPA consumes, depends on a kernel build option:

- **`CONFIG_PARAVIRT_TIME_ACCOUNTING` unset** (Ubuntu 24.04 kernel here): ti...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145183)

**Metadata:**
- Created: 2026-12-20
- Comments: 2
- State: open

### kubernetes/kubernetes#145179: kubelet: DRA health message truncation splits UTF-8 characters, apiserver rejects the pod status update

### What happened?

The kubelet shortens DRA device health messages longer than 1024 bytes in `truncateHealthMessage` (`pkg/kubelet/cm/dra/manager.go`):

```go
return message[:v1.ResourceHealthMessageMaxLength-3] + "..."
```

This cuts at byte 1021, which can land inside a multi-byte UTF-8 character...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145179)

**Metadata:**
- Created: 2026-12-19
- Comments: 1
- State: open

### kubernetes/kubernetes#145185: Promote envelope encryption DEK cache metrics to BETA

#### What type of PR is this?

/kind cleanup
/sig instrumentation
/sig auth

#### What this PR does / why we need it:

Promote the envelope encryption DEK cache metrics in `staging/src/k8s.io/apiserver/pkg/storage/value/encrypt/envelope/metrics/metrics.go` from `ALPHA` to `BETA`:
- `apiserver_envelo...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145185)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145184: daemonset: requeue when controller expectations are unsatisfied

#### What type of PR is this?

/kind bug
/sig apps

#### What this PR does / why we need it:

When Pod watch events for in-flight creates or deletes are missed across an apiserver watch interruption and snapshot relist (`WatchList` / `Replace`), `ControllerExpectations` counters stay positive. Becau...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145184)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145182: tokenreview: never answer with anonymous user

#### What type of PR is this?

/kind bug
/sig auth

#### What this PR does / why we need it:

TokenReview wraps the reviewed token in a synthetic `Authorization: Bearer <token>` header and runs the apiserver's request authenticator chain on it. The bearer token parser treats a token that is a single...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145182)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145181: Fix paramKind authorization matching literal "*" resourceNames

#### What type of PR is this?

/kind bug
/sig api-machinery

#### What this PR does / why we need it:

ParamKind authorization on ValidatingAdmissionPolicy and MutatingAdmissionPolicy used `*` as both the request Name and Namespace. RBAC matches `resourceNames` literally, so a rule with `resourceNam...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145181)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145180: kubelet/dra: truncate health messages at a UTF-8 character boundary

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`truncateHealthMessage` cut device health messages at a fixed byte offset, which can split a multi-byte UTF-8 character. When the kubelet encodes the pod status as JSON, each leftover byte becomes U+FFFD (3 bytes), s...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145180)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145178: Fix node authorizer refcounting

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Cherry-pick of `2f2ffac246e` ("Fix node authorizer refcounting") onto `release-1.36` to fix node authorizer reference counting.

#### Which issue(s) this PR is related to:
PR https://github.com/kubernetes/ku...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145178)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145177: Fix node authorizer refcounting

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145177)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145176: port-forward: propagate stream resets and cancel cri-streaming context on close

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Fixes the Kubernetes (`k8s.io/streaming`, `k8s.io/cri-streaming`, and `k8s.io/client-go`) side of port-forward half-close and client-disconnection handling so container runtimes can safely forward half-closes without...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145176)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145175: HPA: avoid scale-up below target with surge pods

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it

Prevents resource and per-pod metric calculations from recommending a scale-up when utilization is below target and extra ready pods make the calculated replica count exceed the target's desired replicas.

Adds regres...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145175)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145174: apiserver: warn when probes reference non-TCP named ports

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it

Warns when an HTTP or TCP probe selects a named port declared with a non-TCP protocol. These probes currently connect over TCP. The warning preserves existing API behavior and helps identify mismatched configurations....

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145174)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145173: apiserver: configure APF list request seat limit

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it

Adds a `--max-list-request-seats` override for API Priority and Fairness list work estimates. Zero preserves the built-in default. Priority-level seat limits still apply.

#### Which issue(s) this PR is related to...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145173)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145172: kubectl top: clarify Linux memory working set in help

#### What type of PR is this?

/kind documentation

#### What this PR does / why we need it

Explains in kubectl top pod and node help that the reported memory working set can include active file cache on Linux. This helps explain differences from process-level tools.

#### Which issue(s) this PR is...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145172)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145171: kube-aggregator: allow custom long-running request checks

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it

Allows callers of the aggregator options to identify additional long-running requests. The existing watch, proxy and streaming checks remain in effect by default.

#### Which issue(s) this PR is related to

Fixes ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145171)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145170: Document JSON Patch handling of nonempty leading path segments

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it

Documents the existing JSON Patch v4 behavior for a path with a nonempty leading segment in the apiserver patch tests. This preserves compatibility with clients relying on the behavior.

#### Which issue(s) this PR is...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145170)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145169: Honor dryRun query on delete requests with a body

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it

Preserves the dryRun query parameter when DELETE and DELETECOLLECTION requests also contain a DeleteOptions body. Invalid values still fail validation before deletion.

#### Which issue(s) this PR is related to

Fixes...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145169)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145168: disruption: support zero maxUnavailable for Job pods

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it

Supports an integer `maxUnavailable: 0` when all selected pods are controlled by Jobs. Jobs lack a scale subresource. The controller uses the selected pod count and allows no disruptions. Other values and mixed co...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145168)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145167: apiextensions: reset custom root fields on status apply

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it

Filters CRD status field ownership to the status root, matching the status strategy’s preservation of all other root fields. Adds an API-server integration regression test covering a subsequent main-endpoint apply.

#...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145167)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145166: namespace: document the two finalizer fields

#### What type of PR is this?

/kind documentation

#### What this PR does / why we need it

Explains the independent roles of namespace metadata and spec finalizers in the namespace registry package documentation, including the finalize subresource.

#### Which issue(s) this PR is related to

Fixes...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145166)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145164: apiserver: cover delete options deserialization compatibility

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it

Extends delete handler tests to cover ignored unknown fields, explicit meta API versions and invalid grace period types. The tests protect existing client compatibility and check the decoded values.

#### Which is...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145164)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145163: client-go: document the workqueue Get and Done contract

#### What type of PR is this?

/kind documentation

#### What this PR does / why we need it

Documents the Get/Done contract on the root workqueue interface and points readers to the package documentation. The contract also applies to delaying and rate-limiting queues.

#### Which issue(s) this PR i...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145163)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24309: Addon metrics-server: Update metrics-server/metrics-server image from v0.9.1 to v0.9.2

The metrics-server project released a [new version](https://github.com/kubernetes-sigs/metrics-server)

This PR was auto-generated by `make update-metrics-server-version` using [update-metrics-server-version.yml](https://github.com/kubernetes/minikube/tree/master/.github/workflows/update-metrics-ser...

🔗 [Link](https://github.com/kubernetes/minikube/pull/24309)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24308: CI: Update gh from 2.107.0 to 2.108.0

The gh project released a [new version](https://github.com/cli/cli/releases)

This PR was auto-generated by `make update-gh-version` using [update-gh-version.yml](https://github.com/kubernetes/minikube/tree/master/.github/workflows/update-gh-version.yml) CI Workflow.

🔗 [Link](https://github.com/kubernetes/minikube/pull/24308)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24305: CNI: Update flannel from v0.28.11 to v0.29.0

The flannel project released a [new version](https://github.com/flannel-io/flannel)

This PR was auto-generated by `make update-flannel-version` using [update-flannel-version.yml](https://github.com/kubernetes/minikube/tree/master/.github/workflows/update-flannel-version.yml) CI Workflow.

🔗 [Link](https://github.com/kubernetes/minikube/pull/24305)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24303: Addon kong: Update kong image from 3 to 3

The [kong](https://github.com/Kong/kong) project released a new kong image

This PR was auto-generated by `make update-kong-version` using [update-kong-version.yml](https://github.com/kubernetes/minikube/tree/master/.github/workflows/update-kong-version.yml) CI Workflow.

🔗 [Link](https://github.com/kubernetes/minikube/pull/24303)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10924: AEP-10861: Recommendations for Recurring Batch Jobs

#### What type of PR is this?

/kind feature
/kind documentation
/area vertical-pod-autoscaler

#### What this PR does / why we need it:

Adds AEP-10861: let a VPA in `Off` mode target a group of pods by label, and keep that group's history across runs. This is for recurring batch jobs (Spark, Flink...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10924)

**Metadata:**
- Created: 2026-12-19
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#61780: Feature gate docs: overlapping stage versions for DRADeviceTaints, DRADeviceTaintRules, LoadBalancerIPMode

**Problem**

Some feature gate pages under `content/en/docs/reference/command-line-tools-reference/feature-gates/` have stage version ranges that overlap (a release listed under two stages), and they don't match `pkg/features/kube_features.go`.

| Gate | Current | Per kube_features.go | Fix |
|---|-...

🔗 [Link](https://github.com/kubernetes/website/issues/61780)

**Metadata:**
- Created: 2026-12-20
- Comments: 2
- State: open

### kubernetes/website#61779: Docs pages can pick up a heading from the blog or default layout

**This is a Bug Report**

**Problem**

While comparing two Hugo binaries on the same [website revision](https://github.com/kubernetes/website/tree/11d429727d28a840af686364573c5fee0f3f3b9c), I saw different headings on the Spanish search page. One showed “Resultados de la búsqueda” and the other “Doc...

🔗 [Link](https://github.com/kubernetes/website/issues/61779)

**Metadata:**
- Created: 2026-12-20
- Comments: 1
- State: open

### containerd/accelerated-container-image: Development Build

## Continuous Integration
- Report unit test coverage to Codecov [#427](https://github.com/containerd/accelerated-container-image/pull/427) ([Matt Van Horn](https://github.com/containerd/accelerated-container-image/commit/90f3a6b0b0f34ff3c262650b771bf4c71d5934c6))

🔗 [Link](https://github.com/containerd/accelerated-container-image/releases/tag/latest)

**Metadata:**
- Version: latest
- Published: 2026-12-19
- Prerelease: Yes


---

*This content was automatically collected on 2026-12-20 03:37:35*
