---
title: "Upstream Github - 2026-12-22"
description: "CNCF upstream activity from github"
pubDate: 2026-12-22
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "sig/instrumentation", "needs-triage", "kind/bug", "needs-sig", "sig/node", "kind/regression", "sig/cli", "sig/api-machinery", "sig/etcd", "pr", "kind/cleanup", "size/L", "release-note-none", "cncf-cla: yes", "needs-priority", "area/kubelet", "release-note", "approved", "kind/failing-test", "do-not-merge/cherry-pick-not-approved", "area/test", "sig/scheduling", "size/M", "kind/api-change", "sig/apps", "sig/testing", "needs-ok-to-test", "area/kubectl", "kind/feature", "wg/device-management", "sig/storage", "size/XS", "kind/flake", "area/code-generation", "size/S", "area/api-validation", "sig/cluster-lifecycle", "area/kubeadm", "size/XXL", "do-not-merge/work-in-progress", "do-not-merge/release-note-label-needed", "do-not-merge/needs-kind", "minikube", "kubectl", "kops", "language/en", "website", "sig/docs", "language/zh", "area/localization", "area/jobs", "area/config", "test-infra", "area/kinder", "kubeadm", "area/cluster-autoscaler", "cncf-cla: no", "area/provider/aws", "kind/documentation", "autoscaler", "area/vertical-pod-autoscaler", "area/addon-resizer", "ok-to-test", "area/dependency", "triage/accepted", "kind/dependency", "needs-kind", "dependencies", "cloud-provider-aws", "containerd", "release", "accelerated-container-image"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#145244: DRA: add e2e and scheduler_perf tests for derived attributes

#### What type of PR is this?

/kind feature
/sig scheduling
/wg device-management

#### What this PR does / why we need it:

Adds the KEP-6080 derived attributes tests from #143488 by @pacoxu, without the beta promotion, so `DRADerivedAttributes` stays alpha. The scheduler_perf config turns the gat...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145244)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

## Updates

### kubernetes/kubernetes#145247: Help of --allow-metric-labels-manifest shows a manifest format that is rejected

### What happened?

The help text of `--allow-metric-labels-manifest` shows a file format that does not work:

```
allowListMapping:
  "metric1,label1": "value11,value12"
  "metric2,label2": ""
```

A component started with a manifest written like this fails validation:

```
failed to parse allow li...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145247)

**Metadata:**
- Created: 2026-12-21
- Comments: 1
- State: open

### kubernetes/kubernetes#145246: StatefulSet rollout with podManagementPolicy: Parallel updates pods despite maxUnavailable

### What happened?

Hi, Team!

https://github.com/kubernetes/kubernetes/pull/137666 changed rolling-update behavior for StatefulSets using podManagementPolicy: Parallel.

Since this change, the controller excludes already NotReady pods on the old revision from the maxUnavailable budget.

This affect...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145246)

**Metadata:**
- Created: 2026-12-21
- Comments: 2
- State: open

### kubernetes/kubernetes#145245: Kubelet can't restart containers after the pod's RuntimeClass is deleted

### What happened?

I deleted a RuntimeClass while a pod was still using it. The next time the container exited, the kubelet didn't restart it. The pod stays `Running` with 0/1 ready and there is no Warning event, only this in the kubelet log:

```
"GeneratePodSandboxConfig for pod failed" err="runt...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145245)

**Metadata:**
- Created: 2026-12-21
- Comments: 3
- State: open

### kubernetes/kubernetes#145243: kubectl config current-context silently ignores --context

### What happened?

`kubectl config current-context` accepts the global `--context` flag but ignores it and prints the kubeconfig's stored `current-context`.

### What did you expect to happen?

Either print the context selected by `--context`, or reject the flag, so a pre-write context check cannot...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145243)

**Metadata:**
- Created: 2026-12-21
- Comments: 2
- State: open

### kubernetes/kubernetes#145239: kube-apiserver LIST from the watch cache can miss objects after the cache's etcd watch retries

### What happened?

kube-apiserver can answer a LIST from the watch cache with status 200 and leave out objects that etcd holds at the resourceVersion of the response.

In an integration test, a LIST of NetworkPolicies with no `resourceVersion` returned status 200, resourceVersion 23 and none of the...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145239)

**Metadata:**
- Created: 2026-12-21
- Comments: 1
- State: open

### kubernetes/kubernetes#145237: Deleted pods stuck in Terminating when deleted during CreateContainer

### What happened?

Starting with k8s 1.38, pods can get permanently stuck in `Terminating` state when deleted while the kubelet is still creating their containers.

Theory is PR #113883 removed the `context.WithoutCancel` wrapper from `SyncPod`, so CRI `CreateContainer` calls now inherit the pod sy...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145237)

**Metadata:**
- Created: 2026-12-21
- Comments: 2
- State: open

### kubernetes/kubernetes#145232: kube-apiserver leaks an etcd client goroutine when a streamed LIST is canceled

### What happened?

When a client cancels a LIST request that kube-apiserver reads from etcd with `RangeStream`, one goroutine can stay blocked in kube-apiserver until the process exits. The goroutine also keeps the etcd reply that it could not deliver.

The goroutine is the sender in the etcd clien...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145232)

**Metadata:**
- Created: 2026-12-21
- Comments: 4
- State: open

### kubernetes/kubernetes#145253: controlplane: pass context to Kubernetes Service lease storage

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Pass the controller context through endpoint reconciliation to lease list, update, and delete operations. Keep the default namespace on each storage call.

Use a background context during shutdown so lease cleanu...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145253)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145251: Automated cherry pick of #144969: kubelet/stats: guard nil network interfaces in CRI pod sandbox stats

Cherry pick of #144969 on release-1.38.

#144969: kubelet/stats: guard nil network interfaces in CRI pod sandbox stats

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is t...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145251)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145249: Migrate PodSpec.PreemptionPolicy to declarative validation

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Migrates validation for `PodSpec.PreemptionPolicy` from handwritten validation logic to declarative validation. This keeps validation rules alongside the API type definition, reduces boilerplate, and aligns `Pree...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145249)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145248: kubectl set env: return errors from --list instead of exiting 0

#### What type of PR is this?

/kind bug
/sig cli
/area kubectl

#### What this PR does / why we need it:

`kubectl set env --list` ignores errors from `CalculatePatches` and exits `0`.

In `staging/src/k8s.io/kubectl/pkg/cmd/set/set_env.go:483-485`, `RunEnv` returns `errors.New("failed to retrieve ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145248)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145242: Change approvers for mount-utils

Change approvers to active reviewers

cc @xing-yang @msau42 @jsafrane 


🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145242)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145241: daemonset: requeue for the availability of surged pods

#### What type of PR is this?

/kind bug
/kind flake

#### What this PR does / why we need it:

The controller deletes the old pod of a node when the new pod is available.
A pod becomes available MinReadySeconds after it becomes ready, and no event marks that moment.

updatePod requeues the DaemonSe...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145241)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145240: validation-gen: derive known Go type names with reflect.TypeFor

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Hardcoded package path and type name string literals in validation-gen are not compile-time checked and break type matching when dependencies are vendored or imported under remapped paths. Derive gengo type names...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145240)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145238: kubelet/status: sync copies of the cached statuses

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

syncBatch syncs the cached statuses after it releases the status lock and 
they share their Conditions array with the cache entries. 
mergePodStatus sets LastTransitionTime of the DisruptionTarget condition in that a...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145238)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145236: kubectl apply: skip the client-side apply migration with --subresource

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`kubectl apply --server-side --subresource=status` sets the subresource on the same helper that the client-side apply migration uses after the apply ([apply.go#L582-L632](https://github.com/kubernetes/kubernetes/blob...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145236)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145235: api: migrate PodSpec.NodeName to declarative validation

#### What type of PR is this?
/kind cleanup

#### What this PR does / why we need it:
Migrates `PodSpec.NodeName` validation to declarative validation (`+k8s:alpha(since: "1.39")=+k8s:optional` and `+k8s:alpha(since: "1.39")=+k8s:format=k8s-long-name`). This matches the existing handwritten check, `...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145235)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145234: fix(wsstream): prevent WebSocket timeouts under backpressure

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`kubectl exec -i` over WebSocket fails with `next reader: read tcp ...: i/o timeout` 61 seconds after the last pong when one side of the stream is backpressured. The client only moves its read deadline when a pong ar...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145234)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145233: kubeadm: add Kinder-based regression tests for upgrade and recovery scenarios

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145233)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145231: test-cmd: pass SECURE_CTLRMGR_PORT to kube-controller-manager

#### What type of PR is this?

/kind bug
/sig testing

#### What this PR does / why we need it:

`hack/make-rules/test-cmd.sh` waits for kube-controller-manager on `SECURE_CTLRMGR_PORT`, but starts it without `--secure-port`, so the controller-manager always uses its default port, 10257.

When 10257...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145231)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145230: Use opportunistic batching in PodGroupPostFilter

#### What type of PR is this?
/kind feature

#### What this PR does / why we need it:
Enables opportunistic batching during `PodGroupPostFilter`. It was disabled in #142932, so every pod of a preemptor PodGroup ran `RankNodes`, `Filter` and `Score` over all nodes, even when the pods shared a sig...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145230)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#145228: kubelet: no container resize in progress without an actuated record

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`isContainerResourceResizeInProgress` ignored whether the actuated resources were found. 
A container without a record was compared as if it had zero resources, so every running container with CPU or memory se...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145228)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145227: client-go/cache: return a copy of the indexers from GetIndexers

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

The threadSafeMap.GetIndexers returned the live indexers map, while AddIndexers writes it under the store lock.
A caller that reads the result while another goroutine adds an indexer is a data race, for exampl...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145227)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145226: docs: remove duplicated word in pkg/kubelet/cm/dra/claiminfo.go comment

Removes the duplicated word ('the the' -> 'the') in pkg/kubelet/cm/dra/claiminfo.go.

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145226)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145225: docs: remove duplicated word in pkg/apis/batch/types.go comment

Removes the duplicated word ('the the' -> 'the') in pkg/apis/batch/types.go.

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145225)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145224: api: migrate PodSpec.PriorityClassName to declarative validation

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145224)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24320: build: Introduce the build package

The build package holds artifact metadata generated by the kicbase workflow and, later, the ISO workflow. The workflows write JSON records like this:

```json
{
  "version": "v0.0.51-1797875850-24318",
  "sources": [
    {
      "type": "oci",
      "repository": "quay.io/minikube/build/kicb...

🔗 [Link](https://github.com/kubernetes/minikube/pull/24320)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubectl#1930: Extend `kubectl top` to display additional resource data and enhance `--sort-by`

<!-- Please only use this template for submitting enhancement requests -->

Currently, kubectl top provides actual cpu and memory usage but does not provide a direct way to compare resource usage against configured requests and limits.

## What would you like to be added:
Introduce a new `--show` fl...

🔗 [Link](https://github.com/kubernetes/kubectl/issues/1930)

**Metadata:**
- Created: 2026-12-21
- Comments: 2
- State: open

### kubernetes/kops#19226: OpenStack: allow setting the volume type of boot-from-volume root disks

/kind feature

**1. Describe IN DETAIL the feature/behavior/change you would like to see.**

On OpenStack, an instance group can boot from a Cinder volume with the `openstack.kops.io/osVolumeBoot` annotation, and `openstack.kops.io/osVolumeSize` sets the volume's size (#7486, #7652). There is no way...

🔗 [Link](https://github.com/kubernetes/kops/issues/19226)

**Metadata:**
- Created: 2026-12-21
- Comments: 0
- State: open

### kubernetes/website#62000: Broken edX course links on the Kubernetes Training page

**Problem:**

The three course links under the "Take a free course on edX" section of the Kubernetes Training page lead to 404 errors.

The affected courses are:

1. Introduction to Kubernetes
2. Introduction to Cloud Infrastructure Technologies
3. Introduction to Linux

I tested all three links mul...

🔗 [Link](https://github.com/kubernetes/website/issues/62000)

**Metadata:**
- Created: 2026-12-21
- Comments: 3
- State: open

### kubernetes/website#62002: Hyperlink from authn to authz reference

Update the [authn reference](https://kubernetes.io/docs/reference/access-authn-authz/authentication/) to hyperlink to the [authz reference](https://kubernetes.io/docs/reference/access-authn-authz/authorization/).

Split out from https://github.com/kubernetes/website/pull/50364.

🔗 [Link](https://github.com/kubernetes/website/pull/62002)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#61997: [zh-cn]sync kuberc.v1alpha1 kuberc.v1beta1 kubeadm_kubeconfig_user

content/zh-cn/docs/reference/config-api/kuberc.v1alpha1.md
content/zh-cn/docs/reference/config-api/kuberc.v1beta1.md
content/zh-cn/docs/reference/setup-tools/kubeadm/generated/kubeadm_kubeconfig/kubeadm_kubeconfig_user.md

🔗 [Link](https://github.com/kubernetes/website/pull/61997)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38517: kueue: remove the kueue-priority-booster presubmits on main

Remove `pull-kueue-priority-booster-{test-unit,test-integration}-main`. The kueue-priority-booster moved to kubernetes-sigs/kueue-addons (kubernetes-sigs/kueue-addons#20), and kubernetes-sigs/kueue#21546 removes it and its Make targets from kueue main. These jobs would fail on every kueue PR after t...

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38517)

**Metadata:**
- Created: 2026-12-22
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubeadm#3353: kinder: run independent workflows as a regression suite

This PR adds support for workflow groups in Kinder, allowing multiple independent workflows to run as part of a single test suite.

Each workflow has its own execution context, timeout, and test artifacts. A failure in one workflow does not prevent the remaining workflows from running.

It also intr...

🔗 [Link](https://github.com/kubernetes/kubeadm/pull/3353)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10937: docs(aws): clarify when an IMDS hop limit of 2 is needed

#### What type of PR is this?

/kind documentation
/area provider/aws

#### What this PR does / why we need it:

The AWS provider README says Cluster Autoscaler needs an IMDS hop limit of 2 on instances with IMDSv1 disabled. That's only true when CA gets credentials from the node IAM role, or on v1....

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10937)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10936: [VPA] Zero-initialize in_place_infeasible_skip_pods_total for InPlace VPAs

#### What type of PR is this?
/kind bug
/area vertical-pod-autoscaler

#### What this PR does / why we need it:
Zero-initializes `vpa_updater_in_place_infeasible_skip_pods_total` in `InitCounters` when a VPA uses `UpdateModeInPlace`, matching `evicted_pods_total` and `in_place_updated_pods_total`.

...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10936)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10935: chore(deps): bump k8s.io/client-go from 0.37.4 to 0.38.0 in /addon-resizer

Bumps [k8s.io/client-go](https://github.com/kubernetes/client-go) from 0.37.4 to 0.38.0.
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/kubernetes/client-go/commit/ec0f80aaefc87f1d99cb5a7515f6dba845e17280"><code>ec0f80a</code></a> Update dependencies to v0.38.0 tag</li>
<l...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10935)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10934: dependabot(deps): bump the release-1-36-deps group in /cluster-autoscaler with 4 updates

Bumps the release-1-36-deps group in /cluster-autoscaler with 4 updates: [github.com/onsi/ginkgo/v2](https://github.com/onsi/ginkgo), [github.com/onsi/gomega](https://github.com/onsi/gomega), [golang.org/x/crypto](https://github.com/golang/crypto) and [golang.org/x/net](https://github.com/golang/net...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10934)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10933: dependabot(deps): bump the release-1-37-deps group in /cluster-autoscaler with 2 updates

Bumps the release-1-37-deps group in /cluster-autoscaler with 2 updates: [golang.org/x/crypto](https://github.com/golang/crypto) and [golang.org/x/net](https://github.com/golang/net).

Updates `golang.org/x/crypto` from 0.61.0 to 0.62.0
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10933)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10932: dependabot(deps): bump the release-1-34-deps group in /cluster-autoscaler with 2 updates

Bumps the release-1-34-deps group in /cluster-autoscaler with 2 updates: [golang.org/x/crypto](https://github.com/golang/crypto) and [golang.org/x/net](https://github.com/golang/net).

Updates `golang.org/x/crypto` from 0.61.0 to 0.62.0
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10932)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10931: dependabot(deps): bump the release-1-35-deps group in /cluster-autoscaler with 2 updates

Bumps the release-1-35-deps group in /cluster-autoscaler with 2 updates: [golang.org/x/crypto](https://github.com/golang/crypto) and [golang.org/x/net](https://github.com/golang/net).

Updates `golang.org/x/crypto` from 0.61.0 to 0.62.0
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10931)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10930: chore(deps): bump k8s.io/component-base from 0.37.4 to 0.38.0 in /addon-resizer

Bumps [k8s.io/component-base](https://github.com/kubernetes/component-base) from 0.37.4 to 0.38.0.
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/kubernetes/component-base/commit/82f6aca2eff75866c8eb094d0217ba384999f7d9"><code>82f6aca</code></a> Update dependencies to v0.3...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10930)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10929: chore(deps): bump k8s.io/apimachinery from 0.37.4 to 0.38.0 in /addon-resizer

Bumps [k8s.io/apimachinery](https://github.com/kubernetes/apimachinery) from 0.37.4 to 0.38.0.
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/kubernetes/apimachinery/commit/5ff9c3d6f6177a64fb60dbd47858e50c3b9b32a9"><code>5ff9c3d</code></a> Update dependencies to v0.38.0 ta...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10929)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10926: [VPA] Bump go tools (master)

This PR contains the following updates:

| Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) | Type | Update |
|---|---|---|---|---|---|
| [github.com/go-openapi/core/json](https://redirect.github.com/go-openapi/co...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10926)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### kubernetes/cloud-provider-aws#1569: build(deps): bump helm/chart-releaser-action from a0d2dc62c5e491af8ef6ba64a2e02bcf3fb33aa1 to cae68fefc6b5f367a0275617c9f83181ba54714f

Bumps [helm/chart-releaser-action](https://github.com/helm/chart-releaser-action) from a0d2dc62c5e491af8ef6ba64a2e02bcf3fb33aa1 to cae68fefc6b5f367a0275617c9f83181ba54714f.
<details>
<summary>Commits</summary>
<ul>
<li>See full diff in <a href="https://github.com/helm/chart-releaser-action/compare/a...

🔗 [Link](https://github.com/kubernetes/cloud-provider-aws/pull/1569)

**Metadata:**
- Created: 2026-12-21
- Comments: undefined
- State: open
- Draft: No

### containerd/containerd#14843: client: Task.Checkpoint with an image path still builds a checkpoint image for runtimes other than io.containerd.runc.v2

### Description

When `Task.Checkpoint` is given an image path (`WithCheckpointImagePath`, or `ctr task checkpoint --image-path`), the checkpoint data is written to that directory and the tasks service writes no checkpoint data to the content store. The tasks service does this for every runtime, but...

🔗 [Link](https://github.com/containerd/containerd/issues/14843)

**Metadata:**
- Created: 2026-12-22
- Comments: 0
- State: open

### containerd/containerd#14837: docs: runtime config in containerd-config.toml(5) and runtime-v2.md uses the 1.x CRI plugin path

### Description

The runtime sections in `docs/man/containerd-config.toml.5.md` and `docs/runtime-v2.md` still configure runtimes under the 1.x plugin path `[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.<name>]`.

Since 2.0 the runtime config lives under `io.containerd.cri.v1.runtime`, wh...

🔗 [Link](https://github.com/containerd/containerd/issues/14837)

**Metadata:**
- Created: 2026-12-21
- Comments: 1
- State: open

### containerd/accelerated-container-image: Development Build

## Builds
- **deps**: bump codecov/codecov-action from 5 to 7 [#428](https://github.com/containerd/accelerated-container-image/pull/428) ([dependabot[bot]](https://github.com/containerd/accelerated-container-image/commit/2cf158dc7a69c8f200d7fdb1d0352296cc2be2d7))

🔗 [Link](https://github.com/containerd/accelerated-container-image/releases/tag/latest)

**Metadata:**
- Version: latest
- Published: 2026-12-22
- Prerelease: Yes


---

*This content was automatically collected on 2026-12-22 05:31:02*
