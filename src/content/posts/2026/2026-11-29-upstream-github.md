---
title: "Upstream Github - 2026-11-29"
description: "CNCF upstream activity from github"
pubDate: 2026-11-29
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "area/kubectl", "sig/cli", "needs-triage", "pr", "kind/cleanup", "area/apiserver", "sig/api-machinery", "size/M", "release-note-none", "cncf-cla: yes", "sig/instrumentation", "needs-ok-to-test", "needs-priority", "area/test", "sig/node", "size/S", "kind/flake", "sig/testing", "size/L", "do-not-merge/needs-sig", "do-not-merge/needs-kind", "release-note", "kind/documentation", "kind/api-change", "area/code-generation", "priority/important-soon", "area/kubelet", "triage/accepted", "sig/storage", "sig/apps", "sig/scheduling", "size/XXL", "do-not-merge/work-in-progress", "approved", "kube-state-metrics", "area/vertical-pod-autoscaler", "autoscaler", "kind/feature", "language/ko", "area/localization", "website", "language/ja", "language/pt"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#144516: kubectl debug -f panics with a nil pointer dereference when the Pod manifest omits spec.securityContext

#### What happened?

`kubectl debug -f <manifest>` panics with a nil pointer dereference when the manifest does not set `spec.securityContext`. Both `--copy-to` and ephemeral mode crash, and so does `--set-image` with `--container` naming an existing container. Output from a kind v1.34.0 cluster, pr...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144516)

**Metadata:**
- Created: 2026-11-28
- Comments: 2
- State: open

### kubernetes/kubernetes#144517: kubectl debug -f: fix nil pointer dereference when the Pod manifest has no securityContext

#### What type of PR is this?

```text
/kind bug
/sig cli
/area kubectl
```

#### What this PR does / why we need it:

`kubectl debug -f <manifest>` panics with a nil pointer dereference when the manifest does not set `spec.securityContext` and a debug container is created. `displayWarning` derefere...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144517)

**Metadata:**
- Created: 2026-11-28
- Comments: undefined
- State: open
- Draft: No

## Updates

### kubernetes/kubernetes#144524: Add coverage for the apiserver long-running request gauge

#### What type of PR is this?

/kind cleanup
/sig instrumentation

#### What this PR does / why we need it:

Add a test for the stable `apiserver_longrunning_requests` gauge. It checks that two overlapping namespace-scoped pod watches are counted while their callbacks run and that the count returns ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144524)

**Metadata:**
- Created: 2026-11-29
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144523: e2e_node: wait for recreated mirror pod to be Running in Pod Generati…

#### What type of PR is this?

/kind flake
/sig node

#### What this PR does / why we need it:

The `MirrorPod (Pod Generation)` tests only waited for the mirror pod UID to change (`checkMirrorPodRecreated`). `AfterEach` could then delete the static pod while the recreated pod's container was still ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144523)

**Metadata:**
- Created: 2026-11-29
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144522: Fix pod reference visitor short-circuiting

When a pod Secret or ConfigMap name visitor returns `false` for a container reference, both `VisitPodSecretNames` and `VisitPodConfigmapNames` continue into volume references. The helpers then invoke the callback again despite documenting that `false` short-circuits traversal.

Propagate the result ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144522)

**Metadata:**
- Created: 2026-11-28
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144521: Reload egress selector client certificate from disk

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144521)

**Metadata:**
- Created: 2026-11-28
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144520: docs: clarify variables available in match conditions

#### What type of PR is this?

/kind documentation

#### What this PR does / why we need it:

Clarifies the `MatchCondition.expression` API documentation:

- `namespaceObject` is not populated in match conditions and always evaluates to null.
- `variables` cannot be referenced in match conditions.

...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144520)

**Metadata:**
- Created: 2026-11-28
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144519: kubelet/memorymanager: reject single-NUMA hint on multi-NUMA group

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

In Memory Manager's `static` policy, a NUMA node cannot simultaneously belong to a single-NUMA allocation and a multi-NUMA allocation group. `calculateHints()` already enforces this rule (`if singleNUMAHint && len(ma...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144519)

**Metadata:**
- Created: 2026-11-28
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144518: core: root PV/PVC update immutability errors at spec

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144518)

**Metadata:**
- Created: 2026-11-28
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144515: Migrate configmap volume logging to structured logging

#### What type of PR is this?
/kind cleanup

#### What this PR does / why we need it:

This PR migrates legacy unstructured klog logging calls to structured logging in `pkg/volume/configmap/configmap.go`.

Changes include:
- Replaces legacy `klog.Infof` calls with `klog.InfoS`.
- Replaces l...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144515)

**Metadata:**
- Created: 2026-11-28
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144514: scheduler: index CSI storage capacity by topology

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

`VolumeBinding` parsed every `CSIStorageCapacity` selector on every node while filtering a pod with a late-binding volume. With one object per node that cycle was quadratic.

The first filter call that needs capacity...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144514)

**Metadata:**
- Created: 2026-11-28
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kube-state-metrics#3230: feat(otlp): add an OTLP mode following the OpenTelemetry semantic conventions

**What this PR does / why we need it:**

> [!NOTE]
> Builds on #3229, which adds the OTLP exporter. Until that merges, this PR also shows its commits; the changes of this PR are the last three commits (from `docs(otlp): draft the mapping …`).

Adds `--otlp-mode=semconv`, an OTLP export that follows ...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/pull/3230)

**Metadata:**
- Created: 2026-11-28
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kube-state-metrics#3229: feat: add an experimental OTLP metrics exporter

**What this PR does / why we need it:**

Adds an opt-in, experimental OTLP exporter. It pushes the metrics `/metrics` serves to an OTLP receiver (an OpenTelemetry Collector, or Prometheus' OTLP receiver), so OTLP-native setups don't need a Collector scraping kube-state-metrics just to convert its me...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/pull/3229)

**Metadata:**
- Created: 2026-11-28
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10745: VPA: Fix updater scheme registration race

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Use a private scheme for the updater's event recorder instead of modifying the shared VPA client scheme while its watch may be decoding events.

Add a race regression test and verify pod and VPA event references.

Th...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10745)

**Metadata:**
- Created: 2026-11-28
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#59463: [ko] Update content/ko/docs/reference/kubectl/_index.md

**This is a Feature Request**

**What would you like to be added**
Update the Korean translation of content/ko/docs/reference/kubectl/_index.md to match the latest English version.

## Website links

- Korean: https://kubernetes.io/ko/docs/reference/kubectl/
- English: https://kubernetes.io/docs/ref...

🔗 [Link](https://github.com/kubernetes/website/issues/59463)

**Metadata:**
- Created: 2026-11-28
- Comments: 1
- State: open

### kubernetes/website#59378: [ja] Translate content/en/docs/concepts/storage/volume-populators-and-data-sources.md into Japanese

**This is a Feature Request**

<!-- Please only use this template for submitting feature/enhancement requests -->
<!-- See https://kubernetes.io/docs/contribute/start/ for guidance on writing an actionable issue description. -->

**What would you like to be added**
<!-- Describe as precisely as poss...

🔗 [Link](https://github.com/kubernetes/website/issues/59378)

**Metadata:**
- Created: 2026-11-28
- Comments: 1
- State: open

### kubernetes/website#59375: [pt-br] Update content/pt-br/docs/concepts/cluster-administration/_index.md

The pt-br "Administração de Cluster" section index has not been synced with the English page
(`content/en/docs/concepts/cluster-administration/_index.md`) since 2021. Current problems:

- Two broken links: the kubelet TLS bootstrapping and kubelet authentication/authorization pages
  moved to `/docs...

🔗 [Link](https://github.com/kubernetes/website/issues/59375)

**Metadata:**
- Created: 2026-11-28
- Comments: 1
- State: open


---

*This content was automatically collected on 2026-11-29 05:33:02*
