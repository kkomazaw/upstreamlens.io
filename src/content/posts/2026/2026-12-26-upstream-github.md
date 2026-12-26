---
title: "Upstream Github - 2026-12-26"
description: "CNCF upstream activity from github"
pubDate: 2026-12-26
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "sig/api-machinery", "needs-triage", "sig/node", "kind/flake", "sig/apps", "wg/device-management", "pr", "area/kubectl", "size/L", "sig/cli", "cncf-cla: yes", "needs-ok-to-test", "do-not-merge/release-note-label-needed", "needs-priority", "do-not-merge/needs-kind", "area/kubelet", "release-note", "size/M", "sig/architecture", "kind/regression", "sig/scheduling", "release-note-none", "area/test", "sig/instrumentation", "sig/testing", "size/S", "do-not-merge/cherry-pick-not-approved", "sig/auth", "sig/storage", "kind/cleanup", "sig/autoscaling", "area/e2e-test-framework", "area/cluster-autoscaler", "cncf-cla: no", "size/XS", "autoscaler", "ok-to-test", "area/dependency", "area/provider/azure", "area/provider/digitalocean", "area/provider/gce", "area/provider/oci", "area/provider/huaweicloud", "language/ja", "website", "containerd", "release", "overlaybd"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## Updates

### kubernetes/kubernetes#145377: apiserver upgradeaware logs ERROR "Error proxying data from client to backend" on routine client disconnects (EOF, reset, websocket 1006)

### What happened?

When a kubectl exec/attach/port-forward/logs-style upgraded connection ends abnormally, the apiserver logs at ERROR from `staging/src/k8s.io/apimachinery/pkg/util/proxy/upgradeaware.go` (client-to-backend copy; only "use of closed network connection" is filtered):

```
"Error pro...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145377)

**Metadata:**
- Created: 2026-12-26
- Comments: 1
- State: open

### kubernetes/kubernetes#145376: kubelet logs ERROR "Partial failure issuing cadvisor.ContainerInfoV2" (RecentStats: unable to find data in memory cache) for newly started pods

### What happened?

kubelet logs at ERROR for a case its own comment calls best-effort:

```
"Partial failure issuing cadvisor.ContainerInfoV2" err="partial failures: [\"/kubepods.slice/kubepods-burstable.slice/kubepods-burstable-pod<uid>.slice\": RecentStats: unable to find data in memory cache]"
`...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145376)

**Metadata:**
- Created: 2026-12-26
- Comments: 2
- State: open

### kubernetes/kubernetes#145375: kubelet logs "Could not determine if subPath exists" for non-root pods subPath-mounting a projected file (fs.protected_symlinks)

### What happened?

For any pod that runs as a non-root user and subPath-mounts a file from a projected volume, kubelet logs this on every container start, with no error attached:

```
"Could not determine if subPath exists, will not attempt to change its permissions" path=".../volumes/kubernetes.io...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145375)

**Metadata:**
- Created: 2026-12-26
- Comments: 2
- State: open

### kubernetes/kubernetes#145364: [Flaking Test] [sig-apps] k8s.io/kubernetes/test/integration/controllermanager: goroutine leak from TestLeaderElectionReleaseOnCancel

### Which jobs are flaking?

`pull-kubernetes-integration`, in 4 of 411 runs of this package from 2026-12-17 to 2026-12-25:

- https://prow.k8s.io/view/gs/kubernetes-ci-logs/pr-logs/pull/145356/pull-kubernetes-integration/2136395030472953856
- https://prow.k8s.io/view/gs/kubernetes-ci-logs/pr-logs/p...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145364)

**Metadata:**
- Created: 2026-12-25
- Comments: 1
- State: open

### kubernetes/kubernetes#145358: resourceclaim controller: PodGroup and its pods don't recover when a generated ResourceClaim is deleted

### What happened?

I deleted a ResourceClaim that was generated for a PodGroup. The controller created a new one, but the PodGroup and its pods didn't recover:

1. **The existing pods stay Pending.** Their status still has the name of the deleted claim, also after the new one exists, so they can't ...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145358)

**Metadata:**
- Created: 2026-12-25
- Comments: 1
- State: open

### kubernetes/kubernetes#145378: kubectl set env: count removals and validate before patching

Fixes a defect in `EnvOptions.RunEnv` (`staging/src/k8s.io/kubectl/pkg/cmd/set/set_env.go`).

What was wrong: the "at least one environment variable must be provided" check ran inside the patch loop, after the first `Patch` call, and only considered `env` and `o.envArgs`. A removal-only invocation u...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145378)

**Metadata:**
- Created: 2026-12-26
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145374: kubelet: hide --manifest-url-header values in flag log and /flagz

#### What type of PR is this?

/kind bug
/sig node

#### What this PR does / why we need it:

The kubelet shows the value of `--manifest-url-header` in plain text in the flags it logs at startup with `-v=1` or higher, and in `/flagz`. The value can be a credential, such as a bearer token:

```
$ kub...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145374)

**Metadata:**
- Created: 2026-12-26
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145373: kubelet: restart containers after the RuntimeClass was deleted

#### What type of PR is this?

/kind bug
/kind regression
/sig node

#### What this PR does / why we need it:

If you delete a RuntimeClass while a pod still uses it, the kubelet can't restart the pod's containers anymore, even though the sandbox is still running. This broke in v1.30 with #123909.

...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145373)

**Metadata:**
- Created: 2026-12-26
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145372: scheduler: fix PodGroupPostFilter error backoff accounting

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145372)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145370: test/integration/metrics: wait for the KCM metric in the native histogram test

#### What type of PR is this?

/kind flake
/sig instrumentation

#### What this PR does / why we need it:

`TestControllerManagerNativeHistogramMetrics` scrapes the kube-controller-manager once, as soon as `/healthz` is ok. The cronjob controller registers its metric when it is built, and that can h...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145370)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145369: test/integration/controllermanager: wait long enough for the write gate

#### What type of PR is this?

/kind flake
/sig apps

#### What this PR does / why we need it:

`TestKubeControllerManagerLeaderElectionRecovery` blocks the lease renewals and waits until the renew time is 1.9s old. By then the write gate should be closed, so a new namespace must not get its default...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145369)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145368: Automated cherry pick of #143378: DRA: avoid panic when a ResourceSlice device list changes during taint processing

Cherry pick of #143378 on release-1.37.

#143378: DRA: avoid panic when a ResourceSlice device list changes during taint processing

DRADeviceTaintRules is GA and on by default in 1.37, so kube-scheduler runs this tracker path with default feature gates.

The first two commits are the upstream commi...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145368)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145367: test/integration/controllermanager: wait for the controllers before stopping the KCM

#### What type of PR is this?

/kind flake
/sig apps

#### What this PR does / why we need it:

`TestLeaderElectionReleaseOnCancel` stops the kube-controller-manager as soon as the lease has a holder, which can be while the controllers are still being built. If the ClusterTrustBundle discovery reque...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145367)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145366: noderestriction: reject pod metadata changes via pods/status

## Summary
Prevents a node from modifying pod metadata fields (`annotations`, `finalizers`, `managedFields`, and `resourceVersion`) through the `pods/status` subresource in `admitPodStatus` (`plugin/pkg/admission/noderestriction/admission.go`).

## Changes
- Rejects changes to `Annotations`, `Finali...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145366)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145365: Automated cherry pick of #143450: DRA scheduler: keep allocation from PreBind when unreserving

Cherry pick of #143450 on release-1.37.

#143450: DRA scheduler: keep allocation from PreBind when unreserving

The regression comes from #139418, which is in release-1.37. The fixed paths run with default feature gates on 1.37 (DynamicResourceAllocation GA, DRADeviceBindingConditions beta, DRAExten...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145365)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145363: Skip project setup when quota ID already matches

#### What type of PR is this?

/kind bug
/sig storage
/sig node

#### What this PR does / why we need it:

This affects pods with `hostUsers: false` and a regular file in an `emptyDir` volume, when `LocalStorageCapacityIsolationFSQuotaMonitoring` is enabled, the volume is on ext4 and xfsprogs is old...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145363)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145361: DRA: cache patched ResourceSlices in the tracker

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

When device taint rules are enabled, `ListPatchedResourceSlices` rebuilt the typed list of patched ResourceSlices on every call. The tracker now caches that list. A successful store write or deletion invalidates ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145361)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145360: kubectl port-forward: reject port specs with more than one colon

#### What type of PR is this?

/kind bug
/sig cli
/area kubectl

#### What this PR does / why we need it:

`splitPort` in `staging/src/k8s.io/kubectl/pkg/cmd/portforward/portforward.go` previously only checked `len(parts) == 2` and returned `parts[0], parts[0]` for any other segment count. As a resu...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145360)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145359: resourceclaim: recover when a generated ResourceClaim of a PodGroup is deleted

#### What type of PR is this?

/kind bug
/sig node
/wg device-management

#### What this PR does / why we need it:

When a ResourceClaim that was generated for a PodGroup gets deleted, the controller creates a new one, but the PodGroup and its pods don't recover:

1. **Existing pods stay Pending.** ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145359)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145357: podautoscaler: let percent policies scale up from zero

#### What type of PR is this?

/kind bug
/sig autoscaling

#### What this PR does / why we need it:

A `Percent` scale up policy computes its limit from the replica count at the start of the period. With `minReplicas: 0` that count can be zero, and the limit is then zero too. An HPA with only `Perce...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145357)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145356: test/e2e: fix a data race on the output of a canceled exec

#### What type of PR is this?

/kind bug
/sig testing

#### What this PR does / why we need it:

`e2epod.Exec` collects the output of the command in two `bytes.Buffer`. When the context ends, for example because the spec timed out, the executor returns at once and its goroutines may still be writing...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145356)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145355: kubectl config set-cluster: keep insecure-skip-tls-verify unless the flag is given

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

`kubectl config set-cluster` resets `insecure-skip-tls-verify` to false on an existing cluster even when that flag isn't passed. For example, `set-cluster e2e --server=https://5.6.7.8` on a cluster with `ins...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145355)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10946: Fix typo in brightbox linkheader

/kind cleanupFix seperate -> separate in a comment.```release-noteNONE```

<!-- This is an auto-generated comment: release notes by coderabbit.ai -->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Documentation**
  * Corrected a spelling error in a technical comment. No user-fac...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10946)

**Metadata:**
- Created: 2026-12-26
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10945: dependabot(deps): bump sigs.k8s.io/cloud-provider-azure from 1.37.6 to 1.37.7 in /cluster-autoscaler

Bumps [sigs.k8s.io/cloud-provider-azure](https://github.com/kubernetes-sigs/cloud-provider-azure) from 1.37.6 to 1.37.7.
<details>
<summary>Release notes</summary>
<p><em>Sourced from <a href="https://github.com/kubernetes-sigs/cloud-provider-azure/releases">sigs.k8s.io/cloud-provider-azure's releas...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10945)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10944: cluster-autoscaler: fix huaweicloud scale-from-zero template missing ephemeral-storage

**Problem**

On huaweicloud/OTC, a cluster-autoscaler node group with min=0 can never scale up from zero for a pod that requests `ephemeral-storage`. The simulated scale-from-zero template node never sets `ResourceEphemeralStorage` in `node.Status.Capacity` at all (not even to zero - the key is simp...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10944)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#62763: [ja] Translate docs/reference/node/node-labels.md into Japanese

**This is a Feature Request**

**What would you like to be added**

Translate `docs/reference/node/node-labels.md` into Japanese

**Why is this needed**

There is no Japanese translation for this page

**Comments**

- File to translate:
    - https://github.com/kubernetes/website/blob/main/content/e...

🔗 [Link](https://github.com/kubernetes/website/issues/62763)

**Metadata:**
- Created: 2026-12-26
- Comments: 2
- State: open

### kubernetes/website#62526: StatefulSet Basics: nginx-slim images are amd64 only and can fail on arm64 with "exec format error"

**This is a Bug Report**

**Problem:**
The StatefulSet Basics tutorial uses `registry.k8s.io/nginx-slim:0.21` (in `web.yaml`) and `registry.k8s.io/nginx-slim:0.24` (in the update steps). The image configuration of both tags says `linux/amd64`, and neither tag is a multi-platform index.

On an arm64 ...

🔗 [Link](https://github.com/kubernetes/website/issues/62526)

**Metadata:**
- Created: 2026-12-25
- Comments: 1
- State: open

### containerd/overlaybd: Development Build

## Commits
- c2365b7: Update maintainer list (#496) (Yifan Yuan) [#496](https://github.com/containerd/overlaybd/pull/496)

🔗 [Link](https://github.com/containerd/overlaybd/releases/tag/latest)

**Metadata:**
- Version: latest
- Published: 2026-12-25
- Prerelease: Yes


---

*This content was automatically collected on 2026-12-26 04:33:10*
