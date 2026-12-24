---
title: "Upstream Github - 2026-12-24"
description: "CNCF upstream activity from github"
pubDate: 2026-12-24
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "sig/scheduling", "sig/node", "kind/feature", "needs-triage", "wg/device-management", "kind/bug", "sig/cli", "needs-sig", "sig/auth", "sig/api-machinery", "sig/instrumentation", "pr", "area/kubelet", "size/M", "release-note-none", "cncf-cla: yes", "needs-ok-to-test", "needs-priority", "area/test", "kind/cleanup", "size/S", "kind/api-change", "sig/apps", "sig/testing", "sig/cluster-lifecycle", "size/L", "area/kubeadm", "area/kubectl", "release-note", "do-not-merge/needs-kind", "sig/network", "approved", "do-not-merge/hold", "kind/documentation", "size/XS", "ok-to-test", "kind/regression", "priority/backlog", "triage/accepted", "area/vertical-pod-autoscaler", "autoscaler", "kubectl", "node-problem-detector", "language/zh", "website", "do-not-merge/work-in-progress", "lgtm", "language/en", "prometheus", "release", "common", "envoyproxy", "gateway", "containerd", "nerdctl", "accelerated-container-image"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#145299: Allow Pod Security Admission to account for kubelet seccomp defaults

**What would you like to be added?**

An opt-in configuration allowing cluster administrators to tell Pod Security Admission that `RuntimeDefault` seccomp is guaranteed across all nodes.

The Restricted policy could then accept omitted `seccompProfile` fields while continuing to reject explicitly `U...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145299)

**Metadata:**
- Created: 2026-12-23
- Comments: 3
- State: open

### kubernetes/autoscaler#10940: VPA: keep finished pods' memory peaks in checkpoints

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

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10940)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#62097: KEP-6371: External Node Liveness Detection docs in v1.39

### Description

Placeholder docs PR for [KEP-6371: External Node Liveness Detection](https://github.com/kubernetes/enhancements/issues/6371), now targeting alpha in v1.39.

This PR:
- Adds the `ExternalNodeLivenessDetection` feature gate page.
- Adds an "External node liveness detection" section to...

🔗 [Link](https://github.com/kubernetes/website/pull/62097)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: Yes

## Updates

### kubernetes/kubernetes#145315: DRA: Reduce DynamicResources.PreFilter per-pod O(N) overhead under high pod churn

### What would you like to be added?

Reduce the expensive per-pod O(N) overhead in `DynamicResources.PreFilter` by caching and reusing DRA state across scheduling cycles instead of rebuilding it on every pod.

#### Current behavior
- Per-pod full ResourceSlice list copy (`O(N_slices)`)
  - On every...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145315)

**Metadata:**
- Created: 2026-12-23
- Comments: 1
- State: open

### kubernetes/kubernetes#145312: kuberc defaults misbehavior when defined for not existing subcommands

### What happened?

When working on support of kuberc for [kubecolor](https://github.com/kubecolor/kubecolor) I noticed strange behavior in kubectl with defined kuberc file:

```yaml
apiVersion: kubectl.config.k8s.io/v1beta1
kind: Preference
defaults:
  - command: get
    options:
      - name: name...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145312)

**Metadata:**
- Created: 2026-12-23
- Comments: 2
- State: open

### kubernetes/kubernetes#145311: DRA: Support voluntary early release of ResourceClaims by running Pods

### What would you like to be added?

I would like Kubernetes Dynamic Resource Allocation (DRA) to support voluntary early release of ResourceClaims while a Pod is still running.

Currently, devices such as GPUs remain allocated for the lifetime of a consuming Pod, even after the application no long...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145311)

**Metadata:**
- Created: 2026-12-23
- Comments: 1
- State: open

### kubernetes/kubernetes#145309: Coordinated leader election stalls when an expired Lease’s holder is reselected

### What happened?

During a controlplane rolling update with CoordinatedLeaderElection enabled, we noticed that kube-scheduler had no leader for > 98 minutes. The scheduler lease entered this state:
- holderIdentity referenced Scheduler B
- preferredHolder referenced Scheduler A's previous identity...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145309)

**Metadata:**
- Created: 2026-12-23
- Comments: 2
- State: open

### kubernetes/kubernetes#145303: AuthenticationConfiguration validation ignores map-index access for email and email_verified claims

### What happened?

When validating `AuthenticationConfiguration`, `hasSelectExp` only checks `Expr_SelectExpr` (`claims.email`) and `operators.OptSelect` (`claims.?email`), and misses map-index operators `operators.Index` (`claims["email"]` / `claims['email']`) and `operators.OptIndex` (`claims[?"e...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145303)

**Metadata:**
- Created: 2026-12-23
- Comments: 2
- State: open

### kubernetes/kubernetes#145302: Standalone generic API servers register the NativeHistograms feature gate but never apply it

﻿### What happened?
Standalone generic API servers register the `NativeHistograms` feature gate but never call `metricsfeatures.ApplyFeatureGates`.
`ApplyFeatureGates` copies the gate into the metrics package. It must run before histograms are created. On current master it is called by kube-apiserve...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145302)

**Metadata:**
- Created: 2026-12-23
- Comments: 2
- State: open

### kubernetes/kubernetes#145319: kubelet: run pod strategy preparation on static pods

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

When kubelet decodes static pod manifests from disk or HTTP, it applies scheme defaulting and validation but never calls `podStrategy.PrepareForCreate` or `PrepareForUpdate`. This leaves fields set by the pod strateg...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145319)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145318: api: migrate PodSpec.DNSPolicy to declarative validation

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Adds alpha declarative validation for the two checks in `validateDNSPolicy`: the policy must be non-empty and one of the four supported values. The existing checks are marked as covered by declarative valid...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145318)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145317: kubeadm: increase ut converage for joinconfiguration

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145317)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145316: fix taint node/name issue

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145316)

**Metadata:**
- Created: 2026-12-24
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145314: kubectl: skip kuberc defaults with arguments in the command name

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

Cobra resolves `get pods` to the `get` command and returns `pods` as an argument. kuberc ignored that argument, so a namespace default for `get pods` also affected `kubectl get secrets`.

Skip defaults with ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145314)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145313: addons: bump kube-network-policies to v1.2.0

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Update the `kube-network-policies` cluster addon from `v1.1.0` to `v1.2.0` (https://github.com/kubernetes-sigs/kube-network-policies/releases/tag/v1.2.0) and align the DaemonSet manifest with upstream `install.ya...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145313)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145310: fix(apiserver): reset expired leases when reselecting the same holder

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145310)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145308: kubectl: reject set env modify and remove conflicts from stdin

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

`kubectl set env` rejects modifying and removing the same variable in one command, but variables read from stdin with `-` were not tracked, so the removal silently won. This records them so the existing chec...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145308)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145307: kubectl expose: document namespace used with -f

#### What type of PR is this?

/kind documentation
/sig cli
/area kubectl

#### What this PR does / why we need it:

`kubectl expose -f` without `-n` creates the Service in the current namespace, not the namespace set in the file. `--dry-run=client` prints the Service without a namespace unless `-n`...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145307)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145306: kubectl set subject: document namespace for --serviceaccount=:NAME

#### What type of PR is this?

/kind documentation
/sig cli
/area kubectl

#### What this PR does / why we need it:

`kubectl set subject --serviceaccount=:NAME` fills an empty namespace with the current namespace from the kubeconfig or `--namespace`. It does not use the namespace of the RoleBinding...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145306)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145305: kubeadm: validate --certificate-key before creating a token

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`kubeadm token create --certificate-key <key>` without `--print-join-command` returns an error, but only after the bootstrap token has already been created on the cluster.

The command looks like it failed, but it le...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145305)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145304: Apply NativeHistograms feature gate in standalone generic API servers

#### What this PR does / why we need it:

Standalone generic API servers register the NativeHistograms feature gate but never call metricsfeatures.ApplyFeatureGates. This PR applies the gate after feature gates are set and before clients and metrics are registered in sample-apiserver, apiextension...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145304)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145298: api: migrate PodSpec.SchedulingGates to declarative validation

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Migrates the validation of `PodSpec.SchedulingGates` to declarative validation tags at alpha:

- `SchedulingGates`: `+k8s:optional`, `+k8s:listType=map`, `+k8s:listMapKey=name`
- `PodSchedulingGate.name`: `+k8s:r...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145298)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145297: apimachinery: keep HTTP/2 health check settings on cloned transports

#### What type of PR is this?

/kind bug
/kind regression

#### What this PR does / why we need it:

Starting from Go 1.27+, `http.Transport.Clone()` drops HTTP/2 settings configured through x/net's `http2.ConfigureTransports`, so client-go's HTTP/2 health check is lost after CA rotation. You can re...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145297)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145296: kubelet: kill a container left in the created state before restarting it

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145296)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145294: kubectl describe: fix panic when an EndpointSlice port has no port number

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`kubectl describe service` and `kubectl describe ingress` crash with a nil pointer dereference when an EndpointSlice has a port entry without a port number. The field is optional and the API server accepts it.

With ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145294)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145290: Migrate PodSpec.HostnameOverride to declarative validation

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Adds alpha declarative validation for `PodSpec.HostnameOverride` in 1.39. The field may be omitted. When set, it must be a valid DNS subdomain of at most 64 bytes.

Marks the corresponding handwritten checks as c...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145290)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145289: kubeadm: add unit tests for API helper functions

#### What type of PR is this?

/kind cleanup
/area kubeadm
/sig cluster-lifecycle

#### What this PR does / why we need it:

Adds direct unit tests for exported kubeadm API helpers that currently have no targeted coverage:

- `MergeArgWithBase`: replace, append, and prepend merge methods.
- `Cluster...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145289)

**Metadata:**
- Created: 2026-12-23
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubectl#1937: kubectl set env -e - does not detect modify and remove conflicts

**What happened**:
`kubectl set env` rejects setting and removing the same variable in one command, but not when the variable is read from stdin. The removal silently wins and the command exits 0.

**What you expected to happen**:
The same error as when both are arguments:
`error: can not both modif...

🔗 [Link](https://github.com/kubernetes/kubectl/issues/1937)

**Metadata:**
- Created: 2026-12-23
- Comments: 2
- State: open

### kubernetes/kubectl#1936: kubectl port-forward silently ignores extra colon segments and forwards to the wrong port

### What happened?

`kubectl port-forward` accepts a port argument with more than one colon. It does not report an error. It uses the first number as both the local and the remote port and ignores the rest.

| Argument | Used as |
|---|---|
| `9000:80:junk` | `9000` (local 9000, remote 9000) |
| `90...

🔗 [Link](https://github.com/kubernetes/kubectl/issues/1936)

**Metadata:**
- Created: 2026-12-23
- Comments: 1
- State: open

### kubernetes/kubectl#1934: kubectl set env --list exits 0 when --resolve fails or given an unsupported resource

#### What happened

`kubectl set env --list` discards errors from `CalculatePatches` and exits `0`:

```console
$ kubectl set env pod/env-repro --list --resolve
# Pod env-repro, container app
# MY_SECRET from secret does-not-exist, key token
error retrieving reference for MY_SECRET: secrets "does-no...

🔗 [Link](https://github.com/kubernetes/kubectl/issues/1934)

**Metadata:**
- Created: 2026-12-23
- Comments: 2
- State: open

### kubernetes/kubectl#1933: kubectl get --watch -f empty.yaml panics with index out of range

#### What happened

Running `kubectl get -w -f` or `kubectl get --watch-only -f` on an empty file panics with `index out of range [0] with length 0`. The same panic occurs on empty stdin with `-f -`, a file with only comments, or a file with only `---`.

```console
$ touch empty.yaml
$ kubectl get -...

🔗 [Link](https://github.com/kubernetes/kubectl/issues/1933)

**Metadata:**
- Created: 2026-12-23
- Comments: 1
- State: open

### kubernetes/kubectl#1931: kubectl describe service and ingress panic when an EndpointSlice port has no port number

**What happened**:

`kubectl describe service` crashes with a nil pointer dereference if one of the Service's EndpointSlices has a port entry without a `port` value. `kubectl describe ingress` crashes the same way when a backend points at that Service.

Trimmed stack trace from kubectl v1.37.4:

```...

🔗 [Link](https://github.com/kubernetes/kubectl/issues/1931)

**Metadata:**
- Created: 2026-12-23
- Comments: 1
- State: open

### kubernetes/node-problem-detector#1427: [feature] health-checker: add opt-in exponential backoff between repairs

**What would you like to be added:**

An opt-in backoff between consecutive repairs in `health-checker`. After each repair that doesn't fix the component, health-checker waits longer before the next one (doubling from `--cooldown-time` up to a configurable cap), and resets once the component has sta...

🔗 [Link](https://github.com/kubernetes/node-problem-detector/issues/1427)

**Metadata:**
- Created: 2026-12-23
- Comments: 0
- State: open

### kubernetes/website#62144: [zh-cn] 46 CJK Compatibility Ideographs in storage/volumes.md and doubled-word typos in core zh-cn docs

During an automated orthography scan of `content/zh-cn/`, two small clusters of objective text issues stood out:

### 1. 46 CJK Compatibility Ideographs (`U+F900–U+FAFF`) in `content/zh-cn/docs/concepts/storage/volumes.md`
Around lines 310–350, words like `容器` (`U+F96B`), `执行` (`U+FA08`), `方便` (`U+F...

🔗 [Link](https://github.com/kubernetes/website/issues/62144)

**Metadata:**
- Created: 2026-12-24
- Comments: 1
- State: open

### kubernetes/website#62098: Add Meshery to the Other Tools page

**This is a Feature Request**

**What would you like to be added**

Add Meshery to the [Other Tools](https://kubernetes.io/docs/reference/tools/) page, in `content/en/docs/reference/tools/_index.md`, following the style of the existing entries. As a third-party project, the section would be marked w...

🔗 [Link](https://github.com/kubernetes/website/issues/62098)

**Metadata:**
- Created: 2026-12-23
- Comments: 1
- State: open

### prometheus/common: v0.75.0

## What's Changed
* expfmt: quote label names that contain colons by @krajorama in https://github.com/prometheus/common/pull/1045
* model: add LabelSet.FingerprintForLabels by @ultrotter in https://github.com/prometheus/common/pull/1049
* model: hash sorted names in place in LabelSet.FingerprintForLabels by @ultrotter in https://github.com/prometheus/common/pull/1053
* chore: update MAINTAINERS.md by @prometheus-org-infra[bot] in https://github.com/prometheus/common/pull/1059
* version: use...

🔗 [Link](https://github.com/prometheus/common/releases/tag/v0.75.0)

**Metadata:**
- Version: v0.75.0
- Published: 2026-12-23
- Prerelease: No

### envoyproxy/gateway#11063: GRPCRoute with RequestMirror filter fails with BackendNotFound and returns 500

*Description*:
Adding a RequestMirror filter to a GRPCRoute sets ResolvedRefs=False with BackendNotFound on the route status and makes Envoy return HTTP 500 for matching gRPC calls, even when the mirror Service exists in the same namespace with ready endpoints.

Expected: GRPCRoute resolves the Requ...

🔗 [Link](https://github.com/envoyproxy/gateway/issues/11063)

**Metadata:**
- Created: 2026-12-23
- Comments: 4
- State: open

### containerd/nerdctl: v2.4.5

## Changes
- Cherry-picks from `main` to `release/2.4` https://github.com/containerd/nerdctl/pull/5425
  - update containerd (2.4.4), runc (1.6.1) (#5423)

Full changes: https://github.com/containerd/nerdctl/milestone/73?closed=1

## Compatible containerd versions
This release of nerdctl is expected to be used with containerd v1.7 or later.
Some features may not work with other releases of containerd.

## About the binaries
- Minimal (`nerdctl-2.4.5-linux-amd64.tar.gz`): nerdctl only...

🔗 [Link](https://github.com/containerd/nerdctl/releases/tag/v2.4.5)

**Metadata:**
- Version: v2.4.5
- Published: 2026-12-23
- Prerelease: No

### containerd/accelerated-container-image: Development Build

## Commits
- 04e74e8: Tidy up conversion logs (Zehuan Shi) [#426](https://github.com/containerd/accelerated-container-image/pull/426)

🔗 [Link](https://github.com/containerd/accelerated-container-image/releases/tag/latest)

**Metadata:**
- Version: latest
- Published: 2026-12-23
- Prerelease: Yes


---

*This content was automatically collected on 2026-12-24 04:51:15*
