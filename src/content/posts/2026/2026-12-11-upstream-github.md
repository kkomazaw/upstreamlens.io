---
title: "Upstream Github - 2026-12-11"
description: "CNCF upstream activity from github"
pubDate: 2026-12-11
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "sig/node", "needs-triage", "sig/api-machinery", "pr", "sig/network", "area/kubelet", "sig/scheduling", "area/kube-proxy", "area/apiserver", "area/kubectl", "area/cloudprovider", "sig/storage", "size/M", "release-note-none", "sig/auth", "sig/cli", "cncf-cla: yes", "sig/instrumentation", "sig/architecture", "do-not-merge/cherry-pick-not-approved", "area/code-generation", "sig/cloud-provider", "needs-priority", "area/dependency", "kind/regression", "wg/device-management", "kind/cleanup", "size/L", "needs-ok-to-test", "approved", "area/test", "sig/testing", "lgtm", "kind/api-change", "area/code-organization", "release-note", "kind/feature", "sig/apps", "kind/flake", "size/S", "kind/documentation", "size/XS", "ok-to-test", "do-not-merge/work-in-progress", "do-not-merge/needs-kind", "area/ipvs", "do-not-merge/release-note-label-needed", "area/cluster-autoscaler", "area/provider/azure", "triage/accepted", "autoscaler", "needs-rebase", "area/infra", "sig/k8s-infra", "k8s.io", "sig/contributor-experience", "area/access", "area/groups", "do-not-merge/hold", "area/artifacts", "area/terraform", "area/infra/gcp", "area/registry.k8s.io", "priority/important-longterm", "kops", "language/ja", "website", "sig/docs", "kind/kep", "enhancements", "prometheus", "release", "containerd"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/autoscaler#10852: chore: update Azure/skewer to v2.1.10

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

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10852)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10826: azure: bump cloud-provider-azure to 1.37.6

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

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10826)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#60701: [ja] Update content/ja/docs/concepts/services-networking/service.md

The Japanese translation of the Service concept page has fallen behind the English version. I would like to update it to match the current English page.

Differences I found:

- Missing guidance to the canary deployment tutorial
- Service naming requirements: RFC 1035 -> RFC 1123, and the section on...

🔗 [Link](https://github.com/kubernetes/website/issues/60701)

**Metadata:**
- Created: 2026-12-11
- Comments: 1
- State: open

### kubernetes/enhancements#6573: KEP-3157: mark WatchList KEP as implemented

update KEP-3157's status to implemented.

is there anything else we need to do after promoting the feature to ga? 
do we need to remove the fg at some point in the future?

xref: https://github.com/kubernetes/enhancements/issues/3157

close https://github.com/kubernetes/enhancements/issues/31...

🔗 [Link](https://github.com/kubernetes/enhancements/pull/6573)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/enhancements#6570: KEP-4412: update kep for GA in v1.39

- One-line PR description: Update KEP latest milestone and GA milestone to `v1.39`.
- Issue link: https://github.com/kubernetes/enhancements/issues/4412

/sig auth node
/assign @liggitt


🔗 [Link](https://github.com/kubernetes/enhancements/pull/6570)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/enhancements#6564: KEP-6356: publishing ktesting completed

- One-line PR description: KEP is completed

- Issue link: https://github.com/kubernetes/enhancements/issues/6356


🔗 [Link](https://github.com/kubernetes/enhancements/pull/6564)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### prometheus/prometheus: 3.17.0 / 2026-12-10


### TL;DR

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/b6bc79e7-01ce-4c2a-90b9-d653125f5e2f" />
<img width="3200" height="1800" alt="image" src="https://github.com/user-attachments/assets/81880ca2-458b-49fb-ac11-d2755297e8c9" />

### CHANGELOG

- [SECURITY] Build: Bump Go to 1.26.10 (CVE-2026-111943). #20156
- [SECURITY] Dependencies: Bump `golang.org/x/net` to v0.62.0 (CVE-2026-78661 / GO-2026-6860, CVE-2026-97045 / GO-2026-6866). #20211...

🔗 [Link](https://github.com/prometheus/prometheus/releases/tag/v3.17.0)

**Metadata:**
- Version: v3.17.0
- Published: 2026-12-11
- Prerelease: No

## Updates

### kubernetes/kubernetes#144877: kubelet: after a node reboot, pods fail "services have not yet been read at least once" and wait out the restart back-off

### What happened?

After every node reboot, DaemonSet pods (Cilium agent, konnectivity-agent) fail their first start and then wait out the restart back-off:

```
Failed   Error: services have not yet been read at least once, cannot construct envvars
BackOff  Back-off restarting failed container kon...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144877)

**Metadata:**
- Created: 2026-12-11
- Comments: 1
- State: open

### kubernetes/kubernetes#144876: kubelet rejects running pods with OutOfcpu after restart when the container runtime fails during the first PLEG relist (terminal pods counted as active)

### What happened?

After a kubelet restart, the kubelet re-admitted the pods already bound to the node and rejected 11 of them with `OutOfcpu`. All 11 were running fine before the restart. The rejected pods were killed and their controllers recreated them.

The node was not short of CPU. The pods t...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144876)

**Metadata:**
- Created: 2026-12-11
- Comments: 1
- State: open

### kubernetes/kubernetes#144865: CRD terminating race condition

### What happened?

CRD can get stuck terminating for 2 minutes. CRDFinalizer.sync returns nil on status update conflict with the comment `deleted or changed in the meantime, we'll get called again`. However `updateCustomResourceDefinition`  ignores updates that only changed the terminating conditio...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144865)

**Metadata:**
- Created: 2026-12-10
- Comments: 2
- State: open

### kubernetes/kubernetes#144883: Automated cherry pick of #144757: Bump golang.org/x/sys to v0.50.0 so ppc64le PIE binaries start again

Cherry pick of #144757 on release-1.36.

#144757: Bump golang.org/x/sys to v0.50.0 so ppc64le PIE binaries start again

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

Note: the go.mod/go...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144883)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144882: Add behavioral tests for apiserver_requested_deprecated_apis

#### What type of PR is this?

/kind cleanup
/sig instrumentation

#### What this PR does / why we need it:

This PR adds behavioral unit tests for `apiserver_requested_deprecated_apis` by exercising `MonitorRequest()` and comparing the exported metric against expected Prometheus samples.

...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144882)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144881: Don't export pkg/scheduler/metrics.InitMetrics



<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144881)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144880: Automated cherry pick of #144757: Bump golang.org/x/sys to v0.50.0 so ppc64le PIE binaries start again

Cherry pick of #144757 on release-1.37.

#144757: Bump golang.org/x/sys to v0.50.0 so ppc64le PIE binaries start again

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

Note: the go.mod/go...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144880)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144879: test: cover dry-run Deployment status updates

#### What type of PR is this?
/kind cleanup
/sig api-machinery

#### What this PR does / why we need it:
Add focused integration coverage for dry-run PATCH and UPDATE on the Deployment `/status` subresource. Both tests check that the response reflects the requested replica count and that a subsequen...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144879)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144878: api/resource: remove validation import for pool name limit

#### What type of PR is this?
/kind cleanup
/area code-organization
/sig api-machinery

#### What this PR does / why we need it:
Remove the direct import of `k8s.io/apimachinery/pkg/util/validation` from the v1, v1beta1, and v1beta2 resource API types. Define `PoolNameMaxLength` as `const PoolNameMa...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144878)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144875: Log unmanaged attach/detach nodes and annotation removal

#### What type of PR is this?
/kind feature
/sig storage

#### What this PR does / why we need it:
Log at V(2) when a node is not managed by the attach/detach controller during startup population and subsequent node additions, without repeating the message on initial informer list events or periodic...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144875)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144874: Warn about client certificate validity in kubectl

#### What type of PR is this?
/kind feature
/sig cli
/sig auth

#### What this PR does / why we need it:
Warn on stderr when kubectl loads a static client leaf certificate that has expired or is not yet valid. Continue normal authentication and preserve the original command's output and exit status....

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144874)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144873: kubelet: keep ClusterTrustBundle anchor ordering stable per manager

#### What type of PR is this?

/kind bug
/kind flake

#### What this PR does / why we need it:

`normalizeTrustAnchors` currently calls global `rand.Shuffle` on every invocation, so cache invalidations (such as initial `AddFunc` events after `LazyInformerManager` sync or 5-minute TTL expirations) ch...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144873)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144872: scheduler: log when no profile handles the default scheduler name

#### What type of PR is this?
/kind feature

#### What this PR does / why we need it:
If no scheduler profile is named `default-scheduler` (for example, the default profile was renamed), Pods that don't set `spec.schedulerName` stay Pending and kube-scheduler logs nothing about it. This adds a singl...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144872)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144871: Update the command in client-go/in-cluster-client-configuration README file to match expected behavior

The `kubectl run ...` command creates a Pod, so there is no Deployment named demo created. This would cause `kubectl delete deployment demo` command to fail.

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines:...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144871)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144870: scheduler: VolumeBinding - filter unrelated bound PVs in PreFilter instead of for every node

#### What type of PR is this?

/kind cleanup
/sig scheduling
/sig storage

#### What this PR does / why we need it:
When scheduling a pod with unbound `WaitForFirstConsumer` PVCs, `VolumeBinding` iterates over all PVs in the requested storage class for each PVC on each candidate node, including PVs ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144870)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144869: kubelet: emit PodsAPI watch events on label and annotation updates

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Kubelet's `PodsAPI` `WatchPods` stream receives notifications exclusively through `statusManager.updateStatusInternal`. When a user or controller updates only `metadata.labels` or `metadata.annotations` on a running ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144869)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144868: kubelet: reconcile newly created Node if mutated during registration

#### What type of PR is this?

/kind cleanup
/sig node

#### What this PR does / why we need it:

During `tryRegisterWithAPIServer`, kubelet currently runs `reconcileInitialNodeWithExistingNode` only when `Nodes().Create()` hits the existing-node path (`AlreadyExists`), and skips reconciliation when...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144868)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144867: Requeue on conflict since terminating-only updates don't sync

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144867)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144866: kubelet: document and test Create-before-Get node registration sequence

#### What type of PR is this?

/kind cleanup
/sig node

#### What this PR does / why we need it:

Documents and tests that kubelet intentionally attempts `Nodes().Create()` before `Nodes().Get()` during node registration (`tryRegisterWithAPIServer`), and only falls back to `Get()` when `Create()` re...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144866)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144864: kube-controller-manager: reject --concurrent-*-syncs values below 1

#### What this PR does / why we need it

Ten controller options expose a `--concurrent-*-syncs` flag, but their `Validate()` only checks for a nil receiver. `0` or a negative value is accepted, and the controller then starts with no workers: it logs its start line and never processes anything, with ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144864)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144863: golangci-lint: clean up gocritic exclusions

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

A number of `gocritic` linters are disabled, but considered helpful with very few remaining instances. This fixes a number of those, using `golangci-lint`’s automated fixing (`--fix`) when possible, with a new op...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144863)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144862: client-go/tools/record: Add WithMaxQueuedEvents BroadcasterOption

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144862)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144860: Test removal of special casing for rwx expansion

Just testing a CLA channge. Ignore the PR.

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144860)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/k8s.io#10315: patch the fastly ci vcl configuration

Fix a bug with fastly ci cache keys

🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10315)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/k8s.io#10314: groups: add slack-admins alert group for Tempelis

**What this PR does / why we need it**:

This adds slack-admins@kubernetes.io as a second alert recipient when Tempelis fails to apply Slack config changes. The existing sig-contribex-leads@ alert remains in place.


🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10314)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/k8s.io#10307: oci-proxy: bump prod to v20261210-v0.8.2

Bump production registry.k8s.io (oci-proxy) to v20261210-v0.8.2.

🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10307)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kops#19174: chore: remove unused dead code across core kOps packages

## Summary

Tracking issue for removing dead code (unused packages, files, types, methods, functions, and constants with zero callers across the repository) across core, cloud-provider-agnostic kOps packages.

All cloud provider packages are excluded from this effort. Each PR touches a disjoint set ...

🔗 [Link](https://github.com/kubernetes/kops/issues/19174)

**Metadata:**
- Created: 2026-12-11
- Comments: 1
- State: open

### kubernetes/website#60602: Updates v1.37 hugo.toml for release v1.38

<!--
 Hello!

 PLEASE title the FIRST commit appropriately, so that if you squash all
 your commits into one, the combined commit message makes sense.
 For overall help on editing and submitting pull requests, visit:
  https://kubernetes.io/docs/contribute/suggesting-improvements/

 Use the default ...

🔗 [Link](https://github.com/kubernetes/website/pull/60602)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#60601: Update patch versions in hugo.toml for v1.38

<!--
 Hello!

 PLEASE title the FIRST commit appropriately, so that if you squash all
 your commits into one, the combined commit message makes sense.
 For overall help on editing and submitting pull requests, visit:
  https://kubernetes.io/docs/contribute/suggesting-improvements/

 Use the default ...

🔗 [Link](https://github.com/kubernetes/website/pull/60601)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### containerd/containerd#14748: [Feature request] EROFS snapshotter: passthrough for EROFS layer mount options (inode_share / domain_id) — currently hardcoded

### What is the problem you're trying to solve

The EROFS snapshotter hardcodes EROFS layer mount options to
  ["ro", "loop"] in createErofsMount()
  (plugins/snapshots/erofs/erofs.go), so no EROFS mount options can be
  configured — unlike the overlay part, which has ovl_mount_options.
  Kernel 7.0...

🔗 [Link](https://github.com/containerd/containerd/issues/14748)

**Metadata:**
- Created: 2026-12-11
- Comments: 0
- State: open


---

*This content was automatically collected on 2026-12-11 13:37:58*
