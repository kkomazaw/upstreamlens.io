---
title: "Upstream Github - 2026-12-08"
description: "CNCF upstream activity from github"
pubDate: 2026-12-08
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "pr", "cncf-cla: yes", "size/S", "approved", "needs-triage", "kube-state-metrics", "issue", "sig/scheduling", "sig/node", "kind/feature", "kind/bug", "needs-sig", "priority/critical-urgent", "area/kubelet", "sig/api-machinery", "sig/cluster-lifecycle", "sig/auth", "triage/accepted", "release-note", "size/L", "sig/cli", "needs-ok-to-test", "needs-priority", "release-note-none", "do-not-merge/work-in-progress", "sig/apps", "kind/cleanup", "area/apiserver", "size/M", "area/kubeadm", "size/XS", "sig/architecture", "area/test", "sig/network", "area/kube-proxy", "area/kubectl", "area/cloudprovider", "sig/storage", "size/XL", "sig/instrumentation", "sig/testing", "do-not-merge/cherry-pick-not-approved", "area/code-generation", "sig/cloud-provider", "area/dependency", "wg/device-management", "kind/dependency", "sig/windows", "kind/failing-test", "do-not-merge/hold", "size/XXL", "kind/regression", "kind/api-change", "release-note-action-required", "lgtm", "website", "language/ko", "kops", "priority/important-longterm", "area/provider/gcp", "kubectl", "cloud-provider-openstack", "area/jobs", "area/config", "test-infra", "area/testgrid", "ok-to-test", "containerd", "release", "overlaybd", "cncf", "toc", "needs-kind", "review/governance", "needs-group", "kind/review"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#144766: [WIP] hack: add advisories-allowlist.json

#### What type of PR is this?

/kind cleanup
/sig architecture

#### What this PR does / why we need it:

A maintainer can publish a security advisory on a repository that never reaches the GitHub Advisory Database. govulncheck and OSV read that database, so they do not show such an advisory. `depst...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144766)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/test-infra#38412: Run pull-ingress-gce-verify on all branches

Currently it only run on master branch, meaning that release branches (`release-1.x`) didn't run all the checks and safety nets for cherrypick requests. 

Proposal mirrors what is there for `pull-ingress-gce-test` which runs on all branches.

Example PR for master currently
<img width="889" hei...

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38412)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### cncf/toc#2386: [Gov. Review]: Kairos

### Project name

Kairos

### Project link

https://github.com/kairos-io

### Due diligence link

_No response_

### Project contact information

@mauromorales, @mudler, members@kairos.io

### Additional information

Preparing for our Incubation application.

- Governance: https://github.com/kairos-...

🔗 [Link](https://github.com/cncf/toc/issues/2386)

**Metadata:**
- Created: 2026-12-07
- Comments: 0
- State: open

## Updates

### kubernetes/kube-state-metrics#3253: docs(design): describe how to name labels in the metrics best practices

<!-- markdownlint-disable-next-line MD041 -->
**What this PR does / why we need it:**

The metrics best practices only defer to the Prometheus naming guidelines for labels. Those cover the format (lowercase, words separated by underscores) but not how kube-state-metrics names labels for objects and ...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/pull/3253)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144765: Does the community have any plans to support vertical in-place scaling for DRA resources?

### What would you like to be added?

Supports vertical on-site scaling of DRA resources

### Why is this needed?

As far as I am aware, the community is in the process of introducing—or is about to introduce—DRA (Dynamic Resource Allocation) drivers for CPU and memory. Since vertical in-place scali...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144765)

**Metadata:**
- Created: 2026-12-08
- Comments: 4
- State: open

### kubernetes/kubernetes#144754: Kubernetes v1.38.0-rc.0 build error on ppc64le

### What happened?

A test build of `genman` in Kubernetes v1.38.9-rc.0 fails on ppc64le due to https://github.com/golang/go/issues/82324. This is on Fedora rawhide and Fedora 45. 

Example build: https://copr.fedorainfracloud.org/coprs/buckaroogeek/k8s-test/build/11437403/ (the aarch64 failure is r...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144754)

**Metadata:**
- Created: 2026-12-07
- Comments: 4
- State: open

### kubernetes/kubernetes#144751: Move kubelet, client-go and kubeadm off ECDSA P-256 and Ed25519 per NSA advisory PP-26-4956

### What would you like to be added?

Three changes, in order:
- Change the default key algorithm from ECDSA P-256 to P-384 wherever Kubernetes generates keys without being told which algorithm to use. ML-DSA is tracked separately in #141838.
- Backport that default change to supported release branc...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144751)

**Metadata:**
- Created: 2026-12-07
- Comments: 1
- State: open

### kubernetes/kubernetes#144771: kubectl -o jsonpath: print integers of kubectl-built objects as integers

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

For objects that kubectl builds itself instead of reading from the server (`kubectl create <type>`, `run`, `expose`, `set` and `config view`), `-o jsonpath` prints integers of 1,000,000 or more in float nota...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144771)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144770: workloadbuilder: resolve nested PodGroupTemplates in NewPodGroup

#### What type of PR is this?
/kind bug

#### What this PR does / why we need it:
TODO

#### Which issue(s) this PR is related to:
No issue is opened for that.

#### Special notes for your reviewer:

#### Does this PR introduce a user-facing change?
```release-note
NONE
```

#### AI usage disclosure...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144770)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144769: Job controller: look for PG templates in CPG templates as well

#### What type of PR is this?
/kind bug

#### What this PR does / why we need it:
TODO

#### Which issue(s) this PR is related to:
No issue is opened for that.

#### Special notes for your reviewer:

#### Does this PR introduce a user-facing change?
```release-note
NONE
```

#### AI usage disclosure...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144769)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144768: apiserver: stop and wait for admission policy goroutines on shutdown

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

The mutating admission policy dispatcher starts typeConverterManager.Run in a goroutine that nothing waits for. After the apiserver is shut down, the race detector therefore sees no happens-before edge between th...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144768)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144767: kubeadm: increase ut coverage for versiongetter

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144767)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144764: Automated cherry pick of #142794: Bump otel to v1.47.0

Cherry pick of #142794 on release-1.35.

This bumps `go.opentelemetry.io/otel`, `go.opentelemetry.io/otel/metric`, and `go.opentelemetry.io/otel/trace` from `v1.41.0` to `v1.47.0`, and `go.opentelemetry.io/otel/sdk` from `v1.36.0` to `v1.47.0` (with transitive updates to `github.com/go-logr/logr` `v...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144764)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144763: Automated cherry pick of #142794: Bump otel to v1.47.0

Cherry pick of #142794 on release-1.36.

This bumps `go.opentelemetry.io/otel`, `go.opentelemetry.io/otel/metric`, and `go.opentelemetry.io/otel/trace` from `v1.41.0` to `v1.47.0`, and `go.opentelemetry.io/otel/sdk` from `v1.40.0` to `v1.47.0` (with transitive updates to `github.com/go-logr/logr` `v...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144763)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144762: Automated cherry pick of #142794: Bump otel to v1.47.0

Cherry pick of #142794 on release-1.37.

This bumps `go.opentelemetry.io/otel`, `go.opentelemetry.io/otel/metric`, `go.opentelemetry.io/otel/sdk`, and `go.opentelemetry.io/otel/trace` from `v1.44.0` to `v1.47.0` (with transitive updates to `github.com/go-logr/logr` `v1.4.4` and `github.com/stretchr/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144762)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144761: Fix Windows unit test failures in kubelet and apiserver tests

#### What type of PR is this?

/kind failing-test
/sig windows
/sig node
/sig api-machinery

#### What this PR does / why we need it:

Five tests fail on the [SIG Windows TestGrid windows unit test tab](https://testgrid.k8s.io/sig-windows-signal#windows-unit-master) because they assume Linu...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144761)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144760: Fix Windows path quoting in TestStorageCompressionReachesEveryConfig

#### What type of PR is this?

/kind failing-test
/sig windows
/hold
/uncc

#### What this PR does / why we need it:

Automated draft that runs SIG Windows presubmits on a proposed fix for failing periodic jobs. Work in progress: no review needed yet.

- Failing jobs: [windows-unit-master](https://t...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144760)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144759: Allocate on the CPU Manager scratch state in a Topology Manager dry run

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

This is a follow-up to #144040, on top of #143400.

In a dry run of an update, the Topology Manager only computed the hints. It skipped `Allocate` and `AllocatePod`.
So a dry run missed the rejections that the CPU Ma...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144759)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144758: kubectl proxy: accept more than 500 header values

#### What type of PR is this?

/kind bug
/kind regression

#### What this PR does / why we need it:

Built with Go 1.27, `kubectl proxy` answers 431 ( `StatusRequestHeaderFieldsTooLarge` ) to a request with more than 500 header values ([`http.Server.MaxHeaderValueCount`](https://github.com/go...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144758)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144757: Bump golang.org/x/sys to v0.50.0 so ppc64le PIE binaries start again

#### What type of PR is this?

/kind bug
/kind regression

#### What this PR does / why we need it:

`golang.org/x/sys` v0.49.0 crashes linux/ppc64le binaries built with `-buildmode=pie` at startup: its system call trampolines load the target into R31, and PIE needs R12 (https://github.com/golang/go...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144757)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144756: apiserver/oidc: limit JWKS and distributed claim response sizes

### Summary
Bounds HTTP response body reads in `metricsRoundTripper.RoundTrip` and `getClaimJWT` to 4 MiB (`maxOIDCResponseBytes`), fixes `metricsRoundTripper.RoundTrip` to return a `nil` `*http.Response` on read error, and switches `getClaimJWT` to `http.NewRequestWithContext`.

### Problem
- Both ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144756)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144753: Default kubelet and client-go key generation to ECDSA P-384

#### What type of PR is this?

/kind feature
/kind api-change

#### What this PR does / why we need it:

Moves every default that generates an ECDSA P-256 key, in the kubelet and in client-go, to P-384. This is PR 1 of the plan in #144751: P-384 becomes the default, and the fallback for the ML-DSA-8...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144753)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144752: apiserver: limit the identifier cache size

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:
In https://github.com/kubernetes/kubernetes/pull/144698 and https://github.com/kubernetes/kubernetes/pull/144702 we fixed the identifiers cache growing problem. This goes a step further putting a 10k element limit on ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144752)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144749: kubectl: honor resourceFieldRef.containerName

#### What type of PR is this?

/kind bug
/sig cli
/area kubectl

#### What this PR does / why we need it:

When running kubectl set env --list --resolve, resourceFieldRef references are evaluated against the current container even when containerName explicitly refers to another container in the same...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144749)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144748: test: use busybox 1.38.0-1, perl 5.40, kitten 1.10 and nautilus 1.10.0

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Four images in `test/utils/image/manifest.go` are behind the version in `test/images`:

- `busybox` `1.37.0-2` to `1.38.0-1` and `perl` `5.26` to `5.40`. Both were promoted in https://github.com/kubernetes/k8s.io...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144748)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144747: scheduler/dra: ignore obsolete ResourceSlice pool generations for node allocatable resources

#### What type of PR is this?

/kind bug
/sig scheduling
/sig node
/wg device-management

#### What this PR does / why we need it:

When a DRA driver updates a `ResourceSlice` pool, it publishes slices for the new `Spec.Pool.Generation` before deleting slices from older generations. Both the structu...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144747)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#60442: Kubectl coverage in the Horizontal Pod Autoscaling page is incorrect

The "Support for HorizontalPodAutoscaler in kubectl" section of the https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/ page seems to suggest it's possible to create a HorizontalPodAutoscaler using `kubectl create hpa`: 

> You can create a new autoscaler using `kubec...

🔗 [Link](https://github.com/kubernetes/website/issues/60442)

**Metadata:**
- Created: 2026-12-08
- Comments: 1
- State: open

### kubernetes/website#60441: Some redirects in _redirects.base lead to 404 pages

**This is a Bug Report**

**Problem:**

Some rules in `static/_redirects.base` send readers to pages that no longer exist, so the old URL ends on the 404 page. I checked each target on kubernetes.io on 2026-12-08:

| Line | Old URL | Redirect target (returns 404) |
| --- | --- | --- |
| 388, 396, 39...

🔗 [Link](https://github.com/kubernetes/website/issues/60441)

**Metadata:**
- Created: 2026-12-08
- Comments: 1
- State: open

### kubernetes/website#60387: ServiceAccount page does not discuss the ServiceAccount automountServiceAccountToken field

**This is a Bug Report**

<!-- Thanks for filing an issue! Before submitting, please fill in the following information. -->
<!-- See https://kubernetes.io/docs/contribute/start/ for guidance on writing an actionable issue description. -->

<!--Required Information-->
**Problem:**

The ServiceAccount...

🔗 [Link](https://github.com/kubernetes/website/issues/60387)

**Metadata:**
- Created: 2026-12-07
- Comments: 1
- State: open

### kubernetes/website#60381: [ko] Translate content/en/blog/_posts/2026/kubernetes-v1-38-sneak-peek.md into Korean

**This is a Feature Request**

**What would you like to be added**
Translate `content/en/blog/_posts/2026/kubernetes-v1-38-sneak-peek.md` into Korean.

**Why is this needed**
To help Korean-speaking users better understand the planned changes in the Kubernetes v1.38 release by providing localized do...

🔗 [Link](https://github.com/kubernetes/website/issues/60381)

**Metadata:**
- Created: 2026-12-07
- Comments: 1
- State: open

### kubernetes/kops#19134: Fix nodeup bootstrap stalls

/kind bug

**1. Describe IN DETAIL the feature/behavior/change you would like to see.**

Three issues affect nodeup bootstrap reliability and speed:
 - On GCE Debian 13, rsyslog forwarding to the 115200-baud serial console with systemd ShowStatus enabled causes PID 1 to block on
   /dev/console, sta...

🔗 [Link](https://github.com/kubernetes/kops/issues/19134)

**Metadata:**
- Created: 2026-12-07
- Comments: 0
- State: open

### kubernetes/kops#19133: Support multi-region GCE clusters

/kind feature

**1. Describe IN DETAIL the feature/behavior/change you would like to see.**
kOps currently assumes a single GCE region per cluster across cloud initialization, subnet tasks, zone setup, and internal load balancers:
 - gcetasks.Subnet ignores per-subnet Region and falls back to cloud....

🔗 [Link](https://github.com/kubernetes/kops/issues/19133)

**Metadata:**
- Created: 2026-12-07
- Comments: 2
- State: open

### kubernetes/kops#19142: fix(gce): allow the tunnel traffic of kube-router, Flannel and Cilium Geneve

The GCE firewall rules allow CNI traffic between instances only for Calico (`ipip` and BGP) and for Cilium (`udp:8472` from nodes to the control plane). This adds the missing allowances for three other configurations:

- kube-router: `ipip`, in the same rules as for Calico, and `tcp:179` from nodes ...

🔗 [Link](https://github.com/kubernetes/kops/pull/19142)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubectl#1920: kubectl set env --list --resolve ignores resourceFieldRef.containerName

**What happened**:

When listing environment variables with `kubectl set env --list --resolve`, a `resourceFieldRef` that names another container via `containerName` is resolved against the container being listed, not against the named container.

In the example below, `APP_CPU` in container `observ...

🔗 [Link](https://github.com/kubernetes/kubectl/issues/1920)

**Metadata:**
- Created: 2026-12-07
- Comments: 1
- State: open

### kubernetes/cloud-provider-openstack#3306: fix(cinder-csi): replace deprecated serviceAccount with serviceAccountName

**What this PR does / why we need it**:

Updates Cinder CSI plugin manifests (`manifests/cinder-csi-plugin/cinder-csi-controllerplugin.yaml`, `cinder-csi-nodeplugin-direct.yaml`, and `cinder-csi-nodeplugin.yaml`) to replace the deprecated `pod.spec.serviceAccount` field with canonical `pod.spec.serv...

🔗 [Link](https://github.com/kubernetes/cloud-provider-openstack/pull/3306)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38411: Cleanup K8s `v1.32` conformance dashboards for Gardener

/kind cleanup

Gardener dropped support for Kubernetes v1.32. This PR cleans up the respective conformance dashboards.

/cc @ialidzhikov 

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38411)

**Metadata:**
- Created: 2026-12-07
- Comments: undefined
- State: open
- Draft: No

### containerd/overlaybd: v1.0.19

## Features
- **tcmu**: support multi-vCPU backends with Photon v0.9 (#458) [#458](https://github.com/containerd/overlaybd/pull/458) ([Lanzheng Liu](https://github.com/containerd/overlaybd/commit/29ace5a7f78be6eeab79fd0bac1b74d3445f4b89))
- **image**: add 4K device blocks with a block4k switch [#476](https://github.com/containerd/overlaybd/pull/476) ([huangzhaoxiang.hzx](https://github.com/containerd/overlaybd/commit/09624fe18e08318bfd08cb99b6970dd50fc1e640))
- **lsmt**: use zero-range for write...

🔗 [Link](https://github.com/containerd/overlaybd/releases/tag/v1.0.19)

**Metadata:**
- Version: v1.0.19
- Published: 2026-12-08
- Prerelease: No

### containerd/overlaybd: Development Build

## Commits
- 3e4c9e2: Merge commit from fork (Esteban Rey)

🔗 [Link](https://github.com/containerd/overlaybd/releases/tag/latest)

**Metadata:**
- Version: latest
- Published: 2026-12-08
- Prerelease: Yes

### cncf/toc#2387: [RENAME] OpenChoreo to OpenRiti

# Project Rename Checklist

This template outlines the administrative steps required when a CNCF project is renamed.

- **Current Project Name:** OpenChoreo
- **New Project Name:** OpenRiti
- **New Project URL:** openriti.dev
- **New GitHub Org:** https://github.com/openriti-platform
- **Rename appr...

🔗 [Link](https://github.com/cncf/toc/issues/2387)

**Metadata:**
- Created: 2026-12-07
- Comments: 0
- State: open


---

*This content was automatically collected on 2026-12-08 09:47:00*
