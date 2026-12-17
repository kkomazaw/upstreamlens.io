---
title: "Upstream Github - 2026-12-17"
description: "CNCF upstream activity from github"
pubDate: 2026-12-17
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "release", "issue", "kind/bug", "sig/api-machinery", "needs-triage", "pr", "kind/cleanup", "sig/autoscaling", "size/L", "release-note-none", "sig/apps", "cncf-cla: no", "needs-ok-to-test", "needs-priority", "area/test", "release-note", "size/M", "sig/auth", "cncf-cla: yes", "sig/testing", "sig/node", "area/kubelet", "kind/flake", "do-not-merge/cherry-pick-not-approved", "area/apiserver", "size/XXL", "kind/feature", "approved", "area/code-generation", "area/kubectl", "sig/cli", "size/S", "sig/instrumentation", "sig/architecture", "do-not-merge/work-in-progress", "area/dependency", "sig/scheduling", "area/cloudprovider", "area/custom-resources", "sig/cloud-provider", "wg/device-management", "kind/regression", "kind/security", "co/iso", "minikube", "ok-to-test", "lgtm", "area/testgrid", "do-not-merge/hold", "area/jobs", "area/config", "test-infra", "size/XS", "sig/cluster-lifecycle", "area/vertical-pod-autoscaler", "autoscaler", "area/cluster-autoscaler", "area/provider/cluster-api", "triage/accepted", "area/provider/gce", "enhancements", "website", "language/ko", "area/localization", "priority/backlog", "language/en", "triage/duplicate", "sig/docs", "area/blog", "sig/contributor-experience", "sig/release", "area/community-management", "area/slack-management", "community", "priority/important-soon", "kind/documentation", "area/release-team", "sig-release", "needs-kind", "area/release-eng", "node-problem-detector", "containerd", "overlaybd"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/test-infra#38481: Sync the committee-security-response alias with current SRC members

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38481)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10908: [cluster-autoscaler-release-1.34] fix(clusterapi): cache kind version discovery across loop iterations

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

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10908)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10907: [cluster-autoscaler-release-1.36] fix(clusterapi): cache kind version discovery across loop iterations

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

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10907)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10906: [cluster-autoscaler-release-1.35] fix(clusterapi): cache kind version discovery across loop iterations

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

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10906)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/enhancements#6586: Sync the committee-security-response alias with current SRC members

🔗 [Link](https://github.com/kubernetes/enhancements/pull/6586)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#61178: Sync the committee-security-response alias with current SRC members

/kind cleanup

🔗 [Link](https://github.com/kubernetes/website/pull/61178)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/community#9301: Update SRC members in the security-rel-team Slack usergroup

🔗 [Link](https://github.com/kubernetes/community/pull/9301)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

## Updates

### kubernetes/kubernetes: v1.38.0


See [kubernetes-announce@](https://groups.google.com/forum/#!forum/kubernetes-announce). Additional binary downloads are linked in the [CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md).

See the [CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md) for more details.





🔗 [Link](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0)

**Metadata:**
- Version: v1.38.0
- Published: 2026-12-16
- Prerelease: No

### kubernetes/kubernetes#145012: Client-Go: Object re-creation can result in an Update event rather than Delete/Create

### What happened?

If an object gets re-created while while an informer is disconnected and the informer does a relist after the connectivity is back, a Delete+Create of an object may surface as an Update event in client-go. There are code comments that indicate this is by design: https://github.co...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/145012)

**Metadata:**
- Created: 2026-12-16
- Comments: 2
- State: open

### kubernetes/kubernetes#145032: podautoscaler/monitor: add behavioral tests for BETA HPA controller metrics

**What type of PR is this?**

/kind cleanup
/sig autoscaling

**What this PR does / why we need it**:

Adds behavioral tests for the four BETA metrics in `pkg/controller/podautoscaler/monitor`, which had no test coverage:

- `horizontal_pod_autoscaler_controller_reconciliations_total`
- `horizontal_...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145032)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145031: pkg/features: remove GA feature gate ExternalServiceAccountTokenSigner

**What this does**

Removes the `ExternalServiceAccountTokenSigner` feature gate.

**Why now**

The gate went GA and was locked to its default in 1.36 (#136118), so under the three-release emulation window 1.39 is the first cycle in which it can be removed. Master is on 1.39.

**What changed**

With...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145031)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145030: pkg/features: remove GA feature gate KubeletCgroupDriverFromCRI

**What this does**

Removes the `KubeletCgroupDriverFromCRI` feature gate.

**Why now**

The gate went GA and was locked to its default in 1.34, so it became removable in 1.37 under the three-release emulation window. Master is on 1.39, so it is two cycles overdue — the spec comment in `kube_feature...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145030)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145029: kubelet: defer actuated_pods_state checkpoint writes to Flush

#### What type of PR is this?

/kind bug
/sig node

#### What this PR does / why we need it:

Separates in-memory updates to `actuated_pods_state` from disk checkpoint persistence and flushes accumulated updates once at the end of `SyncPod` (as well as after batched volume cleanups), reducing `actua...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145029)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145028: Automated cherry pick of #144967: test/e2e: increase CPU limits in pod resize tests to avoid exec throt…

Cherry pick of #144967 on release-1.37.

#144967: test/e2e: increase CPU limits in pod resize tests to avoid exec throt…

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145028)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145027: Automated cherry pick of #144967: test/e2e: increase CPU limits in pod resize tests to avoid exec throt…

Cherry pick of #144967 on release-1.38.

#144967: test/e2e: increase CPU limits in pod resize tests to avoid exec throt…

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145027)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145026: Declarative APIs: Add declarative in-use detection generator

#### What type of PR is this?

/kind feature

This is part of a series of PRs to add in-use detection:

- [Register functions to scheme](https://github.com/kubernetes/kubernetes/pull/144974)
- [Wire in-use detection into declarative validation](https://github.com/kubernetes/kubernetes/pull/145014) 
...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145026)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145025: Automated cherry pick of #144833: kubectl: restore only the pod template on rollout undo

Cherry pick of #144833 on release-1.35.

#144833: kubectl: restore only the pod template on rollout undo

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind bug...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145025)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145024: Automated cherry pick of #144833: kubectl: restore only the pod template on rollout undo

Cherry pick of #144833 on release-1.36.

#144833: kubectl: restore only the pod template on rollout undo

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind bug...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145024)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145023: Automated cherry pick of #144833: kubectl: restore only the pod template on rollout undo

Cherry pick of #144833 on release-1.37.

#144833: kubectl: restore only the pod template on rollout undo

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind bug...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145023)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145022: Automated cherry pick of #144833: kubectl: restore only the pod template on rollout undo

Cherry pick of #144833 on release-1.38.

#144833: kubectl: restore only the pod template on rollout undo

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind bug...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145022)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145021: Automated cherry pick of #144122: podgc: add UID precondition when force deleting pods

Cherry pick of #144122 on release-1.35.

#144122: podgc: add UID precondition when force deleting pods

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind bug

...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145021)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145020: Automated cherry pick of #144122: podgc: add UID precondition when force deleting pods

Cherry pick of #144122 on release-1.36.

#144122: podgc: add UID precondition when force deleting pods

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind bug

...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145020)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145019: Automated cherry pick of #144122: podgc: add UID precondition when force deleting pods

Cherry pick of #144122 on release-1.37.

#144122: podgc: add UID precondition when force deleting pods

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind bug

...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145019)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145018: Automated cherry pick of #144122: podgc: add UID precondition when force deleting pods

Cherry pick of #144122 on release-1.38.

#144122: podgc: add UID precondition when force deleting pods

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind bug

...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145018)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145017: Cleanup test e2e instrumentation prometheus dependency

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Remove e2e instrumentation prometheus dependency

#### Which issue(s) this PR is related to:

Fixed #89267 (last PR)

#### Special notes for your reviewer:

Draft PR, once ready I will change the status.

#### Do...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145017)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#145016: Bound CEL cost estimates for indexed url().getQuery() results and bump cel-go to v0.33.5

#### What type of PR is this?

/kind bug
/sig api-machinery
/area custom-resources
/area apiserver

#### What this PR does / why we need it:

CRD CEL validation rules that index or select twice into `url(...).getQuery()` (for example `url(self.val1).getQuery()['k'][0].matches('^[a-z]+$')`) currently...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145016)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145014: Declarative APIs: Wire in-use detection into declarative validation

#### What type of PR is this?

/kind feature

This is part of a series of PRs to add in-use detection:

- [Register functions to scheme](https://github.com/kubernetes/kubernetes/pull/144974)
- Wire in-use detection into declarative validation (this PR)
- [Generate in-use detection functions](https:/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145014)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145013: apiserver/cacher: request watch progress immediately on 0->1 waiter transition

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Previously, `ConditionalProgressRequester.Run` armed a 100ms timer (`progressRequestPeriod`) both at startup and after every `requestWatchProgress` call. When a consistent read arrived, triggered a progress request, ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145013)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#145011: Automated cherry pick of #144055 on 1.36: kubelet: Restore HTTP/2 ALPN with client CA reloading

Cherry pick of #144055 on release-1.36.

#144055: kubelet: Restore HTTP/2 ALPN with client CA reloading

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind bug
...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/145011)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/minikube#24273: Default ISO downloads trust mirror-provided checksums

<!-- Title: Default ISO downloads trust mirror-provided checksums -->

## Problem

`download.ISO()` accepts URL strings and a `skipChecksum` flag, but no expected digest. For a default download, Minikube asks the same mirror for the ISO and its `.sha256` sidecar:
https://github.com/kubernetes/miniku...

🔗 [Link](https://github.com/kubernetes/minikube/issues/24273)

**Metadata:**
- Created: 2026-12-16
- Comments: 0
- State: open

### kubernetes/minikube#24289: test: Run podman-env coverage with CRI-O

#11295 added a GitHub Actions job for the Podman driver and a check that evaluating podman-env exposed the guest's image store. The job selected the Podman driver without a runtime override, but the new check required a runtime named "podman". The runtime helper returned "docker" for that job, so th...

🔗 [Link](https://github.com/kubernetes/minikube/pull/24289)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/minikube#24283: Bump Kubernetes version default: v1.38.0 and latest: v1.38.0

This PR was auto-generated by `make update-kubernetes-version` using [update-k8s-versions.yml](https://github.com/kubernetes/minikube/tree/master/.github/workflows/update-k8s-versions.yml) CI Workflow.
Please only merge if all the tests pass.

```
 M pkg/minikube/bootstrapper/bsutil/testdata/v1.38/c...

🔗 [Link](https://github.com/kubernetes/minikube/pull/24283)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38483: Bump CAPV e2e tests after v1.18.0 release, Kubernetes v1.38.0

rif https://github.com/kubernetes-sigs/cluster-api-provider-vsphere/issues/4197

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38483)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38482: add 1.38 release branch for sig-node

Now that 1.38 is released, add a sig-node release branch for 1.38.

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38482)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38480: Bump CAPI e2e tests after Kubernetes v1.38.0 release

rif https://github.com/kubernetes-sigs/cluster-api/issues/14156

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38480)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10909: VPA: add the in-place resize timeout flags specified in AEP-4016

**Which component are you using?**:

/area vertical-pod-autoscaler

**Is your feature request designed to solve a problem? If so describe the problem this feature should solve.**:

AEP-4016 (updated in #7979) specifies two updater flags controlling when an in-place update is considered failed and th...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10909)

**Metadata:**
- Created: 2026-12-16
- Comments: 1
- State: open

### kubernetes/autoscaler#10899: clusterapi: backport #10441 (cache kind version discovery) to the 1.34 to 1.37 release branches

#10441 fixes a slow main loop in the Cluster API provider. It merged to master on 2026-10-28, but none of the release branches from 1.34 to 1.37 has it, so no released version does. Could it be backported?

### Why we ask

We run v1.34.5 against Cluster API v1.13.8 (v1beta2 contract), with scale-fro...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10899)

**Metadata:**
- Created: 2026-12-16
- Comments: 3
- State: open

### kubernetes/autoscaler#10905: Add C4N machine family pricing to GCE provider

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it:

Adds pricing information for the Google Cloud C4N machine family to the GCE cloud provider in Cluster Autoscaler:
- Adds predefined CPU, memory, and preemptible discount rates for the `c4n` machine family in `pre...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10905)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website: snapshot-initial-v1.38: Release 1.38

Release 1.38 initial snapshot

🔗 [Link](https://github.com/kubernetes/website/releases/tag/snapshot-initial-v1.38)

**Metadata:**
- Version: snapshot-initial-v1.38
- Published: 2026-12-16
- Prerelease: No

### kubernetes/website#61214: [ko] Translate content/en/docs/reference/kubectl/quick-reference.md into Korean

**This is a Feature Request**

**What would you like to be added**
Translate content/en/docs/reference/kubectl/quick-reference.md into Korean

Website link(en): https://kubernetes.io/docs/reference/kubectl/quick-reference/

**Why is this needed**
This page is not translated yet.

**Comments**

/area...

🔗 [Link](https://github.com/kubernetes/website/issues/61214)

**Metadata:**
- Created: 2026-12-17
- Comments: 1
- State: open

### kubernetes/website#61121: Eight feature gate pages link to anchors that no longer exist

**This is a Bug Report**

**Problem:**

Eight feature gate pages link to anchors that no longer exist, so the links land at the top of the target page instead of the relevant section.

| Feature gate | Broken link | Section now |
|---|---|---|
| AdvancedAuditing | `/docs/tasks/debug/debug-cluster/au...

🔗 [Link](https://github.com/kubernetes/website/issues/61121)

**Metadata:**
- Created: 2026-12-16
- Comments: 2
- State: open

### kubernetes/website#61120: Kubernetes documentation search returns 403 Forbidden due to Netlify WAF false positive (Rule 932250)

**Problem:**

The Kubernetes documentation search returns HTTP 403 Forbidden for certain legitimate search queries.

**Steps to Reproduce:**

1. Navigate to https://kubernetes.io/
2. Search for `env variables from secrets` or `env valueFrom`.
3. Observe the HTTP 403 Forbidden response.

Single-keywo...

🔗 [Link](https://github.com/kubernetes/website/issues/61120)

**Metadata:**
- Created: 2026-12-16
- Comments: 1
- State: open

### kubernetes/website#61177: Update the generated API reference pages for v1.38

<!--
 Hello!

 PLEASE title the FIRST commit appropriately, so that if you squash all
 your commits into one, the combined commit message makes sense.
 For overall help on editing and submitting pull requests, visit:
  https://kubernetes.io/docs/contribute/suggesting-improvements/

 Use the ...

🔗 [Link](https://github.com/kubernetes/website/pull/61177)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#61176: Update the Kubernetes API reference for v1.38

<!--
 Hello!

 PLEASE title the FIRST commit appropriately, so that if you squash all
 your commits into one, the combined commit message makes sense.
 For overall help on editing and submitting pull requests, visit:
  https://kubernetes.io/docs/contribute/suggesting-improvements/

 Use the ...

🔗 [Link](https://github.com/kubernetes/website/pull/61176)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#61137: [Feature Blog v1.38]: Publishes week 1 batch (Dec 17 - Dec 29 2026)

Publishes:

- **Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta** on: **Thursday 17 December 2026**
- **Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files** on: **Tuesday 29 December 2026**

This also removes the "Notes for reviewers (remove before publication)" comm...

🔗 [Link](https://github.com/kubernetes/website/pull/61137)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/sig-release#3160: Assemble Kubernetes v1.39 Release Team 🚀

Greetings!

It's time to assemble the team for the next release, Kubernetes v1.39. A big thank you to all in the v1.38 release team for your invaluable work in making sure another Kubernetes version was released.

This is also the time to nominate your successor: take a look at the [Release Team Sel...

🔗 [Link](https://github.com/kubernetes/sig-release/issues/3160)

**Metadata:**
- Created: 2026-12-16
- Comments: 0
- State: open

### kubernetes/sig-release#3161: SIG Release: Update leadership

Part of https://github.com/kubernetes/sig-release/issues/3145.

- Add @katcosgrove as SIG Release Chair
- Remove @jeremyrickard as SIG Release Chair; he remains a Release Manager

Nomination: https://groups.google.com/a/kubernetes.io/g/dev/c/xVemcagGgbU
Leadership change: https://github.com/kubernet...

🔗 [Link](https://github.com/kubernetes/sig-release/pull/3161)

**Metadata:**
- Created: 2026-12-16
- Comments: undefined
- State: open
- Draft: No

### kubernetes/release#4674: Bump softprops/action-gh-release from 3.0.5 to 3.0.6 in the actions group

Bumps the actions group with 1 update: [softprops/action-gh-release](https://github.com/softprops/action-gh-release).

Updates `softprops/action-gh-release` from 3.0.5 to 3.0.6
<details>
<summary>Release notes</summary>
<p><em>Sourced from <a href="https://github.com/softprops/action-gh-release/rele...

🔗 [Link](https://github.com/kubernetes/release/pull/4674)

**Metadata:**
- Created: 2026-12-17
- Comments: undefined
- State: open
- Draft: No

### kubernetes/node-problem-detector#1419: The Windows containerd monitor reads UTC timestamps as local time

With a five-minute lookback, NPD can skip a containerd error from 30 seconds ago and report one from 10 minutes ago.

---

While testing #1416 on Windows Server 2025, I started NPD with `lookback` set to `5m` and a 30-second-old log entry. In UTC, my test server received a `CorruptContainerImageLaye...

🔗 [Link](https://github.com/kubernetes/node-problem-detector/issues/1419)

**Metadata:**
- Created: 2026-12-16
- Comments: 0
- State: open

### kubernetes/node-problem-detector#1418: NPD reports 1,024 times the actual memory on Windows

NPD reported ~3 TiB of memory in use on a Windows node with 16 GiB.

---

While testing NPD on Windows, I downloaded the [v1.37.0 Windows binary](https://github.com/kubernetes/node-problem-detector/releases/tag/v1.37.0) and ran it with the `windows-system-stats-monitor.json` that ships with it.

Her...

🔗 [Link](https://github.com/kubernetes/node-problem-detector/issues/1418)

**Metadata:**
- Created: 2026-12-16
- Comments: 0
- State: open

### containerd/overlaybd: Development Build

## Tests
- **tar**: verify symlink resolution on ext4 [#494](https://github.com/containerd/overlaybd/pull/494) ([zhuangbowei.zbw](https://github.com/containerd/overlaybd/commit/d3790c5896a6dfb117264ce96daa73c491d324db))

## Chores
- **deps**: bump the e2fsprogs pin [#494](https://github.com/containerd/overlaybd/pull/494) ([zhuangbowei.zbw](https://github.com/containerd/overlaybd/commit/e12a554351bc4e0c69f75b198f331f4181d2b8dc))

## Commits
- Validate only the given service config path [#495](htt...

🔗 [Link](https://github.com/containerd/overlaybd/releases/tag/latest)

**Metadata:**
- Version: latest
- Published: 2026-12-17
- Prerelease: Yes


---

*This content was automatically collected on 2026-12-17 04:38:13*
