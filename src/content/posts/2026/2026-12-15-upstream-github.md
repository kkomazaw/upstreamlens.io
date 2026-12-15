---
title: "Upstream Github - 2026-12-15"
description: "CNCF upstream activity from github"
pubDate: 2026-12-15
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "sig/auth", "needs-triage", "area/kubectl", "sig/cli", "area/kubelet", "sig/node", "kind/feature", "sig/apps", "wg/device-management", "sig/autoscaling", "pr", "area/apiserver", "area/cloudprovider", "sig/api-machinery", "size/S", "release-note-none", "cncf-cla: yes", "sig/testing", "sig/cloud-provider", "needs-priority", "area/dependency", "kind/dependency", "lgtm", "release-note", "size/L", "approved", "do-not-merge/hold", "sig/scheduling", "sig/storage", "size/XXL", "do-not-merge/work-in-progress", "size/M", "needs-ok-to-test", "area/test", "kind/cleanup", "wg/workload-aware-scheduling", "size/XS", "sig/architecture", "do-not-merge/release-note-label-needed", "priority/important-longterm", "ok-to-test", "triage/accepted", "area/config", "test-infra", "sig/release", "area/jobs", "area/cluster-autoscaler", "autoscaler", "area/provider/cluster-api", "enhancements", "containerd", "release", "nerdctl", "overlaybd", "accelerated-container-image"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#144945: Add spec.managedBy to Deployment

### What would you like to be added?

A spec.managedBy field on Deployment, similar to the one on Job ([KEP-4368](https://github.com/kubernetes/enhancements/tree/master/keps/sig-apps/4368-support-managed-by-for-batch-jobs)). When it is set to a value other than the built-in controller's, the Deploym...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144945)

**Metadata:**
- Created: 2026-12-14
- Comments: 4
- State: open

### kubernetes/kubernetes#144944: DRA device metadata: include each device's CDI device IDs

### What would you like to be added?

Add the device's CDI device IDs to the KEP-5304 device metadata, next to `driver`, `pool` and `name`:

```go
type Device struct {
    Driver string `json:"driver"`
    Pool   string `json:"pool"`
    Name   string `json:"name"`
    // CDIDeviceIDs are the CDI de...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144944)

**Metadata:**
- Created: 2026-12-14
- Comments: 3
- State: open

### kubernetes/kubernetes#144961: Update Kubernetes to use ANP v0.37.3

#### What type of PR is this?

/kind dependency

#### What this PR does / why we need it:

Picking up the ANP SSL security fixes.
Add support for post-quantum hybrid groups and preferences on them.

- ./hack/pin-dependency.sh sigs.k8s.io/apiserver-network-proxy/konnectivity-client v0.37.3 
- ./hack/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144961)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144959: KEP-6060: improve json decode for webhook submission

KEP-6060: Improve json decode for webhook submissions

TODO
- [ ] Cherry pick to 1.38 when all requested changes are complete

/kind bug
/sig auth 
/assign @stlaz 

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contri...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144959)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144958: [WIP][DNM] scheduler: scope-aware WAP victim reprieval and RankNodes rank caching

#### What type of PR is this?

/kind feature
/sig scheduling

#### What this PR does / why we need it:

This is a prototype of the three workload-aware preemption (WAP, KEP-5710) performance changes proposed for 1.39 in "WAP performance: proposed changes for Kubernetes 1.39" (link to be added). They...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144958)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/autoscaler#10895: Bump sigs cluster autoscaler to b9187968decb 

#### What type of PR is this?
/kind dependency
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
/kind reg...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10895)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/enhancements#6581: Update GitHub handle for emilie358

<!-- 
	Please use the following format when naming your PR
	< Issue Number >:< Issue Description >
	e.g. KEP-000: adding beta graduation criteria
	
	Avoid using phrases like `fixes #NNNN` in the description
	unless the pull request is to change the KEP status to 
	implemented or KEP has been depreca...

🔗 [Link](https://github.com/kubernetes/enhancements/pull/6581)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

## Updates

### kubernetes/kubernetes#144960: Cherry-pick request: node authorizer refcount leak fix (#142574) to release-1.35/1.36/1.37

### What happened?

PR #142574 (merged to master on 2026-10-01, commit 2f2ffac246e8, "Fix node authorizer refcount leak") fixes a refcount leak in the Node authorizer graph (`plugin/pkg/auth/authorizer/node/graph.go`). It was merged without cherry-picks. I could not find a cherry-pick PR or issue fo...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144960)

**Metadata:**
- Created: 2026-12-15
- Comments: 1
- State: open

### kubernetes/kubernetes#144957: Conditional Authorization: `partiallyEvaluateConditionsMapInternal` eagerly folds errored allow conditions to `NoOpinion` while other allow conditions are unevaluated

### What happened?

Related to `partiallyEvaluateConditionsMapInternal`

https://github.com/kubernetes/kubernetes/blob/b63bb470f728d1215ebf2aa9c11c91ca3cdcd210/staging/src/k8s.io/apiserver/pkg/authorization/authorizer/evaluate.go#L182-L187

When partially evaluating a `ConditionsMap`, the decision f...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144957)

**Metadata:**
- Created: 2026-12-15
- Comments: 2
- State: open

### kubernetes/kubernetes#144952: kubectl get --sort-by hard-exits on unsortable field types

### What happened?

`kubectl get --sort-by` hard-exits the process via `klog.Exitf` when the JSONPath points at an unsortable type (e.g. a map such as labels), instead of returning a normal kubectl error and exit code.

```console
$ kubectl get pods --sort-by='{.metadata.labels}'
Field {.metadata.la...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144952)

**Metadata:**
- Created: 2026-12-15
- Comments: 3
- State: open

### kubernetes/kubernetes#144949: Sidecar liveness probe errors with CONTAINER_EXITED after the pod completes on its own

### What happened?

A pod with `restartPolicy: Never` has one regular container and a native sidecar (an init container with `restartPolicy: Always`) that has an exec liveness probe. When the regular container exits, kubelet stops the sidecar. A few seconds later a Warning event is often recorded fo...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144949)

**Metadata:**
- Created: 2026-12-15
- Comments: 2
- State: open

### kubernetes/kubernetes#144943: HPA inherits the recommendation history of a deleted HPA with the same name

### What happened?

An HPA that is deleted and recreated with the same namespace and name inherits the recommendation history of the deleted object.

On a kind cluster, with kube-controller-manager built from master, the recreated HPA scaled a Deployment from 8 to 16 replicas while it reported 1% CP...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144943)

**Metadata:**
- Created: 2026-12-14
- Comments: 1
- State: open

### kubernetes/kubernetes#144956: kubectl create service: reject signed targetPort values in parsePorts

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

In `staging/src/k8s.io/kubectl/pkg/cmd/create/create_service.go`, `parsePorts` parses the service port with `utilsnet.ParsePort(portStringSlice[0], true)` (which rejects `+`-signed values like `+80`), but parses the ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144956)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144955: kubectl run: reject out-of-range and signed --port values

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`RunOptions.Validate` in `staging/src/k8s.io/kubectl/pkg/cmd/run/run.go` validated `--port` with `strconv.Atoi(o.Port)`, which accepts `0`, negative values (`-1`), `+`-signed values (`+80`), and out-of-range values (...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144955)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144954: WAP: Optimize PDB violation counting in RankNodes

#### What type of PR is this?

/kind cleanup
/sig scheduling
/wg workload-aware-scheduling

#### What this PR does / why we need it:

Follow-up based on the comment (https://github.com/kubernetes/kubernetes/pull/144125#discussion_r4846835894).

`RankNodes` builds a `PreemptionVictimSet` for every ca...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144954)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144953: kubelet/dra: avoid mutating shared AllocatedResourcesStatus in place

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Fixes a data race in `DRA Manager.UpdateAllocatedResourcesStatus` observed in [pull-kubernetes-kind-dra-all](https://prow.k8s.io/view/gs/kubernetes-ci-logs/pr-logs/pull/144948/pull-kubernetes-kind-dra-all/21327872050...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144953)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144951: client-go/tools/cache: keep single-key index entries inline

#### What type of PR is this?

/kind feature
/sig api-machinery

#### What this PR does / why we need it:

The indexer in `client-go/tools/cache` gives every indexed value its own `sets.Set[string]`, a separately allocated map, even when the value matches a single object. Most indexes look like that...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144951)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144950: Ensure verify-vendor doesn't fail on ignored files

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

verify-vendor copies the repository (minus .git) to a temporary directory, runs update-vendor there, and compares the result. If update-vendor pulls in files that are ignored by .git and not present in the repository...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144950)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144948: kubelet/dra: fix support for share ID in DRA gRPC API

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Fixes two bugs affecting `ShareId` in kubelet's DRA gRPC plugin API:

1. **`validateSupportedServices` iterated in the wrong order**: `servicesSupportedByKubelet` is ordered newest-first (`v1.DRAPlugin`, `v1beta1.DRA...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144948)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144947: HPA: drop stored history when an HPA is recreated with the same name

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

The HPA controller keeps each HPA's recommendations and scale events in maps keyed by namespace/name, and clears them only when a sync finds the HPA gone. When an HPA is deleted and created again between two syncs (o...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144947)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144946: kubelet: guard against nil NetworkInterfaceUsage in CRI pod network stats


#### What type of PR is this?
/kind bug

#### What this PR does / why we need it:

#### Which issue(s) this PR is related to:
N/A

#### Special notes for your reviewer:

#### Does this PR introduce a user-facing change?
NONE

#### AI usage disclosure:
YES, fully slopped.


🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144946)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144942: feat: pass context to kubelet object manager operations

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

This PR is the last part of replacing the appropriate context with the `context.TODO()` or `context.Background()` or `klog.TODO()` in the `./pkg/kubelet/`. 
I break it down into multiple parts to keep PRs small a...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144942)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144941: kubelet: Skip device allocation for zero requests

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Fixed kubelet rejecting pods that explicitly request zero device-plugin resources when no healthy devices are available.

The device manager now skips allocation for zero requests. Nonzero requests, including checkpo...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144941)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144940: kubectl debug: delete the original Pod gracefully with --replace

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

`kubectl debug --copy-to=<name> --replace` deleted the original Pod with a grace period of 0, which for a scheduled Pod is a force delete: the Pod is removed from the API before the kubelet stops its contain...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144940)

**Metadata:**
- Created: 2026-12-14
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38465: prow: enable release-note plugin for kubernetes-sigs/kueue-addons

#### What this PR does / why we need it:

Enables the `release-note` plugin for kubernetes-sigs/kueue-addons, the same as kubernetes-sigs/kueue. Without it, PRs in kueue-addons get neither the `release-note*` labels nor `do-not-merge/release-note-label-needed`.

#### Which issue(s) this PR is relate...

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38465)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38462: releng: release-1.38 Code Thaw and milestone applier for 1.39

The Kubernetes v1.38 Code Thaw is scheduled for Wednesday 16th December 2026.

/hold

The hold should ONLY be cancelled by the Release Team Leads when the v1.38 Release Team is ready to lift the code freeze

/sig release
cc: @sreeram-venkitesh
/cc @kubernetes/release-team-leads
/cc @kubernetes/relea...

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38462)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38458: scheduler-plugins: add presubmit job for branch release-1.36

cc @tenzen-y

Could you help /lgtm? TIA!

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38458)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10894: fix(clusterapi): check scaling bounds before template capacity

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Check scaling bounds before calling `CanScaleFromZero()` for MachineDeployments and MachineSets. A group with missing bounds or `maxSize=0` is already excluded, so there is no need to read its infrastructure template...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10894)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: Yes

### containerd/containerd#14773: devmapper: snapshot creation is serialized by the lost+found cleanup mount

### What is the problem you're trying to solve

I am trying to build a platform on Kubernetes that runs a large number of jobs and can scale to several hundred pods. As a constraint, I want each environment to be isolated at the microVM level, so I have been testing containerd + Kata Containers + Fi...

🔗 [Link](https://github.com/containerd/containerd/issues/14773)

**Metadata:**
- Created: 2026-12-14
- Comments: 0
- State: open

### containerd/containerd#14782: [release/2.0] Set annotations parameter in CreateSandbox request

This is an automated cherry-pick of #12566

/assign mxpv

/kind feature

🔗 [Link](https://github.com/containerd/containerd/pull/14782)

**Metadata:**
- Created: 2026-12-15
- Comments: undefined
- State: open
- Draft: No

### containerd/nerdctl: v2.4.4

## Changes
- Cherry-picks from `main` to `release/2.4` https://github.com/containerd/nerdctl/pull/5415
  - `nerdctl logs`: Fix `nerdctl logs --follow` with the `json-file` logging driver occasionally dropping an entry that was being written, along with the entry after it (#5392, thanks to @windsornguyen)
  - `nerdctl container`: Fix `nerdctl run --snapshotter erofs --platform "linux(+erofs)/amd64"` failing on arm64 hosts with `snapshotter erofs does not support platform` (#5406)
  - `nerdctl...

🔗 [Link](https://github.com/containerd/nerdctl/releases/tag/v2.4.4)

**Metadata:**
- Version: v2.4.4
- Published: 2026-12-15
- Prerelease: No

### containerd/overlaybd: Development Build

## Commits
- 8aa36c7: Fix email addresses for maintainers (Yifan Yuan)

🔗 [Link](https://github.com/containerd/overlaybd/releases/tag/latest)

**Metadata:**
- Version: latest
- Published: 2026-12-15
- Prerelease: Yes

### containerd/accelerated-container-image: Development Build

## Builds
- **deps**: bump github.com/klauspost/compress from 1.19.1 to 1.20.2 [#423](https://github.com/containerd/accelerated-container-image/pull/423) ([dependabot[bot]](https://github.com/containerd/accelerated-container-image/commit/fe2a671de295aeb3027fd798930f4f4bbebbdfdf))

🔗 [Link](https://github.com/containerd/accelerated-container-image/releases/tag/latest)

**Metadata:**
- Version: latest
- Published: 2026-12-15
- Prerelease: Yes


---

*This content was automatically collected on 2026-12-15 18:15:33*
