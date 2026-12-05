---
title: "Upstream Github - 2026-12-05"
description: "CNCF upstream activity from github"
pubDate: 2026-12-05
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "release", "issue", "kind/bug", "sig/scheduling", "sig/apps", "needs-triage", "wg/workload-aware-scheduling", "pr", "sig/cluster-lifecycle", "size/L", "area/kubeadm", "cncf-cla: yes", "needs-ok-to-test", "do-not-merge/release-note-label-needed", "needs-priority", "do-not-merge/needs-kind", "sig/api-machinery", "kind/feature", "release-note-none", "approved", "area/test", "kind/cleanup", "sig/storage", "kind/api-change", "sig/testing", "area/kubelet", "lgtm", "sig/node", "release-note", "size/XL", "do-not-merge/cherry-pick-not-approved", "size/M", "area/apiserver", "area/logging", "size/S", "sig/auth", "kind/flake", "size/XS", "do-not-merge/needs-sig", "ok-to-test", "cloud-provider-openstack", "autoscaler", "area/cluster-autoscaler", "area/vertical-pod-autoscaler", "triage/accepted", "kind/dependency", "area/provider/azure", "size/XXL", "tide/merge-method-squash", "kube-state-metrics", "kind/kep", "enhancements", "minikube", "language/ja", "area/localization", "website", "sig/docs", "prometheus", "help wanted", "component/scraping", "containerd", "exp/expert", "kind/experimental", "area/rootless", "nerdctl"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/autoscaler: addon-resizer-1.9.0

## What's Changed

* Upgraded third-party libraries to address known security vulnerabilities

🔗 [Link](https://github.com/kubernetes/autoscaler/releases/tag/addon-resizer-1.9.0)

**Metadata:**
- Version: addon-resizer-1.9.0
- Published: 2026-12-04
- Prerelease: No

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

### kubernetes/autoscaler#10791: E2E: Handle AKS kube-system PDBs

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
/kind regr...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10791)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10790: [cluster-autoscaler-release-1.36] azure: backport E2E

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

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10790)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10788: [cluster-autoscaler-release-1.35] azure: backport E2E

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

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10788)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/enhancements#6547: KEP-6546: Etcd Storage Pools

- One-line PR description: Introduces named etcd storage pools, defined in structured config, that built-in and CRDs are bound to, allowing for high-volume and high-churn resources to be moved off the main etcd cluster.


<!-- link to the k/enhancements issue -->
- Issue link: https://github.com/kub...

🔗 [Link](https://github.com/kubernetes/enhancements/pull/6547)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

## Updates

### kubernetes/kubernetes: v1.38.0-rc.0


See [kubernetes-announce@](https://groups.google.com/forum/#!forum/kubernetes-announce). Additional binary downloads are linked in the [CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md).

See the [CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md) for more details.





🔗 [Link](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.0)

**Metadata:**
- Version: v1.38.0-rc.0
- Published: 2026-12-04
- Prerelease: Yes

### kubernetes/kubernetes#144674: Pods created for an existing PodGroup after a PriorityClass change get a different priority and stay Pending

### What happened?

The priority admission plugin sets `spec.priority` on a PodGroup and on a Pod when the object is created. The Job controller creates a PodGroup before the first Pods of a Job and keeps using it for the Pods it creates later. If the Pod template has no `priorityClassName` and the ...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144674)

**Metadata:**
- Created: 2026-12-04
- Comments: 2
- State: open

### kubernetes/kubernetes#144680: Enhance DNS addon resilience via API retries

Summary
CoreDNS setup and upgrades had several direct API calls that could fail on transient API errors, including the initial ConfigMap read that has caused intermittent e2e flakes.

This change adds generic Get and Update helpers and a retry wrapper to idempotency.go, using kubeadm’s configured AP...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144680)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144679: Declarative APIs: Add declarative field dropping to registry

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it:

This is part of a series of changes to add declarative field dropping and in-use detection.

This registry support will be used by subsequent PRs to enable automatic field dropping of the form:

```
// +k8s:ifDis...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144679)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144678: core: migrate PV spec.volumeMode immutability to declarative validation

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144678)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144673: Automated cherry pick of #137534: kubelet/devicemanager: preserve in-flight reservations across allocatedDevices rebuilds

Cherry pick of #137534 onto `release-1.36`. The corresponding 1.37 backport is #142745.

When kubelet rebuilds its allocated-device list while the device plugin's `Allocate` RPC is still running, it can lose the reservation and assign the same device ID to a second pod. This backport keeps the reser...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144673)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144672: kube-controller-manager: unregister configz when Run returns

#### What type of PR is this?
/kind bug
/sig api-machinery

#### What this PR does / why we need it:
`Run` registers the controller manager's configuration in `/configz` before starting secure serving. It does not remove the entry when it returns, including when secure serving fails to start. The KC...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144672)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144671: kube-scheduler: unregister component config when Run returns

#### What type of PR is this?
/kind bug                                                                                                                                                                                                           
/sig scheduling

#### What this PR does / why we need it:...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144671)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144670: kube-apiserver: release the default informer name on config failure

#### What type of PR is this?
/kind bug                                                                                                                                                                                                           
/sig api-machinery

#### What this PR does / why we need ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144670)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144669: kube-controller-manager: avoid leaking informer names on setup failure

#### What type of PR is this?
/kind bug                                                                                                                                                                                                           
/sig api-machinery

#### What this PR does / why we need ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144669)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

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

### kubernetes/cloud-provider-openstack#3305: build(deps): bump golang.org/x/net from 0.59.0 to 0.62.0

/kind bug

**What this PR does / why we need it**:

Bumps `golang.org/x/net` from `v0.59.0` to `v0.62.0` (with minimal companion bumps to `x/term`, `x/crypto`, `x/sync`, and `x/text` via `go mod tidy`).

`govulncheck ./cmd/... ./pkg/...` reported reachable `golang.org/x/net/http2` vulnerabilities in...

🔗 [Link](https://github.com/kubernetes/cloud-provider-openstack/pull/3305)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/cloud-provider-openstack#3304: [cinder-csi-plugin] Fix race between Start and Stop of the gRPC server

**What this PR does / why we need it**:

`serve()` creates the `grpc.Server` only after `net.Listen` returns, while `Stop()` and `ForceStop()` use `s.server` directly. A `Stop()` call in that window dereferences a nil server. `TestServerReleaseWaitAfterStopCalling` hits this: it calls `Stop()` as so...

🔗 [Link](https://github.com/kubernetes/cloud-provider-openstack/pull/3304)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10796: [VPA] Bump module k8s.io/kubernetes to v1.38.0-rc.0 (master)

This PR contains the following updates:

| Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) |
|---|---|---|---|
| [k8s.io/kubernetes](https://redirect.github.com/kubernetes/kubernetes) | `v1.38.0-beta.0` → `v1.38....

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10796)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10795: [cluster-autoscaler-release-1.36] Bump golang.org/x/net to v0.57.0

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Bumps `golang.org/x/net` from v0.56.0 to v0.57.0 in `cluster-autoscaler/go.mod` and `cluster-autoscaler/apis/go.mod` on `cluster-autoscaler-release-1.36`.

#### Which issue(s) this PR fixes:

#### Special notes f...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10795)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10794: [cluster-autoscaler-release-1.35] Bump golang.org/x/net to v0.57.0

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Bumps `golang.org/x/net` from v0.56.0 to v0.57.0 in `cluster-autoscaler/go.mod` and `cluster-autoscaler/apis/go.mod` on `cluster-autoscaler-release-1.35`.

#### Which issue(s) this PR fixes:

#### Special notes f...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10794)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10793: [cluster-autoscaler-release-1.34] Bump golang.org/x/net to v0.57.0

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Bumps `golang.org/x/net` from v0.56.0 to v0.57.0 in `cluster-autoscaler/go.mod` and `cluster-autoscaler/apis/go.mod` on `cluster-autoscaler-release-1.34`.

#### Which issue(s) this PR fixes:

#### Special notes f...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10793)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kube-state-metrics#3251: fix(ci): lint pull request titles on pull_request

**What this PR does / why we need it:**

The "Lint pull request title" workflow has failed with `startup_failure` on every pull request since 2026-12-03 (the last run that started was on 2026-12-02 19:58 UTC). GitHub started blocking `pull_request_target` workflows by default on 2026-12-02 unless th...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/pull/3251)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kube-state-metrics#3250: feat(replicaset): add kube_replicaset_status_available_replicas

**What this PR does / why we need it:**

ReplicaSets report `status.availableReplicas`, the replicas that have been ready for at least `minReadySeconds`, but kube-state-metrics does not export it. The equivalent is exported for Deployments (`kube_deployment_status_replicas_available`), StatefulSets ...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/pull/3250)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24179: git: Add mailmap for contributor aliases

Group known author aliases in Git shortlogs without rewriting commit
history. Use the current Kubernetes Prow bot identity for commits from
the older Prow Robot addresses.

## Rules for grouping aliases and choosing a canonical email

- Merge aliases only when there is reliable evidence that they be...

🔗 [Link](https://github.com/kubernetes/minikube/pull/24179)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24178: download: Refactor preload downloads and simplify the missing-cache regression test

Simplify the test added in #24174:

- Extract the tarball download into downloadPreload, while keeping lock management, source selection, and preload state updates in Preload. This refactor does not change download behavior.
- Give each download test a fresh MINIKUBE_HOME without pre-creating the ca...

🔗 [Link](https://github.com/kubernetes/minikube/pull/24178)

**Metadata:**
- Created: 2026-12-04
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#60090: [ja] Translate docs/tasks/configure-pod-container/assign-resources/access-dra-device-metadata.md into Japanese

**This is a Feature Request**

<!-- Please only use this template for submitting feature/enhancement requests -->
<!-- See https://kubernetes.io/docs/contribute/start/ for guidance on writing an actionable issue description. -->

**What would you like to be added**
<!-- Describe as precisely as poss...

🔗 [Link](https://github.com/kubernetes/website/issues/60090)

**Metadata:**
- Created: 2026-12-05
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

### containerd/containerd#14716: zstd-encrypted layers (tar+zstd+encrypted) cannot be unpacked: no default stream processor, and imgcrypt sends it no decrypt payload

### Description

imgcrypt has produced `application/vnd.oci.image.layer.v1.tar+zstd+encrypted`
layers since containerd/imgcrypt#96 (2022), and `ctd-decoder` decrypts them
fine (it is compression-agnostic). But on the containerd side such a layer
cannot be unpacked, for two independent reasons:

**1....

🔗 [Link](https://github.com/containerd/containerd/issues/14716)

**Metadata:**
- Created: 2026-12-04
- Comments: 0
- State: open

### containerd/containerd#14714: Implement `aggregated` snapshotter to allow automatically switching snapshotters depending on image types and annotations

### What is the problem you're trying to solve

Currently there is no way to automatically choose the best snapshotter depending on image types and annotations.
e.g., to use EROFS images, the user needs to explicitly opt-in to the `erofs` snapshotter.
The story is same for eStargz, SOCI, etc. too.

...

🔗 [Link](https://github.com/containerd/containerd/issues/14714)

**Metadata:**
- Created: 2026-12-04
- Comments: 0
- State: open

### containerd/containerd#14712: erofs (snapshotter & differ): support running in user namespaces

### What is the problem you're trying to solve

The kernel-mode EROFS doesn't support running in user namespaces (`FS_USERNS_MOUNT`), and there seems no plan to support it in the foreseeable future.



### Describe the solution you'd like

Depend on `erofsfuse` as in `fuse-overlayfs` for  https://gi...

🔗 [Link](https://github.com/containerd/containerd/issues/14712)

**Metadata:**
- Created: 2026-12-04
- Comments: 0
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

*This content was automatically collected on 2026-12-05 05:57:45*
