---
title: "Upstream Github - 2026-12-13"
description: "CNCF upstream activity from github"
pubDate: 2026-12-13
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "sig/apps", "needs-triage", "area/kubelet", "sig/node", "kind/feature", "sig/auth", "kind/bug", "sig/api-machinery", "sig/storage", "pr", "release-note", "size/L", "cncf-cla: yes", "needs-ok-to-test", "needs-priority", "size/M", "cncf-cla: no", "sig/network", "kind/cleanup", "area/test", "sig/testing", "ok-to-test", "area/apiserver", "size/S", "kind/flake", "release-note-none", "approved", "area/release-eng", "sig/release", "do-not-merge/release-note-label-needed", "do-not-merge/cherry-pick-not-approved", "kind/dependency", "do-not-merge/work-in-progress", "size/XS", "sig/docs", "do-not-merge/hold", "kind/documentation", "website", "kops", "sig/contributor-experience", "area/access", "area/groups", "sig/k8s-infra", "k8s.io", "size/XXL", "tide/merge-method-squash", "area/infra", "area/dns", "area/prow", "area/terraform", "area/infra/gcp", "lgtm", "area/jobs", "area/config", "test-infra", "area/vertical-pod-autoscaler", "kind/api-change", "area/helm-charts", "autoscaler", "prometheus", "release", "client_ruby", "containerd"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### prometheus/client_ruby: v5.0.0

# 5.0.0 / 2026-08-30

_**Codename:** I can't believe it's not CGI_

## Small improvements

- [#327](https://github.com/prometheus/client_ruby/pull/327), [#330](https://github.com/prometheus/client_ruby/pull/330) Add Ruby 4.0 support: We now support Ruby 4.0. `CGI` was removed from the default gems, so we've changed our internal uses of it to `URI`.

## Breaking changes

- [#328](https://github.com/prometheus/client_ruby/pull/328), [#335](https://github.com/prometheus/client_ruby/pull/3...

🔗 [Link](https://github.com/prometheus/client_ruby/releases/tag/v5.0.0)

**Metadata:**
- Version: v5.0.0
- Published: 2026-12-13
- Prerelease: No

## Updates

### kubernetes/kubernetes#144913: Garbage collector removes a solid ownerReference that shares a UID with a dangling ownerReference, orphaning the dependent

### What happened?

When a dependent object has two ownerReferences with the same UID — one "solid" (pointing at an existing owner) and one "dangling" (pointing at a non-existent object with different apiVersion/kind/name but the same UID) — the garbage collector correctly classifies them separately...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144913)

**Metadata:**
- Created: 2026-12-13
- Comments: 3
- State: open

### kubernetes/kubernetes#144912: Kubelet should trigger certificate rotation when the configured key algorithm changes

### What would you like to be added?

When an operator explicitly changes `clientCertificateKeyAlgorithm` or `serverCertificateKeyAlgorithm`, the kubelet should initiate certificate rotation if the existing certificate's public key does not match the configured algorithm.

The kubelet should continu...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144912)

**Metadata:**
- Created: 2026-12-13
- Comments: 4
- State: open

### kubernetes/kubernetes#144909: apiextensions: an existing duplicate in one list turns off set/map uniqueness checks for every list on update

### What happened?

On an update of a custom resource the uniqueness check for `x-kubernetes-list-type: set` and `map` is skipped for the whole new object as soon as the old object has one uniqueness violation anywhere ([`strategy.go`](https://github.com/kubernetes/kubernetes/blob/b63bb470f728d1215e...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144909)

**Metadata:**
- Created: 2026-12-12
- Comments: 1
- State: open

### kubernetes/kubernetes#144904: RWX volume is permanently stranded in NodeResizeInfeasible when one node fails node expansion after another node already completed it

/sig storage
/kind bug

### What happened?

For a ReadWriteMany (RWX) PVC mounted on several nodes, the kubelet runs node
expansion independently on each node. If one node finishes node expansion
successfully — `pvc.status.capacity` reaches the requested size and the storage
resize status is cleared...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144904)

**Metadata:**
- Created: 2026-12-12
- Comments: 1
- State: open

### kubernetes/kubernetes#144916: apiextensions: scope listType ratcheting to lists already invalid

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

On update, a CR whose old object had a set/map uniqueness violation in one list skipped the uniqueness check for every list in the object. So a new duplicate in a different, previously valid list got through.

This a...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144916)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144915: clientcmd: ignore empty KUBECONFIG paths

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Ignore empty entries when parsing KUBECONFIG in both the default loader and kubectl's config path options. An empty entry must not be chosen as the destination for a new kubeconfig or used to create a lock in the wor...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144915)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144914: Reuse numeric target ports when reconciling EndpointSlices

#### What type of PR is this?

/kind cleanup
/sig network

#### What this PR does / why we need it:

For a Service with a single `targetPort: 8080` and 1,000 eligible Pods, the EndpointSlice controller builds and hashes the same port list 1,000 times per address family. It does this even when only o...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144914)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144911: Don't record ownership of dropped fields for pods/resize and pods/ephemeralcontainers

#### What type of PR is this?

/kind bug
/sig api-machinery
/sig node

#### What this PR does / why we need it:

Server-side apply to pods/resize and pods/ephemeralcontainers records ownership of every field in the applied object, including fields the subresource strategy drops (labels, activeDeadli...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144911)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144910: kubelet: don't panic resizing a pod in place when there are no pod cgroups

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

If the kubelet runs with `cgroupsPerQOS: false`, it keeps no pod-level cgroups. `GetPodCgroupConfig` on its pod container manager returns no config, and `doPodResizeAction` dereferences that config. So any in-place r...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144910)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144908: apiserver/audit: set objectRef.name on generateName creates

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

The audit event of a create request has an empty `objectRef.name` when the object is created with `metadata.generateName`. The name is only ever filled from the request URL ([`LogRequestMetadata`](https://github.com/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144908)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144907: e2e: wait for the garbage collector before the CRD orphan test

#### What type of PR is this?

/kind flake
/sig api-machinery

#### What this PR does / why we need it:

The e2e test `Garbage collector should support orphan deletion of custom resources` fails in about 1 run in 200, because it deletes the owner before the garbage collector has started to watch the...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144907)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144906: [release-1.35] Update build images to Go 1.26.12

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144906)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144905: kubelet: avoid overwriting completed RWX PVC resize status with NodeResizeInfeasible

#### What type of PR is this?

/kind bug
/sig storage

#### What this PR does / why we need it:

For a `ReadWriteMany` (RWX) PVC mounted on multiple nodes, kubelet runs node expansion independently on each node. Once one node finishes node expansion (`pvc.status.capacity >= targetSize` and `allocate...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144905)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/website#60757: Add v1.38 to release schedule

/hold
This PR adds the v1.38 schedule entry

| Field | Rule |
| --- | --- |
| targetDate | Patch releases land on the 2nd Tuesday of the month (the handbook says Wednesday; the file says Tuesday)
| cherryPickDeadline | The Friday before targetDate
| endOfLifeDate | The 28th, 14 months after the rele...

🔗 [Link](https://github.com/kubernetes/website/pull/60757)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kops#19190: InstanceGroup nodeLabels are not validated as Kubernetes labels; one invalid label stops kops-controller applying all node labels

/kind bug

**1. What `kops` version are you running?**

`master` at fe02ec25bbc2e50ad103cc05c6a0ea31903304e1. The check has been the same since 9f5ba43445 ("Validate labels", `v1.19.0-alpha.4`), through `v1.37.0-beta.1`.

**2. What Kubernetes version are you running?**

Any.

**3. What cloud provide...

🔗 [Link](https://github.com/kubernetes/kops/issues/19190)

**Metadata:**
- Created: 2026-12-12
- Comments: 0
- State: open

### kubernetes/kops#19189: Negative kubeAPIBurst on an InstanceGroup passes validation and every kubelet in the group fails to start

/kind bug

**1. What `kops` version are you running?**

`master` at fe02ec25bbc2e50ad103cc05c6a0ea31903304e1 (`kubeAPIBurst` was added in 5b82f5126d, PR #18904, targeted for 1.38).

**2. What Kubernetes version are you running?**

Any. The kubelet rejects negative values in its own config validation...

🔗 [Link](https://github.com/kubernetes/kops/issues/19189)

**Metadata:**
- Created: 2026-12-12
- Comments: 0
- State: open

### kubernetes/kops#19188: defaultLoadBalancerScheme is not validated and is rendered unquoted, so a newline adds extra objects to the aws-load-balancer-controller addon

/kind bug

**1. What `kops` version are you running?**

`master` at fe02ec25bbc2e50ad103cc05c6a0ea31903304e1 (the field was added in dd38d021a8 after `v1.37.0-beta.1`, so it is not in a release yet).

**2. What Kubernetes version are you running?**

Not cluster-specific. Reproduced with kops' mock A...

🔗 [Link](https://github.com/kubernetes/kops/issues/19188)

**Metadata:**
- Created: 2026-12-12
- Comments: 0
- State: open

### kubernetes/k8s.io#10324: groups: remove departed moderators from moderators@

**What this PR does / why we need it**:

Removes six people who are no longer on the Slack moderator list, as confirmed by jberkus. Adds Sean McGinnis and Champbreed as members.

🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10324)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: No

### kubernetes/k8s.io#10322: Upgrade octodns to a newer version and simplify the configuration

I upgraded Octodns to a modern version that solves all the hacks present in this repo.

Also:
1. I removed the canary zones as we don't use them
2. Running octodns is as easy as 3 commands
```bash
# Validate the zone configs:
uv run --locked octodns-validate --config-file octodns-config.yaml...

🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10322)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38447: modernise octodns

Part of https://github.com/kubernetes/k8s.io/pull/10322
/hold

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38447)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10863: AEP-8515 Implementation

#### What type of PR is this?

/kind feature
/kind api-change

#### What this PR does / why we need it:

WIP

#### Which issue(s) this PR fixes:
<!--
*Automatically closes linked issue when PR is merged.
Usage: `Fixes #<issue number>`, or `Fixes (paste link of issue)`.
_If PR is about `failing-tests...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10863)

**Metadata:**
- Created: 2026-12-13
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/autoscaler#10862: AEP-7862: Add a Percentage type to CPUStartupBoost

#### What type of PR is this?

/kind feature


#### What this PR does / why we need it:

After discussion in [AEP-8515](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler/enhancements/8515-support-custom-request-to-limit-ratio) we discussed how Factor was limiting, as the s...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10862)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### containerd/containerd#14767: Remapping rootfs for userns fails on images with hardlinks: "container ID N cannot be mapped to a host ID"

### Description

While investigating some `hostUsers: false` setups on Kind, I came across some weird behaviour which only happened with busybox image, not alpine.

I tried to minimize the findings to a containerd-only situation.

When a container with user namespaces is created through the chown fa...

🔗 [Link](https://github.com/containerd/containerd/issues/14767)

**Metadata:**
- Created: 2026-12-13
- Comments: 3
- State: open

### containerd/containerd#14761: runc shim: restored task has no cgroup, so metrics fail and OOM events are not published

### Description

After a task is restored from a checkpoint, the runc v2 shim doesn't know the container's cgroup. Because of this:

- `Stats` returns `NotFound: cgroup does not exist`. `ctr task metrics` prints `no metrics received`, and `docker stats` shows 0B for a container started with `docker ...

🔗 [Link](https://github.com/containerd/containerd/issues/14761)

**Metadata:**
- Created: 2026-12-12
- Comments: 0
- State: open


---

*This content was automatically collected on 2026-12-13 11:37:26*
