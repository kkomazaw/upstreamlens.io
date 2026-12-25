---
title: "Upstream Github - 2026-12-25"
description: "CNCF upstream activity from github"
pubDate: 2026-12-25
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "pr", "cncf-cla: yes", "size/L", "approved", "minikube", "issue", "sig/network", "kind/flake", "needs-triage", "sig/api-machinery", "kind/bug", "needs-sig", "kind/cleanup", "sig/cluster-lifecycle", "size/M", "release-note-none", "area/kubeadm", "needs-ok-to-test", "needs-priority", "area/test", "size/S", "sig/testing", "release-note", "kind/api-change", "sig/apps", "area/kubelet", "sig/node", "sig/instrumentation", "size/XL", "wg/device-management", "area/api-validation", "area/apiserver", "cncf-cla: no", "sig/scheduling", "area/cloudprovider", "sig/storage", "sig/autoscaling", "size/XXL", "sig/auth", "area/code-generation", "sig/cloud-provider", "wg/node-lifecycle", "do-not-merge/invalid-commit-message", "do-not-merge/needs-kind", "area/kubectl", "sig/cli", "size/XS", "do-not-merge/release-note-label-needed", "website", "area/cluster-autoscaler", "ok-to-test", "area/dependency", "autoscaler", "area/vertical-pod-autoscaler", "kind/documentation", "area/provider/aws", "envoyproxy", "gateway", "containerd", "release", "overlaybd", "nydus-snapshotter"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#145343: resource: graduate ResourceClaim spec declarative validation to stable

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Graduates the `ResourceClaim` spec declarative validation rules from beta to stable, per KEP-5073, and deletes the handwritten checks they cover. This is the second of three PRs for `ResourceClaim`, split by whic...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145343)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145336: client-go: search all inline structs in JSONPath field lookup

#### What type of PR is this?

/kind bug
/sig api-machinery

#### What this PR does / why we need it:

When a struct embeds both `Metadata` and `Status` inline, `{.name}` fails if the `name` JSON tag belongs to `Metadata` and `Status` comes last. The lookup only kept a reference to the last inline f...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145336)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

## Updates

### kubernetes/minikube#24334: build: Follow up on artifact URL validation

This PR follows up on URL validation from #24331 and separately cleans up build metadata parsing and tests.

### Follow-up to #24331

- Require absolute local paths for `minikube start --iso-url=file://...`. A Windows drive-relative path could previously resolve against that drive’s current dire...

🔗 [Link](https://github.com/kubernetes/minikube/pull/24334)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145351: [Flaking Test] [sig-network] k8s.io/kubernetes/test/integration/servicecidr: TestServiceAllocNewServiceCIDR

### Which jobs are flaking?

`ci-kubernetes-integration-master`

- https://prow.k8s.io/view/gs/kubernetes-ci-logs/logs/ci-kubernetes-integration-master/2136137693816426496

### Which tests are flaking?

`k8s.io/kubernetes/test/integration/servicecidr` - `TestServiceAllocNewServiceCIDR`

### Since wh...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145351)

**Metadata:**
- Created: 2026-12-24
- Comments: 2
- State: open

### kubernetes/kubernetes#145350: [Flaking Test] [sig-api-machinery] k8s.io/apiextensions-apiserver/test/integration: TestApplyCRDuringCRDFinalization

### Which jobs are flaking?

`ci-kubernetes-integration-master`

- https://prow.k8s.io/view/gs/kubernetes-ci-logs/logs/ci-kubernetes-integration-master/2135849542648598528
- https://prow.k8s.io/view/gs/kubernetes-ci-logs/logs/ci-kubernetes-integration-master/2136106990575816704

### Which tests are ...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145350)

**Metadata:**
- Created: 2026-12-24
- Comments: 2
- State: open

### kubernetes/kubernetes#145344: VAP with a built-in paramKind makes aggregated API servers unready if they cannot list that type

### What happened?

I created a ValidatingAdmissionPolicy for ConfigMaps with `paramKind: v1/ResourceQuota`, and a binding. A few seconds later `/readyz` of an aggregated API server (sample-apiserver v0.38.0) returned `[-]informer-sync failed`. Its log has `resourcequotas is forbidden: User "system:...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145344)

**Metadata:**
- Created: 2026-12-24
- Comments: 3
- State: open

### kubernetes/kubernetes#145339: apiserver: stalled watchers silently miss events that share a resourceVersion during resync

### What happened?

When `WatchCacheStallResume` is enabled, a watcher that stalls and resumes from the watch cache history can silently miss events that share a `resourceVersion`.

Events from the same etcd transaction share a `resourceVersion`. The resync logic uses `dispatchedResourceVersion` to ...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145339)

**Metadata:**
- Created: 2026-12-24
- Comments: 3
- State: open

### kubernetes/kubernetes#145337: StorageVersionMigration: a second migration of a CRD removes old versions from status.storedVersions before migrating objects

### What happened?

A second StorageVersionMigration of the same CRD removes the old version from the CRD's `status.storedVersions` as soon as it starts, before any object is migrated. If that migration fails or gets stuck, objects are still stored in the old version, but the API server lets me remo...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145337)

**Metadata:**
- Created: 2026-12-24
- Comments: 1
- State: open

### kubernetes/kubernetes#145354: kubeadm: add unit tests for BootstrapToken defaulting

#### What type of PR is this?

/kind cleanup
/area kubeadm
/sig cluster-lifecycle

#### What this PR does / why we need it:

Adds direct unit tests for `SetDefaults_BootstrapToken`, covering:

- default TTL, usages, and groups for an empty bootstrap token;
- defaults for a nil TTL and zero-length us...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145354)

**Metadata:**
- Created: 2026-12-25
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145353: test/integration/servicecidr: fix TestServiceAllocNewServiceCIDR flake

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145353)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145352: apiextensions-apiserver: fix TestApplyCRDuringCRDFinalization flake

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145352)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145349: client-go: distinguish RetryWatcher cancellation from watch startup failures

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

If a caller stops a RetryWatcher while the watch request is still being established, the client can return a wrapped context cancellation error. The watcher logs a failure and signals a retry even though its caller h...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145349)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145348: api: migrate Container.ImagePullPolicy to declarative validation

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Adds alpha declarative validation for the two checks in `validatePullPolicy`. After defaulting, the policy must be set to `Always`, `IfNotPresent`, or `Never`. The existing handwritten checks are marked as covere...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145348)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145347: kubelet: don't mutate shared PodStatus conditions in mergePodStatus

#### What type of PR is this?

/kind bug
/sig node

#### What this PR does / why we need it:

`syncPod` passes the cached `PodStatus` (`status.status`) to `mergePodStatus`. Its `Conditions` slice shares a backing array with the status cache and is returned without copying to concurrent readers by `G...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145347)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145346: client-go: name the resource in metadata informer logs

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

If a metadata informer gets a 404 from the API server, the log does not tell you which resource it was for. The type is always `*v1.PartialObjectMetadata`; there are two such lines in `test/e2e/invariants/logchec...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145346)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145345: client-go: shorten event notes that the API server rejects

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

An event with a note longer than 1024 bytes is lost: the API server rejects it, and the recorder in `tools/events` logs that and does not retry. The limit is only checked when `eventTime` is set, which `tools/record`...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145345)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145342: Job: leave the Pod template out of the immutable field error

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

When you change `spec.template` of a Job, the error contains the whole new Pod template, and "field is immutable" is at the very end of it. #118645 shows what that looks like in kubectl.

With this PR the error i...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145342)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145341: jsonpath: skip null lists when evaluating filters

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

When a JSONPath filter encounters a null list, it stops with an error even if a later list contains a match. This can happen when querying a collection of objects where a list field is null on some items.

Skip null ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145341)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145340: apiserver/cacher: prevent event loss when stalled watchers resume across events sharing a resourceVersion

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

A stalled watcher can silently miss events that share a `resourceVersion` when it resumes from the watch cache history.

Events from the same etcd transaction share a `resourceVersion`. If a watcher stalls partway th...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145340)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145338: svm: keep CRD stored versions until a migration succeeds

#### What type of PR is this?

/kind bug
/sig api-machinery

#### What this PR does / why we need it:

The storage version migrator can drop an old version from a CRD's `status.storedVersions` while objects are still stored in it. That version can then be removed from the CRD, and LIST of the whole ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145338)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145335: Reduce InterPodAffinity anti-affinity topology lookups

#### What type of PR is this?

/kind cleanup
/sig scheduling

#### What this PR does / why we need it:

The existing-pod anti-affinity check can scan every label on a candidate node, even when there are fewer cluster-wide anti-affinity topology pairs. Iterate over the smaller collection while preser...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145335)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145334: fix(conversion-gen): fixing bug in conversion-gen so autogenerated fu…

…nctions are discovered as well

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145334)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145333: Prevent lost scheduler wakeups when entities enter backoffQ

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

With `SchedulerPopFromBackoffQ` enabled, `Pop` can check an empty backoff queue and miss an enqueue notification before it waits. Hold the condition variable's lock during broadcast to close that window.

#### Which ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145333)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145331: kubelet: mask staticPodURLHeader values served by /configz

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Fixes #140101

When kubelet runs with `--manifest-url` and `--manifest-url-header` (the documented place for upstream manifest auth, e.g. `Authorization: Bearer ...`), `GET /configz` returned those header values in c...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145331)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145329: kubectl auth can-i: don't exit the process directly on "no"

#### What type of PR is this?

/kind bug
/sig cli
/area kubectl

#### What this PR does / why we need it:

`kubectl auth can-i` calls `os.Exit(1)` directly when the answer is "no". That bypasses `cmdutil.BehaviorOnFatal`, so a program that uses kubectl as a library is terminated by a normal "no" ans...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145329)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145327: docs: remove duplicated word in scheduler snapshot.go comment

Removes the duplicated word ('the the' -> 'the') in pkg/scheduler/backend/cache/snapshot.go.

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145327)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#62430: [zh-cn] 46 CJK Compatibility Ideographs in volumes.md, doubled particles, and Traditional Chinese script leaks

During a corpus localization audit of `content/zh-cn/`, we found the following verified defects (filing as an Issue due to CNCF EasyCLA):

### 1. 46 CJK Compatibility Ideographs in `content/zh-cn/docs/concepts/storage/volumes.md`
Normalization-unsafe CJK Compatibility Ideographs break in-page search...

🔗 [Link](https://github.com/kubernetes/website/issues/62430)

**Metadata:**
- Created: 2026-12-24
- Comments: 1
- State: open

### kubernetes/website#62345: Issue with k8s.io/releases/download/

I am unable to get the link to the binary to download kubernetes for windows after selecting the appropriate specifications. 

Go to the 'Install and Set Up kubectl on Windows' page -> Click on 'Kubernetes release page' link in the 'Install kubectl binary on Windows (via direct download or curl)' se...

🔗 [Link](https://github.com/kubernetes/website/issues/62345)

**Metadata:**
- Created: 2026-12-24
- Comments: 1
- State: open

### kubernetes/autoscaler#10943: dependabot(deps): bump sigs.k8s.io/cloud-provider-azure/pkg/azclient from 0.27.1 to 0.27.3 in /cluster-autoscaler

Bumps [sigs.k8s.io/cloud-provider-azure/pkg/azclient](https://github.com/kubernetes-sigs/cloud-provider-azure) from 0.27.1 to 0.27.3.
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/kubernetes-sigs/cloud-provider-azure/commit/0bdb28d91c331a2dbe46e4c422fab0627192177c"><code>...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10943)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10942: VPA: fix webhook ordering and webhook names in sidecar-containers.md

#### What type of PR is this?

/kind documentation

#### What this PR does / why we need it:

`vertical-pod-autoscaler/docs/sidecar-containers.md` said that mutating webhooks run "alphabetically by webhook names" and told users to rename webhooks (`zz.vpa.kubernetes.io`) so that VPA runs last. That ...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10942)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10941: [cluster-autoscaler-release-1.35] Report terminating instances as gone in AWS HasInstance

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it

Cherry-picks Ribhav Jain’s #10149 (a4e5a3960) onto the Cluster Autoscaler 1.35 release branch. AWS can still list a terminating instance after reducing desired capacity. Counting it as an existing node can hide an upc...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10941)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### envoyproxy/gateway#11089: Creating a referenced ServiceImport reconciles HTTPRoute but leaves GRPCRoute and TCPRoute stuck at BackendNotFound

*Description*:

When an HTTPRoute, a GRPCRoute, and a TCPRoute are created before their target multicluster ServiceImport resources exist, creating the ServiceImports and EndpointSlices resolves HTTPRoute immediately while GRPCRoute and TCPRoute stay stuck at ResolvedRefs=False with BackendNotFound ...

🔗 [Link](https://github.com/envoyproxy/gateway/issues/11089)

**Metadata:**
- Created: 2026-12-25
- Comments: 0
- State: open

### envoyproxy/gateway#11087: Relabeling or detaching an EndpointSlice from a Service leaves stale endpoints active in Envoy EDS

*Description*:

When the kubernetes.io/service-name label on a manually managed EndpointSlice is changed away from a routed selectorless Service, Envoy Gateway filters out the update event and Envoy keeps forwarding requests to the detached pod IP instead of returning 503.

Detaching or relabeling a...

🔗 [Link](https://github.com/envoyproxy/gateway/issues/11087)

**Metadata:**
- Created: 2026-12-24
- Comments: 0
- State: open

### envoyproxy/gateway#11080: Renaming a rate-limited HTTP listener drains connections to other hosts on the same port with XDSNameSchemeV2

## Description

With `XDSNameSchemeV2` enabled, renaming HTTP listener `http-a` changes the rate limit filter domain on the shared `tcp-80` Listener. This drains existing connections to `b.example.com` even though its listener and route are unchanged.

## Reproduction

The following reproduces the L...

🔗 [Link](https://github.com/envoyproxy/gateway/issues/11080)

**Metadata:**
- Created: 2026-12-24
- Comments: 0
- State: open

### containerd/overlaybd: Development Build

## Bug Fixes
- prevent stale buffer writes in bk-download [#500](https://github.com/containerd/overlaybd/pull/500) ([LavenderQAQ](https://github.com/containerd/overlaybd/commit/f23fac2c48753a98ff9bd69a20c3866534e296cd))

🔗 [Link](https://github.com/containerd/overlaybd/releases/tag/latest)

**Metadata:**
- Version: latest
- Published: 2026-12-24
- Prerelease: Yes

### containerd/nydus-snapshotter: Nydus Snapshotter v0.16.2 Release

## What's Changed
* fix(daemonconfig): honor mirror path with override_path by @tianqiliu-fireworks in https://github.com/containerd/nydus-snapshotter/pull/808
* fix(snapshot): preserve Docker init layers above Nydus rootfs by @darsyhuang in https://github.com/containerd/nydus-snapshotter/pull/809
* ci(release): stop publishing the s390x snapshotter image by @NopeCharon in https://github.com/containerd/nydus-snapshotter/pull/813
* fix(parser): reject unknown units in memory limit by @RaphaelFakh...

🔗 [Link](https://github.com/containerd/nydus-snapshotter/releases/tag/v0.16.2)

**Metadata:**
- Version: v0.16.2
- Published: 2026-12-24
- Prerelease: No


---

*This content was automatically collected on 2026-12-25 04:36:05*
