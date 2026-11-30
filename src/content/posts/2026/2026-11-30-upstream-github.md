---
title: "Upstream Github - 2026-11-30"
description: "CNCF upstream activity from github"
pubDate: 2026-11-30
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "sig/scheduling", "sig/apps", "needs-triage", "wg/workload-aware-scheduling", "kind/feature", "wg/device-management", "sig/network", "pr", "area/apiserver", "sig/api-machinery", "release-note", "size/L", "cncf-cla: yes", "sig/instrumentation", "needs-priority", "kind/cleanup", "size/M", "release-note-none", "needs-ok-to-test", "sig/auth", "do-not-merge/release-note-label-needed", "do-not-merge/work-in-progress", "sig/architecture", "area/test", "area/kubelet", "area/kubectl", "sig/node", "sig/cluster-lifecycle", "size/XXL", "sig/cli", "area/kubeadm", "sig/testing", "sig/release", "sig/etcd", "release-note-action-required", "kubectl", "sig/docs", "language/pt", "area/localization", "website", "language/en", "area/blog", "size/XS", "lgtm", "size/S", "needs-kind", "ok-to-test", "area/release-eng", "area/dependency", "release", "approved", "kube-state-metrics", "area/vertical-pod-autoscaler", "triage/accepted", "kind/dependency", "autoscaler", "size/XL"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## Updates

### kubernetes/kubernetes#144537: scheduler: ungated Pod in a Basic PodGroup stays SchedulingGated while a sibling is still gated

### What happened?

With `WorkloadWithJob` enabled, a Job that does not set `spec.scheduling` gets a controller-managed `Basic` PodGroup. When the scheduling gate is removed from only some of the Job's Pods, those Pods are not scheduled while another Pod of the group still has a gate.

The ungated P...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144537)

**Metadata:**
- Created: 2026-11-29
- Comments: 3
- State: open

### kubernetes/kubernetes#144534: DRA: share a ResourceClaim across the PodGroups of a CompositePodGroup

### What would you like to be added?

A way to declare a ResourceClaim, or a ResourceClaimTemplate, once on a CompositePodGroup, so that a single claim is allocated once and shared by the pods of all its descendant PodGroups.

Today `resourceClaims` exists only on `PodGroupTemplate` and `PodGroupSpe...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144534)

**Metadata:**
- Created: 2026-11-29
- Comments: 2
- State: open

### kubernetes/kubernetes#144530: `ServiceCIDR` with an IPv4 /31 or /32 (or IPv6 /128) becomes Ready but can never allocate an IP, including explicitly requested `ClusterIP`s

### What happened?

The Service IP allocator never allocates the network address of a `ServiceCIDR`, or, for IPv4, the broadcast address. This also applies when the IP is requested explicitly with `spec.clusterIP`. For IPv4 `/31` and `/32` prefixes that leaves no usable address at all. Such `Service...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144530)

**Metadata:**
- Created: 2026-11-29
- Comments: 2
- State: open

### kubernetes/kubernetes#144536: apf: record execute=false for requests canceled while queued

#### What type of PR is this?

/kind bug
/sig instrumentation

#### What this PR does / why we need it:

When the context of a queued request ends before the request is dispatched, for example because it times out, the request never runs. `Handle` still records its wait time in `apiserver_flowcontro...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144536)

**Metadata:**
- Created: 2026-11-29
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144535: Add tests for API server response size metrics

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Adds a test for `apiserver_response_sizes` through `InstrumentHandlerFunc`. Two GET requests write 500 and 1,500 bytes across multiple writes, and a LIST request writes 2,100 bytes. The test checks the metric lab...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144535)

**Metadata:**
- Created: 2026-11-29
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144533: test(apiserver): verify authentication config reload timestamps

#### What type of PR is this?

/kind cleanup
/sig instrumentation
/sig auth

#### What this PR does / why we need it:

The timestamp unit test sets the gauge directly, so it does not verify that the authentication-config reload recorders write or update it. Replace that setup with actual success/fai...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144533)

**Metadata:**
- Created: 2026-11-29
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144532: client-go/util/retry: add context-aware retry helpers

What type of PR is this?
/kind feature /sig api-machinery

What this PR does / why we need it:
retry.OnError and retry.RetryOnConflict don't take a context, so their backoff keeps sleeping after a caller's context is canceled. That can delay controller shutdown.

This PR adds context-aware variants ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144532)

**Metadata:**
- Created: 2026-11-29
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144531: client-go: defer DeltaFIFO sync notification until processing completes

#### What type of PR is this?

/kind bug
/sig api-machinery

#### What this PR does / why we need it

DeltaFIFO.Pop decrements initialPopulationCount and closes its sync channel before invoking the processing callback for the final initial-list item. A consumer waiting on HasSyncedChecker().Done() c...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144531)

**Metadata:**
- Created: 2026-11-29
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144529: component-base: add behavioral tests for workqueue Prometheus metrics

#### What type of PR is this?

/kind cleanup
/sig instrumentation

#### What this PR does / why we need it:

Adds behavioral unit tests in `staging/src/k8s.io/component-base/metrics/prometheus/workqueue/metrics_test.go` covering all seven BETA `workqueue_*` Prometheus metrics wired through `promethe...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144529)

**Metadata:**
- Created: 2026-11-29
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144528: POC: demonstrate v1.38.0-alpha.0 -> alpha.1 -> beta.0 transitions

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

This demonstrates what future version bump commits will look like when using https://github.com/kubernetes/kubernetes/pull/144124.

#### Which issue(s) this PR is related to:

N/A

#### Special notes for your rev...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144528)

**Metadata:**
- Created: 2026-11-29
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144525: kubeadm: delete the etcd member data directory after cleanup-node

/kind bug
/area kubeadm
/sig cluster-lifecycle

**What this PR does / why we need it**:

`remove-etcd-member` deletes the contents of the etcd data directory before
`cleanup-node` removes the containers over CRI. The local etcd member is gone by
then, so the API server stops answering, and a CNI plu...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144525)

**Metadata:**
- Created: 2026-11-29
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubectl#1916: Feature Request: Distinguish Scaling and Version Updates in kubectl rollout status Output

/area kubectl

@kubernetes/sig-cli-feature-requests

### Problem Statement

Currently, `kubectl rollout status deployment <deployment-name>` can display the same success message for different Deployment operations:

```text
deployment "demo-app" successfully rolled out
```

However, these operations...

🔗 [Link](https://github.com/kubernetes/kubectl/issues/1916)

**Metadata:**
- Created: 2026-11-29
- Comments: 5
- State: open

### kubernetes/website#59844: [pt-br] Add concepts/workloads/management.md

Adds the Brazilian Portuguese (pt-br) localization of the [Managing Workloads](https://kubernetes.io/docs/concepts/workloads/management/), based on the current English source.

/language pt
/kind feature
/area localization
/sig docs
/assign

🔗 [Link](https://github.com/kubernetes/website/issues/59844)

**Metadata:**
- Created: 2026-11-30
- Comments: 1
- State: open

### kubernetes/website#59843: [pt-br] Add concepts/workloads/autoscaling.md

Adds the Brazilian Portuguese (pt-br) localization of the [Autoscaling Workloads](https://kubernetes.io/docs/concepts/workloads/autoscaling/), based on the current English source.

/language pt
/kind feature
/area localization
/sig docs
/assign

🔗 [Link](https://github.com/kubernetes/website/issues/59843)

**Metadata:**
- Created: 2026-11-30
- Comments: 1
- State: open

### kubernetes/website#59577: Blog post: both kubectl apply URLs in "Fine-grained SupplementalGroups control" return 404

The blog post "Kubernetes 1.31: Fine-grained SupplementalGroups control" gives two commands to try the feature:

```
kubectl apply -f https://k8s.io/blog/2024-08-22-Fine-grained-SupplementalGroups-control/implicit-groups.yaml

kubectl apply -f https://k8s.io/blog/2024-08-22-Fine-grained-Supplemental...

🔗 [Link](https://github.com/kubernetes/website/issues/59577)

**Metadata:**
- Created: 2026-11-29
- Comments: 2
- State: open

### kubernetes/website#59578: Fix 404 kubectl apply URLs in SupplementalGroups blog post

Fixes #59577. The two kubectl apply URLs in the "Fine-grained SupplementalGroups control" blog post return 404. This changes them to the canonical addresses, which return 200. The same broken URLs also appear in the Japanese and Chinese translations of the post; I have left those for the localizatio...

🔗 [Link](https://github.com/kubernetes/website/pull/59578)

**Metadata:**
- Created: 2026-11-29
- Comments: undefined
- State: open
- Draft: No

### kubernetes/release#4649: Bump the actions group with 5 updates

Bumps the actions group with 5 updates:

| Package | From | To |
| --- | --- | --- |
| [github/codeql-action/init](https://github.com/github/codeql-action) | `4.39.4` | `4.39.5` |
| [github/codeql-action/autobuild](https://github.com/github/codeql-action) | `4.39.4` | `4.39.5` |
| [github/codeql-act...

🔗 [Link](https://github.com/kubernetes/release/pull/4649)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/release#4648: Bump google.golang.org/api from 0.316.0 to 0.317.0

Bumps [google.golang.org/api](https://github.com/googleapis/google-api-go-client) from 0.316.0 to 0.317.0.
<details>
<summary>Release notes</summary>
<p><em>Sourced from <a href="https://github.com/googleapis/google-api-go-client/releases">google.golang.org/api's releases</a>.</em></p>
<blockquote>
...

🔗 [Link](https://github.com/kubernetes/release/pull/4648)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/release#4647: Bump github.com/policylabs/signer from 0.6.8 to 0.7.0

Bumps [github.com/policylabs/signer](https://github.com/policylabs/signer) from 0.6.8 to 0.7.0.
<details>
<summary>Release notes</summary>
<p><em>Sourced from <a href="https://github.com/policylabs/signer/releases">github.com/policylabs/signer's releases</a>.</em></p>
<blockquote>
<h2>v0.7.0</h2>
<h...

🔗 [Link](https://github.com/kubernetes/release/pull/4647)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/release#4646: Bump the all group with 2 updates

Bumps the all group with 2 updates: [github.com/sigstore/cosign/v3](https://github.com/sigstore/cosign) and [k8s.io/apimachinery](https://github.com/kubernetes/apimachinery).

Updates `github.com/sigstore/cosign/v3` from 3.1.4 to 3.1.6
<details>
<summary>Release notes</summary>
<p><em>Sourced from <...

🔗 [Link](https://github.com/kubernetes/release/pull/4646)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kube-state-metrics#3231: perf: return memory to the OS after the stores list their resources

**What this PR does / why we need it:**

A full list holds every listed object at once, so the heap grows to fit the whole resource. Once the store keeps only the generated metrics, most of that heap is free, but the Go runtime keeps it mapped:

- After the next GC, the heap goal is twice the live h...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/pull/3231)

**Metadata:**
- Created: 2026-11-29
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10752: [VPA] Bump module cyphar.com/go-pathrs to v0.2.7 (vpa-release-1.7)

This PR contains the following updates:

| Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) |
|---|---|---|---|
| [cyphar.com/go-pathrs](https://redirect.github.com/cyphar/libpathrs) | `v0.2.6` → `v0.2.7` | ![age]...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10752)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10751: [VPA] Bump go deps (vpa-release-1.8) (patch)

This PR contains the following updates:

| Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) |
|---|---|---|---|
| [cyphar.com/go-pathrs](https://redirect.github.com/cyphar/libpathrs) | `v0.2.6` → `v0.2.7` | ![age]...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10751)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10750: [VPA] Bump go deps (master)

This PR contains the following updates:

| Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) | Type | Update |
|---|---|---|---|---|---|
| [cyphar.com/go-pathrs](https://redirect.github.com/cyphar/libpathrs) | `v0....

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10750)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10749: [VPA] Bump go tools (master)

This PR contains the following updates:

| Package | Type | Update | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) |
|---|---|---|---|---|---|
| [github.com/gomarkdown/markdown](https://redirect.github.com/gomarkdown/mar...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10749)

**Metadata:**
- Created: 2026-11-30
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10748: VPA: Add daily vulnerability scan workflow

#### What type of PR is this?

/kind dependency

#### What this PR does / why we need it:

Add a workflow that reports the known vulnerabilities in VPA, to help decide when a patch release is needed.

It runs weekly and on manual dispatch. For master and each release branch listed in .github/renovat...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10748)

**Metadata:**
- Created: 2026-11-29
- Comments: undefined
- State: open
- Draft: No


---

*This content was automatically collected on 2026-11-30 06:05:19*
