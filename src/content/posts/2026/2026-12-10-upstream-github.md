---
title: "Upstream Github - 2026-12-10"
description: "CNCF upstream activity from github"
pubDate: 2026-12-10
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "triage/needs-information", "minikube", "kops", "release", "sig/scheduling", "needs-triage", "sig/node", "sig/network", "sig/cli", "pr", "release-note", "size/M", "cncf-cla: yes", "needs-priority", "sig/scalability", "area/apiserver", "sig/api-machinery", "size/L", "release-note-none", "needs-ok-to-test", "kind/cleanup", "sig/architecture", "kind/api-change", "kind/feature", "area/kubelet", "size/XXL", "approved", "area/code-generation", "size/XL", "lgtm", "wg/device-management", "area/kubectl", "size/S", "kind/failing-test", "sig/auth", "priority/important-longterm", "do-not-merge/release-note-label-needed", "sig/instrumentation", "kind/regression", "wg/workload-aware-scheduling", "area/test", "sig/testing", "do-not-merge/work-in-progress", "sig/storage", "cncf-cla: no", "language/ko", "area/localization", "website", "size/XS", "sig/docs", "kube-state-metrics", "area/cluster-autoscaler", "kind/documentation", "autoscaler", "area/provider/huaweicloud", "do-not-merge/invalid-owners-file", "area/artifacts", "sig/k8s-infra", "area/registry.k8s.io", "k8s.io", "node-problem-detector", "prometheus", "envoyproxy", "gateway", "containerd", "cncf", "stage/010-actionable", "prow-github-actions", "stage/040-covered-by-pr"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#144850: SELinux: "multiple SELinux labels found" rejects Pods with per-container seLinuxOptions on in-tree local PV, even when the volume does not support -o context and SELinux is Permissive

### What happened?

A Pod runs multiple containers that share the same in-tree `local` PersistentVolume (via a PVC). Each container sets a different `securityContext.seLinuxOptions.level` (different MCS category pair). kubelet refuses to mount the volume and the Pod is stuck in `ContainerCreating` /...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144850)

**Metadata:**
- Created: 2026-12-10
- Comments: 3
- State: open

### kubernetes/kubernetes#144848: [kube-proxy] Hardcoded --random-fully in v1.37 breaks ClusterIP on systems with iptables < 1.6.2 (e.g. CentOS 7) without documented breaking change

### What happened?

After upgrading to Kubernetes / K3s **v1.37**, `kube-proxy` (in both `iptables` and `ipvs` modes) fails to apply NAT rules on CentOS 7 (which ships with `iptables v1.4.21` and kernel `3.10.0`), causing all `ClusterIP` services to become unreachable.

In v1.36, `kube-proxy` dynami...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144848)

**Metadata:**
- Created: 2026-12-10
- Comments: 2
- State: open

### kubernetes/kube-state-metrics: v2.21.0 / 2026-12-09

## v2.21.0 / 2026-12-09

### Notes

This release contains breaking changes to the `--config` options file, to startup validation of command line options, and to the labels of several experimental metrics. Please read the `[CHANGE]` entries below before upgrading.

* The deprecated `custom_resource_config_file` key has been removed from the `--config` options file; use `custom_resource_state_config_file` instead. The options file is now decoded strictly: unknown keys and files with more tha...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/releases/tag/v2.21.0)

**Metadata:**
- Version: v2.21.0
- Published: 2026-12-09
- Prerelease: No

## Updates

### kubernetes/minikube#24225: Bug

### What Happened?

[dumpstate-stats.txt](https://github.com/user-attachments/files/36149484/dumpstate-stats.txt)
[bugreport-CypressPoint-BQ2A.250925.001-2026-11-24-11-03-11-dumpstate_log-7471.txt](https://github.com/user-attachments/files/36149486/bugreport-CypressPoint-BQ2A.250925.001-2026-11-24-1...

🔗 [Link](https://github.com/kubernetes/minikube/issues/24225)

**Metadata:**
- Created: 2026-12-10
- Comments: 3
- State: open

### kubernetes/kops#19162: Kops: Nodes communicate with nodes in different clusters when using shared VPC subnet

/kind bug

**1. What `kops` version are you running? The command `kops version`, will display
 this information.**
- 1.35

**2. What Kubernetes version are you running? `kubectl version` will print the
 version if a cluster is running or provide the Kubernetes version specified as
 a `kops` flag.**
...

🔗 [Link](https://github.com/kubernetes/kops/issues/19162)

**Metadata:**
- Created: 2026-12-09
- Comments: 0
- State: open

### kubernetes/kubernetes: v1.38.0-rc.1


See [kubernetes-announce@](https://groups.google.com/forum/#!forum/kubernetes-announce). Additional binary downloads are linked in the [CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md).

See the [CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md) for more details.





🔗 [Link](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.1)

**Metadata:**
- Version: v1.38.0-rc.1
- Published: 2026-12-10
- Prerelease: Yes

### kubernetes/kubernetes#144855: RunPlacementScorePlugins returns Success with nil placements on a canceled context, scheduler panics

### What happened?

`RunPlacementScorePlugins` (`pkg/scheduler/framework/runtime/framework.go`) runs its phases with `Parallelizer().Until`. Once the context is canceled, `Until` stops handing out work and reports nothing, so the function returns `Success` with zero-valued `PlacementPluginScores`, w...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144855)

**Metadata:**
- Created: 2026-12-10
- Comments: 1
- State: open

### kubernetes/kubernetes#144846: kubelet: syncLoop blocks in orphaned pod cleanup when a volume mount point does not respond

### What happened

On a node with orphaned pod directories (`/var/lib/kubelet/pods/<uid>` not known to the pod manager or the container runtime), the kubelet sync loop stopped entirely while the filesystem behind one of those volume mounts was unreachable.

The sync loop runs `HandlePodCleanups` syn...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144846)

**Metadata:**
- Created: 2026-12-10
- Comments: 2
- State: open

### kubernetes/kubernetes#144839: kubectl editor command parsing preserves empty arguments for repeated spaces and treats tabs as executable characters

### What happened?

The unquoted editor command parser treats repeated ASCII spaces and tabs differently:

| Editor value | Current parsed arguments |
| --- | --- |
| `code --wait` | `["code", "--wait"]` |
| `code  --wait` | `["code", "", "--wait"]` |
| `code<TAB>--wait` | one executable name contai...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144839)

**Metadata:**
- Created: 2026-12-09
- Comments: 2
- State: open

### kubernetes/kubernetes#144837: kubectl falls back to English for supported locales without an explicit codeset

### What happened?

With higher-priority locale variables unset, `LANG=fr_FR` selects the default English messages, whereas `LANG=fr_FR.UTF-8` selects the available French translations.

In the current master branch, `loadSystemLanguage` in `staging/src/k8s.io/kubectl/pkg/util/i18n/i18n.go` splits t...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144837)

**Metadata:**
- Created: 2026-12-09
- Comments: 2
- State: open

### kubernetes/kubernetes#144856: scheduler: return an error from RunPlacementScorePlugins on a canceled context

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`Parallelizer().Until` stops handing out work once the context is canceled and doesn't report it. `RunPlacementScorePlugins` then returned `Success` with nil placements, and the pod group algorithm panicked on a nil ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144856)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144854: apiserver/storage: add runtime metrics and background task hooks to store benchmarks

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144854)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144853: scheduler: record actual status in Sign extension point metric

#### What type of PR is this?

/kind bug
/sig scheduling

#### What this PR does / why we need it:

`SignPod` observes `scheduler_framework_extension_point_duration_seconds{extension_point="Sign"}` in a deferred function that reads an outer `status *fwk.Status`. The plugin loop declared `fragments, ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144853)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144852: Export adding and removing pods in snapshot outside of mutation session

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144852)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144851: golangci-lint: drop unused exceptions

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

This removes unused linting exceptions.

These are all obsolete, whether through code changes since they were added, linter improvements, or because they were always unnecessary (for example the Conditions field ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144851)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144849: Warn about invalid Service and ServiceCIDR conditions

#### What type of PR is this?

/kind feature
/sig network
/sig api-machinery

#### What this PR does / why we need it:

Service and ServiceCIDR writes currently accept invalid status conditions without warning. Return API warnings for new or changed conditions that fail the existing `metav1.Conditio...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144849)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144847: kubelet: avoid stat() on orphaned pod volume mounts

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`HandlePodCleanups` runs synchronously in the kubelet sync loop. For every orphaned pod it calls `cleanupOrphanedPodDirs`, and for every orphaned pod cgroup `cleanupOrphanedPodCgroups`. Both call `podVolumesExi...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144847)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144845: Declarative APIs: Add declarative field dropping generator

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it:

This is part of a series of changes to add declarative field dropping and in-use detection.

1. [Add field dropping to scheme](https://github.com/kubernetes/kubernetes/pull/144679)
1. [Add field dropping to strat...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144845)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144844: strategicpatch: return an error instead of panicking on a null list element

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

A strategic merge patch whose list starts with a null element panics in `sliceElementType`. `reflect.TypeOf(nil)` returns nil, so `prevType` stays nil and `prevType.Kind()` is called on a nil interface. A null elemen...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144844)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144843: Declarative APIs: Add declarative field dropping to strategies

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it:

This is part of a series of changes to add declarative field dropping and in-use detection.

1. [Add field dropping to scheme](https://github.com/kubernetes/kubernetes/pull/144679)
1. Add field dropping to strate...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144843)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144841: DRA kubelet plugin: prevent race on registration server status

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144841)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144840: Copy container log before renaming during rotation

 What type of PR is this?

/kind bug

 What this PR does / why we need it:

Copies the container log file to a temporary file (`<rotated>.tmp`) before renaming it in `rotateLatestLog`, cleans up the temporary file after rotation, and falls back to restoring from the temporary copy if `ReopenContaine...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144840)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144838: kubectl: create autoscale HPA in target resource namespace

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

when running the `kubectl autoscale -f <manifest>` without `-n`, the builder loads target object from namespace specified in the manifest (`info.Namespace`) but `AutoscaleOptions.Run` and `handleHPA` always create th...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144838)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144836: client-go: fix BenchmarkSharedIndexInformer hang

The benchmark never synced because WatchListClient is GA and the fake watcher sends no initial events bookmark. Mark the fake client as not supporting watch list semantics so the reflector falls back to using list.

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144836)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144835: apiserver: do not extend KMSv2 write DEK expiration when plugin is un…

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

When the KMSv2 plugin reports an unhealthy status (`StatusResponse.Healthz != "ok"`) but returns a structurally valid `KeyID`, `isKMSv2ProviderHealthyAndMaybeRotateDEK` records the health error yet still calls ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144835)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144834: component-base/metrics: don't log an error when no label allow-list is set

#### What type of PR is this?

/kind bug
/kind regression

#### What this PR does / why we need it:

Since v1.36, kube-apiserver, kube-scheduler and kube-controller-manager log this at error level on every start, including with default flags:

```
E1209 16:13:33.509178       1 options.go:205] The ma...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144834)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144833: kubectl: restore only the pod template on rollout undo

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`kubectl rollout undo` for StatefulSets and DaemonSets sent the ControllerRevision data to the API server as is, so any field in it besides the pod template was applied to the live object. This builds the rollback pa...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144833)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144831: scheduler: record FailedAncestor on PodGroup and Pod scheduled results

#### What type of PR is this?

/kind feature
/sig scheduling
/wg workload-aware-scheduling

#### What this PR does / why we need it:

Records `failedAncestor *fwk.EntityKey` (exposed via `FailedAncestor() *fwk.EntityKey`) on `PodGroupScheduledResult` and `PodScheduledResult` during `completeComposit...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144831)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144830: kubelet: prune orphaned container logs after restart recovery

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

When the container runtime loses a pod's container records, kubelet recovers the restart count from the log directory. Repeated recoveries can leave logs from older attempts on disk and increase node disk usage.

Aft...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144830)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144829: Fix RWX NodeExpandVolume loop when PV capacity exceeds allocatedResources

# Suggested upstream PR body

**Not posted anywhere.** Paste into GitHub when ready.

Follow https://www.kubernetes.dev/docs/guide/pull-requests/ when opening:
CLA signed; small single-purpose PR; tests included; release-note filled;
no GitHub keywords/`@mentions` in commit messages; `/hold` until r...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144829)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/website#60579: [ko] Update content/ko/docs/concepts/storage/persistent-volumes.md

**This is a Feature Request**

**What would you like to be added**

Update the Korean translation of `content/ko/docs/concepts/storage/persistent-volumes.md` to match the latest English version.

**Website Link**

- Korean: https://kubernetes.io/ko/docs/concepts/storage/persistent-volumes/
- English...

🔗 [Link](https://github.com/kubernetes/website/issues/60579)

**Metadata:**
- Created: 2026-12-10
- Comments: 1
- State: open

### kubernetes/website#60531: [ko] Translate content/en/docs/tasks/administer-cluster/kubeadm/kubeadm-reconfigure.md into Korean

**This is a Feature Request**

**What would you like to be added**

Translate `content/en/docs/tasks/administer-cluster/kubeadm/kubeadm-reconfigure.md` into Korean.

- English: https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-reconfigure/

**Why is this needed**

This page is not ...

🔗 [Link](https://github.com/kubernetes/website/issues/60531)

**Metadata:**
- Created: 2026-12-09
- Comments: 1
- State: open

### kubernetes/website#60578: Add tiny-li to sig-docs-zh-owners

Add tiny-li to sig-docs-zh-owners and sig-docs-zh-reviewers

Application related links: https://github.com/kubernetes/org/pull/6884

Thanks!

/cc @my-git9 @tengqm 

🔗 [Link](https://github.com/kubernetes/website/pull/60578)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10824: docs(ca): note that the force-delete flags have no effect on providers without forced deletion

#### What type of PR is this?

/kind documentation

#### What this PR does / why we need it:

`--force-delete-failed-nodes` and `--force-delete-unregistered-nodes` only do something on providers that implement `NodeGroup.ForceDeleteNodes`. When a provider returns `ErrNotImplemented`, for example AWS...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10824)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10823: [cluster-autoscaler-release-1.36] fix(ca): don't abort the autoscaling loop when a node group's size can't be fixed

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Backport of https://github.com/kubernetes-sigs/cluster-autoscaler/pull/343 to `cluster-autoscaler-release-1.36`. The cherry-pick bot works from `master`, which no longer carries the core, so this is opened by hand.

...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10823)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10822: [cluster-autoscaler-release-1.35] fix(ca): don't abort the autoscaling loop when a node group's size can't be fixed

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Backport of https://github.com/kubernetes-sigs/cluster-autoscaler/pull/343 to `cluster-autoscaler-release-1.35`. The cherry-pick bot works from `master`, which no longer carries the core, so this is opened by hand.

...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10822)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10821: huaweicloud: query the ASG flavor by ID instead of listing every flavor

#### What type of PR is this?
/kind bug
#### What this PR does / why we need it:
The HuaweiCloud ECS `ListFlavors` API returns a single page (`limit` defaults
to 1000) and the provider never asked for a second one. `getAsgTemplate` called
it once and matched the ASG's `flavorRef` against that p...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10821)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/k8s.io#10302: add bavarianbidi to resource-state-metrics

**What this PR does / why we need it**:

Adding myself to be able to approve image promotion for `resource-state-metrics` from the staging registry.

With https://github.com/kubernetes-sigs/resource-state-metrics/pull/194 I'm moving from `reviewer` to `approver`
Also related: https://github.com/kube...

🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10302)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No

### kubernetes/node-problem-detector#1408: Disk metrics grow indefinitely on nodes with short-lived block devices

On nodes running workloads that frequently create and tear down temporary block devices (such as sandboxes, microVMs), the disk stats collector with `disk.includeRootBlk` or `disk.includeAllAttachedBlk` enabled collects I/O metrics for every temporary device returned by `lsblk` and never clears remo...

🔗 [Link](https://github.com/kubernetes/node-problem-detector/issues/1408)

**Metadata:**
- Created: 2026-12-09
- Comments: 0
- State: open

### prometheus/prometheus: 3.13.7 / 2026-12-09

- [BUGFIX] Container images: Set `--platform` on per-arch Docker builds so non-amd64 images build and publish properly. #19437


🔗 [Link](https://github.com/prometheus/prometheus/releases/tag/v3.13.7)

**Metadata:**
- Version: v3.13.7
- Published: 2026-12-09
- Prerelease: No

### envoyproxy/gateway: v1.10.1

# Release Announcement

Check out the [v1.10.1 release announcement](https://gateway.envoyproxy.io/news/releases/notes/v1.10.1/) to learn more about the release.

## What's Changed
* [release-1.10]: bump the actions group across 1 directory with 5 updates by @dependabot[bot] in https://github.com/envoyproxy/gateway/pull/10553
* [release-1.10]: bump the actions group across 1 directory with 2 updates by @dependabot[bot] in https://github.com/envoyproxy/gateway/pull/10589
* [release-1.10]: bump th...

🔗 [Link](https://github.com/envoyproxy/gateway/releases/tag/v1.10.1)

**Metadata:**
- Version: v1.10.1
- Published: 2026-12-10
- Prerelease: No

### envoyproxy/gateway: v1.9.5

# Release Announcement

Check out the [v1.9.5  release announcement](https://gateway.envoyproxy.io/news/releases/notes/v1.9.5) to learn more about the release.

🔗 [Link](https://github.com/envoyproxy/gateway/releases/tag/v1.9.5)

**Metadata:**
- Version: v1.9.5
- Published: 2026-12-10
- Prerelease: No

### envoyproxy/gateway#10882: Updates to Secrets referenced in `Gateway.spec.tls` don't trigger a reconcile

## Description

When a Secret referenced in `Gateway.spec.tls` is updated, Envoy Gateway doesn't seem to reconcile. Envoy keeps using the previous certificate data until another watched resource changes. As a workaround, we are currently considering running a small controller that touches a watched ...

🔗 [Link](https://github.com/envoyproxy/gateway/issues/10882)

**Metadata:**
- Created: 2026-12-09
- Comments: 0
- State: open

### containerd/containerd#14740: Consider polling for memory events instead of inotify

### What is the problem you're trying to solve

There are a few previous reports of containerd taking up a lot of inotify instances, #14650. Linux defaults are as noted there 128, and a few distros raises that to higher numbers. While raising the number of inotify instances will fix this on a given ...

🔗 [Link](https://github.com/containerd/containerd/issues/14740)

**Metadata:**
- Created: 2026-12-09
- Comments: 1
- State: open

### cncf/prow-github-actions#798: Support commands in the issue and pull request body

**Is your feature request related to a problem? Please describe.**

Commands are only read from newly created comments. A command written in the description of an issue or a pull request is ignored:

- Every command handler reads `context.payload.comment?.body`, and `handleIssueComment` only acts on...

🔗 [Link](https://github.com/cncf/prow-github-actions/issues/798)

**Metadata:**
- Created: 2026-12-10
- Comments: 1
- State: open

### cncf/prow-github-actions#797: Support DCO check and the /check-dco command (Prow dco plugin)

**Is your feature request related to a problem? Please describe.**

Many CNCF projects require every commit to carry a `Signed-off-by` trailer (DCO), and this repository does too (`docs/contributing.md`). The action has nothing for it today:

- No handler inspects the commits of a pull request for a...

🔗 [Link](https://github.com/cncf/prow-github-actions/issues/797)

**Metadata:**
- Created: 2026-12-10
- Comments: 2
- State: open

### cncf/prow-github-actions#796: Support maintaining do-not-merge/work-in-progress (Prow wip plugin)

**Is your feature request related to a problem? Please describe.**

The merge gate already blocks on `do-not-merge/work-in-progress`: the default `tide.missing_labels` is `[do-not-merge/*, needs-rebase, hold]`. But nothing maintains that label:

- No handler adds or removes it based on the state of ...

🔗 [Link](https://github.com/cncf/prow-github-actions/issues/796)

**Metadata:**
- Created: 2026-12-10
- Comments: 2
- State: open

### cncf/prow-github-actions#799: feat: maintain do-not-merge/work-in-progress (wip plugin)

Add a `pull_request` handler modelled on Prow's wip plugin that keeps
`do-not-merge/work-in-progress` in sync: it is added to a draft or a pull
request whose title matches `(?i)^\W?WIP\W`, and removed once the pull
request is neither. The default `tide.missing_labels` (`do-not-merge/*`)
then blocks ...

🔗 [Link](https://github.com/cncf/prow-github-actions/pull/799)

**Metadata:**
- Created: 2026-12-10
- Comments: undefined
- State: open
- Draft: No


---

*This content was automatically collected on 2026-12-10 12:55:53*
