---
title: "Upstream Github - 2026-12-06"
description: "CNCF upstream activity from github"
pubDate: 2026-12-06
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/flake", "sig/apps", "kind/failing-test", "needs-triage", "kind/bug", "sig/auth", "triage/accepted", "sig/node", "pr", "area/apiserver", "sig/api-machinery", "size/M", "release-note-none", "approved", "cncf-cla: yes", "needs-priority", "area/kubectl", "size/XS", "sig/cli", "needs-ok-to-test", "do-not-merge/release-note-label-needed", "do-not-merge/needs-kind", "kind/regression", "area/test", "release-note", "size/L", "sig/testing", "sig/scheduling", "sig/storage", "do-not-merge/hold", "area/kubelet", "size/S", "wg/device-management", "size/XL", "cncf-cla: no", "do-not-merge/contains-merge-commits", "lgtm", "minikube", "area/artifacts", "sig/k8s-infra", "area/registry.k8s.io", "k8s.io", "area/cluster-autoscaler", "ok-to-test", "area/dependency", "autoscaler", "language/ko", "area/localization", "website", "language/it", "prometheus", "release", "blackbox_exporter"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### prometheus/blackbox_exporter: 0.30.0 / 2026-12-05

* [FEATURE] Add the `probe_tls_key_exchange_info` metric with a `key_exchange`
  label. #1755
* [SECURITY] Update brotli to v1.3.0 to fix GO-2026-6888. #1729 #1750
* [BUGFIX] HTTP probe: Send a Content-Length instead of a chunked body for
  regular `body_file` requests. #1712
* [BUGFIX] Return debug-level logs for `debug=true` probe requests, independent
  of `--log.prober`. #1737
* [BUGFIX] Do not decode valid target URLs a second time, which rewrote escapes
  such as `%2F`, `%26`, `%25...

🔗 [Link](https://github.com/prometheus/blackbox_exporter/releases/tag/v0.30.0)

**Metadata:**
- Version: v0.30.0
- Published: 2026-12-05
- Prerelease: No

## Updates

### kubernetes/kubernetes#144700: Flaky ReplicationController e2e test "rc manager never added the failure condition"

### Failure cluster [7dca62c9900191b55100](https://go.k8s.io/triage#7dca62c9900191b55100)

##### Error text:
```
[FAILED] verify the controller failure condition for "condition-test" in namespace "replication-controller-909": rc manager never added the failure condition for rc "condition-test": []v1...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144700)

**Metadata:**
- Created: 2026-12-05
- Comments: 2
- State: open

### kubernetes/kubernetes#144699: Release branches accept and sign ML-DSA CertificateSigningRequests once built with Go 1.27

### What happened?

https://github.com/kubernetes/release/issues/4410 plans to build release-1.37, release-1.36 and release-1.35 with Go 1.27. Go 1.27 adds ML-DSA to `crypto/x509` (https://github.com/golang/go/commit/4e51025e3e18a59c6094652ad4e41213e1e8fc4a).

On those branches `validateCSR` in `pkg...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144699)

**Metadata:**
- Created: 2026-12-05
- Comments: 4
- State: open

### kubernetes/kubernetes#144684: Node keeps status.declaredFeatures after its kubelet is replaced by one that does not declare features

### What happened?

When the kubelet on a node is replaced by one that does not declare features, the Node keeps the `status.declaredFeatures` list that the previous kubelet wrote. kube-scheduler then treats the node as if it had those features.

I replaced the v1.37.0 kubelet of a kind worker with ...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144684)

**Metadata:**
- Created: 2026-12-05
- Comments: 3
- State: open

### kubernetes/kubernetes#144702: apiserver: encode the 401 and the invalid-timeout 400 with metav1.Unversioned

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Follow-up to https://github.com/kubernetes/kubernetes/pull/144698. Two more places write a `Status` error and ask for an encoder for the group and version in the request path: [`Unauthorized`](https://github.com/kube...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144702)

**Metadata:**
- Created: 2026-12-06
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144701: kubectl: clarify rollout status with terminating Pods

Clarifies kubectl rollout status help text: a successful Deployment rollout can be reported while Pods from a previous ReplicaSet are still terminating; workflows that require those Pods to exit must wait for their deletion separately; and the help text links to the terminating Deployment Pods docum...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144701)

**Metadata:**
- Created: 2026-12-06
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144698: apiserver: do not keep a codec identifier per path in the not-found 404

#### What type of PR is this?

/kind bug
/kind regression

#### What this PR does / why we need it:

Since https://github.com/kubernetes/kubernetes/pull/138219 the not-found handler writes its 404 as a `Status` and asks for an encoder for the group and version in the request path. `versioning.NewCod...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144698)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144697: Add resourceclaims/driver permission to built-in DRA roles

Fixes partially #138149

#### What type of PR is this?
/kind bug

#### What this PR does / why we need it:
Grant arbitrary-node update and patch on resourceclaims/driver to system:kube-scheduler and the resource-claim-controller, gated by DRAResourceClaimGranularStatusAuthorization, alongside the ex...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144697)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144696: Job: don't apply FailJob rules to Pods deleted by the Job controller

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Pods deleted by the Job controller itself (on suspend, or when lowering parallelism) lose the tracking finalizer and are not counted as failed, but `getFailJobMessage` still matched them against `FailJob` rules. A co...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144696)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144695: VolumeBinding: score a StorageClass whose CSIStorageCapacity reports no capacity

#### What type of PR is this?

/kind bug
/sig scheduling
/sig storage

#### What this PR does / why we need it:

This is the scoring follow-up discussed on #143949. #143949 stops the `VolumeBinding` Score crash when the CSIStorageCapacity that Filter matched sets only `maximumVolumeSize`, by skippin...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144695)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144694: MutatingAdmissionPolicy: convert map and list literals nested in a list or map

#### What type of PR is this?

/kind bug
/sig api-machinery

#### What this PR does / why we need it:

A MutatingAdmissionPolicy that puts a CEL map or list literal inside a list or map fails at admission. For example:

```
Object{
  spec: Object.spec{
    template: Object.spec.template{
      spec:...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144694)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144692: kubectl debug: error on unknown --set-image container names

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Report unknown `--set-image` container names instead of silently ignoring them when copying a Pod. Validation reuses the image override loop, preserves wildcard behavior, and keeps errors deterministic.

#### Which i...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144692)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144691: kubelet: handle missing CRI image filesystem usage

#### What type of PR is this?

/kind bug
/sig node

#### What this PR does / why we need it:

The CRI stats provider dereferences `FilesystemUsage.UsedBytes` without checking whether the runtime supplied it. An incomplete image filesystem response can therefore panic while collecting kubelet statist...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144691)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144689: kubelet: retry filesystem detection after split-disk error

#### What type of PR is this?

/kind bug
/sig node

#### What this PR does / why we need it:

When `KubeletSeparateDiskGC` is disabled and the runtime reports a split filesystem, the first eviction-manager sync returns an error after setting `dedicatedImageFs`. Later syncs skip filesystem detection,...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144689)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144688: DRA kubeletplugin: check the claim UID in UpdateRequestMetadata

#### What type of PR is this?

/kind bug
/sig node
/wg device-management

#### What this PR does / why we need it:

`UpdateRequestMetadata` finds the metadata file of a request by the namespace and name of the claim. It also takes the claim UID, but did not compare it with the UID in the file. A lat...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144688)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144687: DRA kubeletplugin: fail the claim when device metadata cannot be written

#### What type of PR is this?

/kind bug
/sig node
/wg device-management

#### What this PR does / why we need it:

With device metadata enabled, `NodePrepareResources` writes a metadata file and a metadata CDI spec for each request after the driver has prepared a claim. When one of these writes fai...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144687)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144686: tainteviction: add regression test for reschedule after completion

## What this PR does / why we need it

Adds `TestRescheduleAfterCompletion` to `timed_workers_test.go` as a regression test for the bug reported in #107543.

**The bug:** When a node was tainted, a pod evicted, the node untainted (pod recreated), and then the node tainted again, the second eviction ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144686)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144682: apiserver/cacher: shrink the watch cache ring after a burst goes idle

Fixes #139250
/kind bug
/sig api-machinery

`resizeCacheLocked` is the only path that shrinks a watch-cache ring, and it runs only from `updateCache` when a new event arrives. Both the grow and shrink branches also require `isCacheFullLocked()`.

After a burst, the ring is often no longer full and t...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144682)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144681: kubelet: preserve CPU quantities in sandbox resource updates

#### What type of PR is this?

/kind bug
/sig node

#### What this PR does / why we need it

Sandbox updates subtract CPU overhead after converting the pod's quantities to shares and quota. Capping and rounding make that subtraction lossy. A 300-CPU request with 100 CPUs of overhead receives 159744 ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144681)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24190: Kicbase/ISO: Update cri-dockerd from v0.4.10 to v0.4.11

The cri-dockerd project released a [new version](https://github.com/Mirantis/cri-dockerd)

This PR was auto-generated by `make update-cri-dockerd-version` using [update-cri-dockerd-version.yml](https://github.com/kubernetes/minikube/tree/master/.github/workflows/update-cri-dockerd-version.yml) CI Wo...

🔗 [Link](https://github.com/kubernetes/minikube/pull/24190)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/k8s.io#10287: e2e-test-images: promote agnhost 2.68.0

**What this PR does / why we need it**:

Follow up to https://github.com/kubernetes/kubernetes/pull/144693 to promote the `agnhost` `2.68.0` image. It is built with go-oidc v3.22.0, which verifies ML-DSA keys from a JWKS URL.

**Special notes for your reviewer**:

Ran:
```sh
docker buildx imagetools...

🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10287)

**Metadata:**
- Created: 2026-12-06
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10797: dependabot(deps): bump the release-1-37-deps group across 1 directory with 7 updates

Bumps the release-1-37-deps group with 7 updates in the /cluster-autoscaler directory:

| Package | From | To |
| --- | --- | --- |
| [github.com/Azure/azure-sdk-for-go/sdk/storage/azblob](https://github.com/Azure/azure-sdk-for-go) | `1.8.3` | `1.8.4` |
| [golang.org/x/crypto](https://github.com/gol...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10797)

**Metadata:**
- Created: 2026-12-05
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#60095: [ko] Translate content/en/docs/tasks/administer-cluster/nodelocaldns.md into Korean

**This is a Feature Request**

**What would you like to be added**

Translate `content/en/docs/tasks/administer-cluster/nodelocaldns.md` into Korean

**Website Link**

- English: https://kubernetes.io/docs/tasks/administer-cluster/nodelocaldns/

**Why is this needed**

This page is not translated ye...

🔗 [Link](https://github.com/kubernetes/website/issues/60095)

**Metadata:**
- Created: 2026-12-05
- Comments: 1
- State: open

### kubernetes/website#60091: [it] Homepage header is broken on desktop: no nav bar, "Cominciamo!" / "Documentazione" blocks overlap the H1

**This is a Bug Report**

**Problem:**

On https://kubernetes.io/it/ at a desktop width (1280×800, Chromium), the top of the homepage doesn't match the English one:

- There is no top navigation bar (English shows Documentation, Kubernetes Blog, Training, ..., the version and language pickers).
- In...

🔗 [Link](https://github.com/kubernetes/website/issues/60091)

**Metadata:**
- Created: 2026-12-05
- Comments: 1
- State: open


---

*This content was automatically collected on 2026-12-06 05:45:26*
