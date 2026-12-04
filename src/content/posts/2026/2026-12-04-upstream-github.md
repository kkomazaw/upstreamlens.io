---
title: "Upstream Github - 2026-12-04"
description: "CNCF upstream activity from github"
pubDate: 2026-12-04
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "needs-sig", "needs-triage", "area/kubectl", "sig/cli", "kind/bug", "sig/scheduling", "triage/accepted", "pr", "kind/cleanup", "area/logging", "size/S", "release-note-none", "sig/auth", "sig/apps", "cncf-cla: yes", "needs-priority", "area/kubelet", "sig/node", "size/M", "needs-ok-to-test", "area/test", "sig/storage", "kind/flake", "sig/testing", "size/XS", "do-not-merge/needs-sig", "release-note", "size/L", "ok-to-test", "sig/network", "area/kube-proxy", "area/apiserver", "area/cloudprovider", "sig/api-machinery", "sig/cluster-lifecycle", "size/XL", "sig/instrumentation", "sig/architecture", "do-not-merge/hold", "area/code-generation", "sig/cloud-provider", "area/dependency", "wg/device-management", "kind/dependency", "do-not-merge/release-note-label-needed", "do-not-merge/needs-kind", "approved", "kind/regression", "do-not-merge/cherry-pick-not-approved", "sig/autoscaling", "kind/feature", "lgtm", "kube-state-metrics", "area/cluster-autoscaler", "autoscaler", "website", "priority/backlog", "language/en", "sig/docs", "priority/important-soon", "sig/release", "kind/documentation", "area/release-eng", "sig-release", "kubeadm", "area/github-management", "org", "prometheus", "help wanted", "component/scraping", "envoyproxy", "gateway", "containerd", "release", "nerdctl"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#144666: Inquiry regarding release timeline for kubectl binaries with golang.org/x/net >= v0.62.0

### Description

We are tracking container security vulnerability scans for our production container images that bundle the official `kubectl` standalone binary.

Currently, the `v1.37.x` release binaries (including `kubectl v1.37.3`) are compiled with `golang.org/x/net v0.57.0`, which flags the fol...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144666)

**Metadata:**
- Created: 2026-12-04
- Comments: 2
- State: open

### kubernetes/autoscaler#10786: Vulnerabilities in Cluster Autoscaler

## Security Scan Report

### Our internal security scan reports the following vulnerabilities in the Cluster Autoscaler (CA) images.

| Component          | Notice              | CVE            | Suggested Remediation                                                                       |
| --------...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10786)

**Metadata:**
- Created: 2026-12-04
- Comments: 2
- State: open

## Updates

### kubernetes/kubernetes#144660: kubectl create --edit ignores --windows-line-endings

### What happened?

`kubectl create --edit` documents and accepts `--windows-line-endings`, but the flag is never copied into `editor.EditOptions`. The editor always uses the OS-default line endings from `NewEditOptions` (`GOOS == windows`), so the flag has no effect.

`kubectl edit` and `kubectl ap...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144660)

**Metadata:**
- Created: 2026-12-04
- Comments: 2
- State: open

### kubernetes/kubernetes#144658: kube-scheduler: ghost-node double subtraction in pvcRefCountsDelta allows concurrent ReadWriteOncePod mounts

### What happened?

`kube-scheduler` can schedule **two active Pods concurrently using the same `ReadWriteOncePod` PersistentVolumeClaim** onto two different nodes, silently violating `ReadWriteOncePod` single-pod exclusivity without logging any error.

Specifically, after #139238 ("Optimize PVC ref...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144658)

**Metadata:**
- Created: 2026-12-04
- Comments: 4
- State: open

### kubernetes/kubernetes#144668: client-go informers: use contextual logging

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Only one controller must be changed, then we can enforce via the logcheck linter that components which support contextual logging set up their informer handlers as intended with a context-aware logger.

#### Whic...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144668)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144667: cri-client: close gRPC connections when validation fails

#### What type of PR is this?
/kind bug                                                                                                                                                                                                           
/sig node

#### What this PR does / why we need it:
The r...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144667)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144665: volume/nfs: fail fast instead of reporting "NFS started" on errors

#### What type of PR is this?

/kind flake
/sig storage

#### What this PR does / why we need it:

`run_nfs.sh` in the `volume/nfs` test image doesn't check if its startup steps work. If `mount -t nfsd`, `rpc.mountd`, `exportfs` or `rpc.nfsd` fails, it still prints "NFS started" and keeps running. T...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144665)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144664: Update link for User Case Studies in README

use CNCF case studies link instead

#### What type of PR is this?
/kind cleanup


#### What this PR does / why we need it:

 https://www.cncf.io/case-studies?_sft_lf-project=kubernetes is maintained by CNCF.

Or we may remove the adopters section here.

#### Which issue(s) this PR is related to:
see...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144664)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144663: Fix scheduler PVC reference counts for ghost nodes

#### Which issue(s) this PR is related to:

Fixes #144658

#### Special notes for your reviewer:

- Passed `go test ./pkg/scheduler/backend/cache -count=1`.
- Added four regression cases covering PVC reference counts when Pods are
  added to or removed from ghost nodes, and when nodes become live ag...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144663)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144662: Bump to otel v1.48.0

#### What type of PR is this?

/kind dependency

#### What this PR does / why we need it:

This bumps to the latest otel, including the latest grpc-gateway (which is safe to unpin, since its examples have been moved to a separate module with https://github.com/grpc-ecosystem/grpc-gateway/pull/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144662)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144661: kubectl: honor --windows-line-endings with create --edit

## Summary
- `kubectl create --edit` accepted `--windows-line-endings` but never applied it; the editor always used OS-default line endings
- Copy the flag into `EditOptions` in `CreateOptions.Complete`, matching `kubectl edit` / `apply edit-last-applied`
- Regression test asserts both `true` and `f...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144661)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144659: apimachinery: reject out-of-range integers in FromUnstructured

## What this PR does / why we need it

Fixes #144631

The `fromUnstructured` converter in `staging/src/k8s.io/apimachinery/pkg/runtime/converter.go` was silently wrapping out-of-range integer values instead of returning an error. For example:

```console
$ kubectl patch deploy web --type=strategic -...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144659)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144657: apiextensions: stop go-restful from keeping a regexp per CRD route

#### What type of PR is this?

/kind bug
/kind regression

#### What this PR does / why we need it:

kube-apiserver keeps about 50 KB of heap for every CRD version, and deleting the CRD does not free it. This is new in v1.38.

go-restful v3.14.0 caches the compiled regexp of every route path in a pa...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144657)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144655: Ban use of Quantity functions that expose inf.Dec

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

This is the first step in reducing the surface area of Quantity. The goal of this is to stop exposing the `inf.Dec` internals.

#### Which issue(s) this PR is related to:

#### Special notes for your reviewer:

#...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144655)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144654: fix flaking tests in feature CriProxy

What type of PR is this?

/kind flake
/sig node

What this PR does / why we need it:

1-Fix flaky [Feature:CriProxy] e2e_node specs that fail when they run right after one of two specs that leave the kubelet unable to start pods.

*CRI streaming list operations should handle streaming timeout return...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144654)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144653: [release-1.35] Bump golang.org/x/net to v0.62.0 and go directive to 1.26.0

#### What type of PR is this?

/kind dependency

#### What this PR does / why we need it:

Bumps `golang.org/x/net` from v0.56.0 to v0.62.0 on release-1.35, as on release-1.36 (#144424) and release-1.37 (#143802).

x/net v0.59.0 and later require Go 1.26, so this also bumps the `go` directive from 1...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144653)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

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

### kubernetes/website#60019: Deploy and Access the Kubernetes Dashboard - helm repo give 404

Documentation states
```bash
# Add kubernetes-dashboard repository
helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/
# Deploy a Helm Release named "kubernetes-dashboard" using the kubernetes-dashboard chart
helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kub...

🔗 [Link](https://github.com/kubernetes/website/issues/60019)

**Metadata:**
- Created: 2026-12-04
- Comments: 1
- State: open

### kubernetes/website#59983: Add decision diagram for debugging slow HPA reconciliation

Add the diagram Damien published in [https://github.com/kubernetes/kubernetes/issues/144403#issuecomment-7379391267](https://github.com/kubernetes/kubernetes/issues/144403#issuecomment-7379391267) to the HPA documentation. We will likely need to update it once the new metric proposed in https://gith...

🔗 [Link](https://github.com/kubernetes/website/issues/59983)

**Metadata:**
- Created: 2026-12-03
- Comments: 1
- State: open

### kubernetes/website#59991: Show the next 2 upcoming KubeCon events on the homepage

### Description


- Refresh data/events/kubecon.yaml; the listed Japan and North America 2026
  events have already ended.
- Match co-branded "Open Nexus China/India Featuring: ... KubeCon +
  CloudNativeCon ..." events so KubeCon China and India are listed.
- Keep all upcoming events in the data fi...

🔗 [Link](https://github.com/kubernetes/website/pull/59991)

**Metadata:**
- Created: 2026-12-04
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

### kubernetes/kubeadm#3344: CoreDNS logic is not using our idempotency.go helpers with retries

there is a problem here:

https://github.com/kubernetes/kubernetes/blob/f0132307ee038b6e54997192c237e006512948ea/cmd/kubeadm/app/phases/addons/dns/dns.go

in a few places it uses the apiclient.CreateOrUpdate and apiclient.CreateOrRetain, but we are not retrying various API calls.

we need to do the ...

🔗 [Link](https://github.com/kubernetes/kubeadm/issues/3344)

**Metadata:**
- Created: 2026-12-04
- Comments: 0
- State: open

### kubernetes/org#6872: Add members 2026-12-04

This PR:
- Fixes #6835
- Fixes #6856
- Fixes #6857
- Fixes #6860
- Fixes #6862
- Fixes #6868

🔗 [Link](https://github.com/kubernetes/org/pull/6872)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/org#6871: sig-network: add gateway-api-ai-leads team

Adds the `gateway-api-ai-leads` GitHub team (`bexxmodd`, `kflynn`, `nirrozenbaum`) under `sig-network` to stay in sync with `kubernetes-sigs/gateway-api` `OWNERS_ALIASES` (Ref kubernetes-sigs/gateway-api#5513).

All three members are already in `config/kubernetes-sigs/org.yaml`. Mirrors `gateway-api...

🔗 [Link](https://github.com/kubernetes/org/pull/6871)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### prometheus/prometheus#20711: scrape: classic histograms converted to NHCB get the timestamp of the following series

### What did you do?

Scraped classic histograms with explicit timestamps with `convert_classic_histograms_to_nhcb: true`.

### What did you expect to see?

Each converted NHCB sample has the timestamp of the classic histogram series it was built from.

### What did you see instead?

`NHCBParser` on...

🔗 [Link](https://github.com/prometheus/prometheus/issues/20711)

**Metadata:**
- Created: 2026-12-04
- Comments: 1
- State: open

### envoyproxy/gateway#10800: helm: Support serviceAccount annotations

*Description*:

The `gateway-helm` chart does not allow setting annotations on the `envoy-gateway` ServiceAccount. Annotations are already configurable on the Deployment, the pod, the Service and the certgen Job, but not on the ServiceAccount.

ServiceAccount annotations are the standard way to bind...

🔗 [Link](https://github.com/envoyproxy/gateway/issues/10800)

**Metadata:**
- Created: 2026-12-03
- Comments: 1
- State: open

### containerd/nerdctl: v2.4.3

## Changes
- Cherry-picks from `main` to `release/2.4` https://github.com/containerd/nerdctl/pull/5387
  - `nerdctl container`: Fix `--device-cgroup-rule` not to depend on the runtime-added default entries, and to accept `*` with crun on cgroup v1 (#5319, thanks to @TDnorthgarden)
  - `nerdctl container`: Do not set the default `net.ipv4.ip_unprivileged_port_start` sysctl on kernels without it (< 4.11) (#5361, thanks to @dingyiyi0226)
  - `nerdctl container`: Apply the default propagation to...

🔗 [Link](https://github.com/containerd/nerdctl/releases/tag/v2.4.3)

**Metadata:**
- Version: v2.4.3
- Published: 2026-12-04
- Prerelease: No


---

*This content was automatically collected on 2026-12-04 12:55:33*
