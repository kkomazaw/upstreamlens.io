---
title: "Upstream Github - 2026-12-21"
description: "CNCF upstream activity from github"
pubDate: 2026-12-21
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "sig/network", "kind/flake", "needs-triage", "kind/bug", "sig/cli", "sig/scheduling", "sig/apps", "sig/node", "kind/cleanup", "needs-sig", "pr", "area/test", "area/kubelet", "release-note", "size/L", "sig/windows", "cncf-cla: yes", "sig/testing", "needs-priority", "size/XS", "release-note-none", "needs-ok-to-test", "area/kubectl", "sig/api-machinery", "size/S", "sig/cluster-lifecycle", "area/kubeadm", "wg/device-management", "size/M", "area/network-policy", "kind/feature", "language/ko", "area/localization", "website", "do-not-merge/work-in-progress", "approved", "area/infra", "area/terraform", "sig/k8s-infra", "area/infra/gcp", "k8s.io", "registry.k8s.io"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## Updates

### kubernetes/kubernetes#145207: [Flaking Test] [sig-network] pkg/controller/nodeipam/ipam/sync: TestNodeSyncResync deadlock

### Which jobs are flaking?

ci-kubernetes-unit
https://prow.k8s.io/view/gs/kubernetes-ci-logs/logs/ci-kubernetes-unit/2134654656339513344

### Which tests are flaking?

`k8s.io/kubernetes/pkg/controller/nodeipam/ipam/sync` - `TestNodeSyncResync`

### Since when has it been flaking?

Observed on 202...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145207)

**Metadata:**
- Created: 2026-12-20
- Comments: 2
- State: open

### kubernetes/kubernetes#145205: kubectl replace --force deletes the object even if the new manifest is invalid

/kind bug
/sig cli

### What happened?

`kubectl replace --force` deletes the live object before the server has validated the new manifest. If the manifest has a mistake, the create fails and the object is gone.

### What did you expect to happen?

An error, with the live object unchanged, as with `...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145205)

**Metadata:**
- Created: 2026-12-20
- Comments: 1
- State: open

### kubernetes/kubernetes#145198: [Flaking Test] [sig-scheduling] k8s.io/kubernetes/test/integration/scheduler_perf/event_handling: TestSchedulerPerf/EventHandlingPodDelete data race

### Which jobs are flaking?

ci-kubernetes-integration-race-master
https://prow.k8s.io/view/gs/kubernetes-ci-logs/logs/ci-kubernetes-integration-race-master/2131020806363287552

### Which tests are flaking?

`k8s.io/kubernetes/test/integration/scheduler_perf/event_handling` - `TestSchedulerPerf/Even...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145198)

**Metadata:**
- Created: 2026-12-20
- Comments: 2
- State: open

### kubernetes/kubernetes#145195: [Flaking Test] [sig-apps] k8s.io/kubernetes/test/integration/job: TestBackoffLimitPerIndex_DelayedPodDeletion

### Which jobs are flaking?

ci-kubernetes-integration-arm64-master
https://prow.k8s.io/view/gs/kubernetes-ci-logs/logs/ci-kubernetes-integration-arm64-master/2133696332412489728

### Which tests are flaking?

`k8s.io/kubernetes/test/integration/job` - `TestBackoffLimitPerIndex_DelayedPodDeletion`

...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145195)

**Metadata:**
- Created: 2026-12-20
- Comments: 2
- State: open

### kubernetes/kubernetes#145194: kubelet podresources: GetAllocatableResources omits devices whose TopologyInfo has an empty Nodes list

### What happened?

If a device plugin reports devices with a non-nil but empty `TopologyInfo` (`Topology: &TopologyInfo{Nodes: []}`), the podresources `GetAllocatableResources` endpoint does not return these devices at all. The device manager itself handles them fine: they are registered, counted a...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145194)

**Metadata:**
- Created: 2026-12-20
- Comments: 4
- State: open

### kubernetes/kubernetes#145192: kube-scheduler: Simplify PVC reference counting by computing diffs during snapshot updates

/sig scheduling
/kind cleanup

### Background

As discussed in #144663, the scheduler currently maintains
`pvcRefCountsDelta` to track incremental changes to PVC reference
counts between scheduling snapshots.

This requires maintaining the delta across multiple Pod and Node
event handlers, which add...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145192)

**Metadata:**
- Created: 2026-12-20
- Comments: 2
- State: open

### kubernetes/kubernetes#145190: kubectl logs: inconsistent error when -l/--selector is used with POD and CONTAINER arguments

### What happened?

When running `kubectl logs` with both a label selector (`-l`/`--selector`) and two positional arguments (`POD` and `CONTAINER`), `LogsOptions.Complete` does not reject the conflicting selector early like the single-argument case does.

### What did you expect to happen?

`kubectl...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145190)

**Metadata:**
- Created: 2026-12-20
- Comments: 2
- State: open

### kubernetes/kubernetes#145209: kubelet: account for elapsed time in Windows node CPU usage

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145209)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145208: nodeipam: make TestNodeSyncResync reportChan send non-blocking

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145208)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145206: kubectl replace --force: check the manifest before deleting

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

`kubectl replace --force` deletes the live object before the server validates the new one, so a typo in the manifest loses the object. This sends a server dry-run create for every object first, and deletes n...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145206)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145204: client-go/rest: fix TestRequestPreflightCheck loop skipping verbs after first match

**What type of PR is this?**
/kind cleanup
/sig api-machinery

**What this PR does / why we need it:**
`TestRequestPreflightCheck` iterates over `tt.verbs` inside a `t.Run` closure, but the loop body calls return as soon as the first verb's result matches `tt.expectsErr`:
<img width="462" height="16...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145204)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145203: kubelet: limit tiered root memory.min to Guaranteed requests

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

With `TieredReservation`, kubelet adds Burstable requests to the root cgroup's `memory.min`. With `memory_recursiveprot`, unused protection at the root can be shared with BestEffort pods.

Set the root `memory.min` f...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145203)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145202: kubeadm: respect kubelet healthz patches when waiting during init

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

When `kubeadm init --patches` has a `kubeletconfiguration` patch that changes `healthzBindAddress` or `healthzPort`, the patch is applied to the kubelet's config.yaml, but wait-control-plane still checks the unpatche...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145202)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145201: kubelet/dra: refresh SkipNodeOperations for cached claims during prepare

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

When kubelet restores a DRA checkpoint entry written or rewritten by an N-1 kubelet (without `skipNodeOperations`) and later prepares the same `ResourceClaim` with `DRAOptionalNodeOperations` enabled, the validation ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145201)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145200: kubectl get: return an error instead of panicking when --watch or --watch-only receives an empty file

#### What type of PR is this?

/kind bug
/sig cli
/area kubectl

#### What this PR does / why we need it:

`kubectl get --watch -f empty.yaml` and `kubectl get --watch-only -f empty.yaml` panic with `index out of range [0] with length 0` in `GetOptions.watch`.

When `-f` points to an empty file, the...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145200)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145199: test/integration/scheduler_perf: reset metrics after all goroutines stop

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145199)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145197: test/integration/job: fix delayed pod deletion flake

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145197)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145196: Kubelet: report devices with empty topology in GetAllocatableResources

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

A device plugin can report a topology with no NUMA nodes. The kubelet counts these devices as allocatable, but the PodResources API skips them because the loop over nodes emits no entries.

Use the node count to hand...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145196)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145193: test/integration/examples: wait for BanFlunder to see the Fischer

#### What type of PR is this?

/kind flake

#### What this PR does / why we need it:

`TestAggregatedAPIServer` creates the Fischer `panda`, which bans the name `badname`, and then creates the Flunder `badname`. BanFlunder reads Fischers from an informer, so when the informer has not seen `panda` ye...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145193)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145191: kubectl logs: reject selector when pod and container args are passed

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`LogsOptions.Complete` in `staging/src/k8s.io/kubectl/pkg/cmd/logs/logs.go` checks `if len(o.Selector) != 0` in the 1-argument branch (`case 1:`) and returns `only a selector (-l) or a POD name is allowed`, but omits...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145191)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145189: kubectl get: return print errors from --watch

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

`kubectl get --watch` dropped the error returned by `intr.Run`, so when printing a watched object failed the command stopped watching and exited 0 with no message.

Example: `kubectl get pod foo -w -o jsonpa...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145189)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145188: kubectl run: return the error when --rm fails to delete the pod

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

`kubectl run --rm` (with `--attach`, `-i` or `-it`) deletes the pod and any service it created after the session ends. That cleanup runs as `defer o.removeCreatedObjects(...)`, so its error is thrown away. I...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145188)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145187: networking: reject a NetworkPolicy port whose IntOrString type is unknown

**What type of PR is this?**

/kind bug

**What this PR does / why we need it:**

`ValidateNetworkPolicyPort` branches two ways on `port.Port.Type`: `Int` in one
branch, everything else in the other. `IntOrString.Type` is defined to hold only
`Int` or `String`, but nothing enforces that on the proto...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145187)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#61870: [ko] Update content/ko/docs/reference/kubectl/jsonpath.md

**This is a Feature Request**

<!-- Please only use this template for submitting feature/enhancement requests -->
<!-- See https://kubernetes.io/docs/contribute/start/ for guidance on writing an actionable issue description. -->

**What would you like to be added**
<!-- Describe as precisely as poss...

🔗 [Link](https://github.com/kubernetes/website/issues/61870)

**Metadata:**
- Created: 2026-12-20
- Comments: 1
- State: open

### kubernetes/k8s.io#10356: oci-proxy: reduce load balancer log sample rate to 0.01

Lower load balancer log sample rate to reduce logging costs.

🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10356)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/registry.k8s.io#345: hack: add script for weekly cloud IP range updates

Cloud IP ranges are currently refreshed manually because Azure rotates the `ServiceTags_Public_<date>.json` URL weekly in `hack/make-rules/codegen.sh`.

This adds the repo-side pieces needed for a weekly periodic Prow job (follow-up PR in `kubernetes/test-infra`), while also staying usable for manua...

🔗 [Link](https://github.com/kubernetes/registry.k8s.io/pull/345)

**Metadata:**
- Created: 2026-12-20
- Comments: undefined
- State: open
- Draft: No


---

*This content was automatically collected on 2026-12-21 03:55:43*
