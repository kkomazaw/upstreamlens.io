---
title: "Upstream Github - 2026-12-03"
description: "CNCF upstream activity from github"
pubDate: 2026-12-03
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "sig/api-machinery", "needs-triage", "needs-sig", "pr", "release-note", "sig/autoscaling", "size/L", "kind/feature", "sig/apps", "cncf-cla: yes", "sig/instrumentation", "needs-ok-to-test", "needs-priority", "sig/storage", "size/M", "lgtm", "size/XS", "release-note-none", "approved", "sig/architecture", "area/test", "kind/flake", "sig/testing", "sig/scheduling", "area/apiserver", "area/kubectl", "sig/cli", "kind/cleanup", "sig/network", "kind/documentation", "area/kube-proxy", "sig/node", "ok-to-test", "area/e2e-test-framework", "size/XXL", "do-not-merge/work-in-progress", "size/S", "area/cluster-autoscaler", "autoscaler", "do-not-merge/hold", "area/infra", "area/dns", "area/prow", "area/terraform", "sig/k8s-infra", "area/infra/gcp", "k8s.io", "priority/backlog", "language/en", "website", "kube-state-metrics", "priority/important-soon", "sig/release", "area/release-eng", "sig-release", "prometheus", "release", "containerd"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### prometheus/prometheus: 3.13.6 / 2026-12-02

- [SECURITY] Build with Go 1.26.11 to fix a vulnerability in `net/http` (GO-2026-6859).
- [SECURITY] Bump golang.org/x/net to v0.62.0 to fix HTML parsing vulnerabilities (GO-2026-6860, GO-2026-6866).
- [SECURITY] Bump OpenTelemetry to v1.47.0 to fix an AttributeValueLengthLimit bypass and W3C baggage parsing memory amplification (GO-2026-6974, GO-2026-6975).
- [SECURITY] Bump github.com/klauspost/compress to v1.20.2 to fix a panic on two-block frames (GO-2026-6865).
- [SECURITY] Bump google....

🔗 [Link](https://github.com/prometheus/prometheus/releases/tag/v3.13.6)

**Metadata:**
- Version: v3.13.6
- Published: 2026-12-03
- Prerelease: No

## Updates

### kubernetes/kubernetes#144636: Server-side apply rounds integers outside int64 in RawExtension fields (DeviceClass opaque parameters, ControllerRevision data), even when the apply sets only a label

### What happened?

Server-side apply changes an integer outside the int64 range that is stored in an opaque JSON field (`runtime.RawExtension`). The value is rounded to float64, also when the apply does not name the field.

1. A DeviceClass holds `parameters: {"mask":18446744073709551615}`. A serve...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144636)

**Metadata:**
- Created: 2026-12-03
- Comments: 3
- State: open

### kubernetes/kubernetes#144635: kube-apiserver exits at startup when the first ClusterIP repair pass gets AlreadyExists

### What happened?

kube-apiserver sometimes exits at startup. The first pass of the ClusterIP repair controller hits `AlreadyExists` for the `kubernetes` Service's ClusterIP. `runOnce` treats that as not retryable, and the `start-service-ip-repair-controllers` PostStartHook then panics:

```
E1203 ...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144635)

**Metadata:**
- Created: 2026-12-03
- Comments: 3
- State: open

### kubernetes/kubernetes#144652: HPA: expose selector validation latency

#### What type of PR is this?

/kind feature
/sig autoscaling
/sig instrumentation

#### What this PR does / why we need it:

Adds the alpha histogram `horizontal_pod_autoscaler_controller_selector_validation_duration_seconds` to measure the HPA selector path: parsing, selector tracking, cac...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144652)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144651: hostutil: fix findMountInfo to find the longest matching mount point

#### What type of PR is this?

/kind bug
/sig storage

#### What this PR does / why we need it:

`findMountInfo` (in `pkg/volume/util/hostutil`) processes the mountinfo entries in backward order and picks the first one whose mount point is a prefix of the path. This assumes that the entries are sort...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144651)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144649: Add soltysh to api-approvers aliases

#### What type of PR is this?

/kind feature

#### Special notes for your reviewer:

xref https://groups.google.com/g/kubernetes-api-reviewers/c/czQO39AelbE

cc @soltysh @kubernetes/api-approvers 
/sig architecture

/assign @dims 

#### Does this PR introduce a user-facing change?
```release-note
NO...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144649)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144648: e2e: give the chunking test a minute past two compaction intervals

#### What type of PR is this?

/kind flake
/sig api-machinery

#### What this PR does / why we need it:

The chunking conformance test polls with its continue token for `2*DefaultCompactInterval`. A token taken just after a compaction tick lives that long, and the watch cache serves it for up to 15s...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144648)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144647: e2e: wait past a full resync for ResourceQuota usage

#### What type of PR is this?

/kind flake
/sig api-machinery

#### What this PR does / why we need it:

ResourceQuota e2e tests wait 300s for `.status.used` to show an object they just created. When a full resync of the quota controller runs during the create, the controller writes the usage back w...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144647)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144646: integration: wait for the nodes in the scheduler batch test

#### What type of PR is this?

/kind flake
/sig scheduling

#### What this PR does / why we need it:

`TestBatchScenarios` creates the nodes of a case and then the first pod at once, and that pod prefers the node created last. When the scheduler has seen only the first one or two nodes, the pod land...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144646)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144645: Preserve opaque JSON in metadata-only SSA and ControllerRevision creation

#### What type of PR is this?

/kind bug
/sig api-machinery

#### What this PR does / why we need it:

Server-side apply (SSA) can round JSON integers outside the `int64` range when converting a `runtime.RawExtension`. This can change persisted data even when the request only adds a label.
...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144645)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144644: kubectl events: reject an empty resource or name in --for

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

`kubectl events --for=pod/` is accepted. `decodeResourceTypeName` returns an empty name with `found=true`, and `Run` only adds the field selector when the name is non-empty, so the filter is silently dropped...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144644)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144643: apiserver: add tests for watch-list duration metric

#### What type of PR is this?

/kind cleanup
/sig instrumentation
/sig api-machinery

#### What this PR does / why we need it:

Adds behavioral test coverage for the BETA `apiserver_watch_list_duration_seconds` metric for namespaced and cluster-wide watch-list requests, using `testing/synctest` for ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144643)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144642: Fix description of kubeproxy_nftables_localhost_nodeport_rejected_packets_total

#### What type of PR is this?
/kind cleanup
/kind documentation

#### What this PR does / why we need it:
Fixup to #144434; I changed the semantics of nftables localhost nodeports but forgot to update the description of the associated metric, so it still claims the metric has the old semantics.

I d...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144642)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144641: apiserver: add --tls-self-signed-key-algorithm for generated certs

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it:

#142350 added a `GenerateKey` option to `certutil.SelfSignedCertKeyOptions`, but the apiserver's two callers never set it. So the serving certificate written to `--cert-dir` (`MaybeDefaultWithSelfSignedCerts`) an...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144641)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144640: e2e: hp: reuse preallocated 1Gi hugepages to avoid fragmentation 

#### What type of PR is this?
/kind cleanup
/kind flake

#### What this PR does / why we need it:
Allocating a 1Gi hugepage requires a physically contiguous 1Gi block.
Fragmentation can prevent allocation even when enough memory is free in total.
Tests that wait for the page can therefore time out i...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144640)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144639: e2e: make sure the NFS test server has nfsd threads before it's used

#### What type of PR is this?

/kind flake
/sig node
/sig storage

#### What this PR does / why we need it:

The NFS server image prints `NFS started` without checking rpc.nfsd, and the MirrorPod NFS node e2e test sometimes finds nfsd not serving: either every mount attempt is refused until the test...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144639)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144638: WIP: scheduler_perf: use history

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Don't review or merge: this just demonstrates https://github.com/kubernetes/kubernetes/pull/144543 with history usage enabled.

#### Which issue(s) this PR is related to:

#### Special notes for your reviewer:

#...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144638)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144637: Fix workqueue goroutine leaks in HPA unit tests

#### What type of PR is this?

/kind cleanup
/sig autoscaling

#### What this PR does / why we need it:

The `newHorizontalSetup` and `newConsistencyTestController` test helpers create workqueues without shutting them down after the tests complete, leaving their delaying queue goroutines runn...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144637)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10785: Cluster Autoscaler v1.37.0: CVE-2026-73500, CVE-2026-78661, CVE-2026-116591

<!--
Please answer these questions before submitting your bug report. Thanks!
-->

**Which component are you using?**: Cluster Autoscaler.

<!--
Which autoscaling component hosted in this repository (cluster-autoscaler, vertical-pod-autoscaler, addon-resizer, helm charts) is the bug in? 

Add one of...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10785)

**Metadata:**
- Created: 2026-12-03
- Comments: 1
- State: open

### kubernetes/k8s.io#10279: replace our nginx redirector with a wasm redirector

Fixes: https://github.com/kubernetes/k8s.io/issues/10270

Replace our Nginx redirector with a WASM plugin extension that runs on GCE frontends.

GCP has this capability that allows us to run WASM on the edge which should speed up our redirect times substantially. Right now, a redirect request from a...

🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10279)

**Metadata:**
- Created: 2026-12-02
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#59983: Add decision diagram for debugging slow HPA reconciliation

Add the diagram Damien published in [https://github.com/kubernetes/kubernetes/issues/144403#issuecomment-7379391267](https://github.com/kubernetes/kubernetes/issues/144403#issuecomment-7379391267) to the HPA documentation. We will likely need to update it once the new metric proposed in https://gith...

🔗 [Link](https://github.com/kubernetes/website/issues/59983)

**Metadata:**
- Created: 2026-12-03
- Comments: 1
- State: open

### kubernetes/kube-state-metrics#3248: fix(endpointslice): export repeated endpoint addresses and hints once

**What this PR does / why we need it:**

Follow-up to #3228, which fixes the same problem for Endpoints.

`kube_endpointslice_endpoints` and `kube_endpointslice_endpoints_hints` emitted one series per endpoint entry. An EndpointSlice that lists the same address twice with the same attributes, or a h...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/pull/3248)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kube-state-metrics#3244: perf: compress gzip responses at level 2

<!-- markdownlint-disable-next-line MD041 -->
**What this PR does / why we need it:**

Gzip responses are compressed with klauspost/compress at level 2 instead of `gzip.NewWriter`'s default, level 5. On /metrics bodies, level 2 compresses as well as level 5, or slightly better, in about half the CPU...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/pull/3244)

**Metadata:**
- Created: 2026-12-03
- Comments: undefined
- State: open
- Draft: No

### kubernetes/sig-release#3144: Cut v1.38.0-rc.0 release

## Scheduled to happen: Thursday, 2026-12-03

## Release Blocking Issues

N/A

<!--

Make a list of anything preventing the release to start
(failing tests, pending image bumps, etc) and link them
to the relevant GitHub issues:

- [ ] Issue 1
- [ ] Issue 2

-->

<!--

Release Process Steps:
========...

🔗 [Link](https://github.com/kubernetes/sig-release/issues/3144)

**Metadata:**
- Created: 2026-12-03
- Comments: 1
- State: open

### containerd/containerd: containerd 2.4.3

Welcome to the v2.4.3 release of containerd!

The third patch release for containerd 2.4 contains various fixes
and updates.

### Highlights

#### Container Runtime Interface (CRI)

* Fix image pulls being cancelled for no progress while layers are being unpacked ([#14618](https://github.com/containerd/containerd/pull/14618))

#### Image Distribution

* Fix image pulls attempting registry hosts configured without pull capability ([#14660](https://github.com/containerd/containerd/pull/14660))
* F...

🔗 [Link](https://github.com/containerd/containerd/releases/tag/v2.4.3)

**Metadata:**
- Version: v2.4.3
- Published: 2026-12-03
- Prerelease: No

### containerd/containerd: containerd 2.3.8

Welcome to the v2.3.8 release of containerd!

The eighth patch release for containerd 2.3 contains various fixes
and updates.

### Highlights

#### Container Runtime Interface (CRI)

* Fix image pulls being cancelled for no progress while layers are being unpacked ([#14619](https://github.com/containerd/containerd/pull/14619))

#### Image Distribution

* Fix image pulls attempting registry hosts configured without pull capability ([#14661](https://github.com/containerd/containerd/pull/14661))
* ...

🔗 [Link](https://github.com/containerd/containerd/releases/tag/v2.3.8)

**Metadata:**
- Version: v2.3.8
- Published: 2026-12-03
- Prerelease: No

### containerd/containerd#14701: Blockfile: child snapshot is copied from a parent block file that may still be mounted

### Description

`blockfile` creates a child snapshot by copying the parent's block file (`createSnapshot` → `copyFileWithSync`). Nothing makes sure the parent's ext4 filesystem has been fully unmounted, with the superblock released and everything flushed to the file, before the copy is made:

- **U...

🔗 [Link](https://github.com/containerd/containerd/issues/14701)

**Metadata:**
- Created: 2026-12-03
- Comments: 0
- State: open


---

*This content was automatically collected on 2026-12-03 23:42:27*
