---
title: "Upstream Github - 2026-12-12"
description: "CNCF upstream activity from github"
pubDate: 2026-12-12
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "kind/bug", "sig/storage", "needs-triage", "sig/api-machinery", "needs-sig", "sig/node", "sig/cli", "sig/scheduling", "kind/feature", "wg/device-management", "wg/workload-aware-scheduling", "pr", "release-note", "size/M", "cncf-cla: yes", "needs-ok-to-test", "do-not-merge/work-in-progress", "needs-priority", "area/kubelet", "size/L", "release-note-none", "kind/cleanup", "size/S", "area/apiserver", "sig/etcd", "area/kubectl", "area/test", "size/XL", "sig/testing", "kind/api-change", "sig/apps", "area/code-generation", "api-review", "area/logging", "priority/important-longterm", "triage/accepted", "wg/structured-logging", "language/pt", "area/localization", "website", "size/XS", "approved", "area/config", "test-infra", "area/documentation", "lgtm", "area/api", "area/provider/aws", "kops", "area/vertical-pod-autoscaler", "autoscaler", "area/helm-charts", "area/cluster-autoscaler", "ok-to-test", "area/dependency", "kind/flake", "do-not-merge/hold", "area/infra", "area/prow", "area/terraform", "sig/k8s-infra", "area/infra/gcp", "k8s.io", "cncf", "prow-github-actions"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#144887: TAS: match DRA device attributes across the pods of a PodGroup

This issue is for discussion. If there is agreement on the direction, I will be more than happy to open a KEP.

A `PodGroup` should be able to say: "the devices my pods get through DRA must share an attribute value across all pods in the group."

Today the scheduler can keep a group of pods inside o...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144887)

**Metadata:**
- Created: 2026-12-11
- Comments: 1
- State: open

### kubernetes/kubernetes#144891: node declared features: turn off the feature when featuregate is disa…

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
/kin...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144891)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kops#19181: feat(aws): default the API load balancer TLS listener to a PQ security policy

The TLS listener of the API load balancer, which exists when spec.api.loadBalancer.sslCertificate is set, defaults to ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09. The policy accepts TLS 1.3 and TLS 1.2 with forward-secret AEAD cipher suites and offers hybrid post-quantum key exchange alongside the cl...

🔗 [Link](https://github.com/kubernetes/kops/pull/19181)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10856: test: pick random GCP zone per scale out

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

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10856)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

## Updates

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

### kubernetes/kubernetes#144901: Empty entries in KUBECONFIG can prevent kubectl config from creating a file

### What happened?

/sig api-machinery

Appending `:$KUBECONFIG` to a new config path leaves a trailing separator if the variable is unset. When the file doesn’t exist yet, `kubectl config set-context` fails with `open : no such file or directory`.

An empty entry also makes kubectl try to create `....

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144901)

**Metadata:**
- Created: 2026-12-12
- Comments: 1
- State: open

### kubernetes/kubernetes#144898: Server-side apply via pods/resize and pods/ephemeralcontainers records ownership of dropped fields in managedFields

### What happened?

When a client uses Server-Side Apply (`application/apply-patch+yaml`) against the `pods/resize` or `pods/ephemeralcontainers` subresource and the payload includes fields outside what that subresource allows (such as `metadata.labels` or `spec.activeDeadlineSeconds`), `kube-apiser...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144898)

**Metadata:**
- Created: 2026-12-12
- Comments: 2
- State: open

### kubernetes/kubernetes#144892: port-forward: a client that half-closes gets no reply; runtimes end the forward 0.5-1 s after either side closes

### What happened?

**TL;DR:**
- **The reply never arrives.** A client sends a request through `kubectl port-forward`, closes its write side (`shutdown(SHUT_WR)`) and waits for the reply. It gets nothing, even when the server answers at once. The server in the pod does not see the EOF; one second la...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144892)

**Metadata:**
- Created: 2026-12-11
- Comments: 1
- State: open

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

### kubernetes/kubernetes#144903: cri-client: close the connection when service validation fails

#### What type of PR is this?

/kind bug
/sig node

#### What this PR does / why we need it:

`RemoteRuntimeServiceBuilder.Build` and `RemoteImageServiceBuilder.Build` create a gRPC `ClientConn` and then validate the endpoint (`Version` for the runtime service, `ImageFsInfo` for the image service). ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144903)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144902: client-go: ignore empty KUBECONFIG entries when updating config

#### What type of PR is this?

/kind bug
/sig api-machinery

#### What this PR does / why we need it:

The loader already skips empty paths, but writes still use them to choose a destination and acquire locks. A trailing separator can select an empty filename when no file exists yet. An empty entry ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144902)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144900: DRA kubeletplugin: handle empty Requests and mixed subrequest names in device metadata

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Fixes two device-loss and isolation bugs in the DRA `kubeletplugin` device metadata writer and CDI injection path:

1. **Mixed request and subrequest names (`metadata.go`):**
   - `processPreparedClaim` previously gr...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144900)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144899: client-go: replace deprecated wait.Poll* with context-based helpers

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

A few places in client-go still use the deprecated `wait.Poll*` helpers. This PR
moves them to the newer context-based versions:

- **`transport/cert_rotation.go`**: the cert refresh loop used `wait.PollImmediate...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144899)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144897: kubelet: defer container starts until the Service cache syncs

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144897)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144896: apiserver: avoid a second etcd read on create conflicts

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

When a create returns AlreadyExists, the generic registry fetches the same key to check for a deletion timestamp. With etcd, that can cost another round trip and observe a different version of the object.

The re...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144896)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144895: client-go: adapt context-aware lister watchers for reflectors

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it:

An implementation that only satisfies `ListerWatcherWithContext` cannot be passed to `NewReflectorWithOptions` or other APIs accepting `ListerWatcher`. Add `ToListerWatcher` so callers can use `NewReflectorWithOp...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144895)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144894: kubectl top pod: look in all namespaces when explaining missing metrics

#### What type of PR is this?

/kind bug
/sig cli

#### What this PR does / why we need it:

When the metrics API returns no pod metrics, or `--field-selector` filters all of them out, `kubectl top pod` lists the matching pods to tell "metrics not ready yet" from "metrics missing for an older pod". ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144894)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144893: DRA scheduler: record unavailable claims before Filter early returns

#### What type of PR is this?
/kind bug
/kind cleanup

#### What this PR does / why we need it:
Fixes a bug in `DynamicResources.Filter` where early returns skipped recording `state.unavailableClaims`, preventing `PostFilter` from deallocating stale `ResourceClaim`s and starving the pod.

For...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144893)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144890: kubelet: handle cold podCache and untracked terminal static pods

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144890)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144889: kubelet: exclude finished pods from SyncKnownPods workers set

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144889)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144888: client-go: retry GET requests after network timeouts

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144888)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144886: Remove PodObservedGenerationTracking feature gate

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144886)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144885: kubelet: derive root contexts from the caller

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Replace `context.Background()/TODO()` and `klog.TODO()` calls in cadvisor, devicemanager, pod config sources, node lease and the pod container deletor with the caller's ctx or logger. Detached goroutines use `con...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144885)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144884: kubelet: migrate unit tests to contextual logging

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

It gets rid of remaining `Background` and `TODO` calls in the Kubelet unit tests.

#### Which issue(s) this PR is related to:

Ref: https://github.com/kubernetes/kubernetes/issues/130069

#### Does th...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144884)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/website#60714: [pt-br] Localize concepts/architecture/self-healing.md

The "Kubernetes Self-Healing" page is not yet available in Brazilian Portuguese (PT-BR).

Page link on the website: https://kubernetes.io/docs/concepts/architecture/self-healing/
Page path in the repository: content/en/docs/concepts/architecture/self-healing.md

---

A página "Kubernetes Self-Healin...

🔗 [Link](https://github.com/kubernetes/website/issues/60714)

**Metadata:**
- Created: 2026-12-12
- Comments: 1
- State: open

### kubernetes/test-infra#38446: slackevents: exempt dependabot from merge warnings, fix CAPA entry

Dependabot pushes `dependabot/*` branches on kubernetes/org, kubernetes/enhancements and kubernetes/k8s.io, which trips the slackevents "pushed a new branch" warning. This exempts `dependabot[bot]` on those entries, matching the existing release and kops entries.

The cluster-api-provider-aws merge-...

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38446)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10861: VPA: recommendations for recurring batch jobs (keep history across runs)

**Which component are you using?**:

/area vertical-pod-autoscaler
/kind feature

**Is your feature request designed to solve a problem? If so describe the problem this feature should solve.**:

We run recurring Spark jobs. Every run creates new driver and executor pods, and they're deleted when the...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10861)

**Metadata:**
- Created: 2026-12-12
- Comments: 1
- State: open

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

### kubernetes/autoscaler#10859: dependabot(deps): bump sigs.k8s.io/cloud-provider-azure/pkg/azclient from 0.25.3 to 0.26.6 in /cluster-autoscaler

Bumps [sigs.k8s.io/cloud-provider-azure/pkg/azclient](https://github.com/kubernetes-sigs/cloud-provider-azure) from 0.25.3 to 0.26.6.
<details>
<summary>Commits</summary>
<ul>
<li><a href="https://github.com/kubernetes-sigs/cloud-provider-azure/commit/b1f60d82d26eb3c9f1a88fa657d6df4e5ab870f7"><code>...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10859)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10855: [cluster-autoscaler-release-1.34] fix(ca): don't abort the autoscaling loop when a node group's size can't be fixed

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Backport of https://github.com/kubernetes-sigs/cluster-autoscaler/pull/343 to `cluster-autoscaler-release-1.34`. The cherry-pick bot works from `master`, which no longer carries the core, so this is opened by hand.

...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10855)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### kubernetes/k8s.io#10316: Run the downloadkubernetes build as its own service account

**What this PR does / why we need it**:

Adds a service account for the downloadkubernetes jobs, along with a scratch bucket and access to the dl.k8s.io and dl.k8s.dev buckets for it. Also enables Secret Manager audit logs in `k8s-release`.

The downloadkubernetes page moves from the bucket root to ...

🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10316)

**Metadata:**
- Created: 2026-12-11
- Comments: undefined
- State: open
- Draft: No

### cncf/prow-github-actions#801: feat(body-commands): run the body of a newly opened issue or pull request as a comment

# Description

A command written in the body of a newly opened issue or pull request was ignored. An issue opened with `/kind feature` still got `needs-kind` and its reminder comment, and `/cc`, `/assign` or `/hold` in a pull request description did nothing. Prow treats that body as a comment by its...

🔗 [Link](https://github.com/cncf/prow-github-actions/pull/801)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No

### cncf/prow-github-actions#800: feat: support the DCO check and the /check-dco command

# Description

Adds the opt-in `dco` section, modelled on Prow's [`dco` plugin](https://github.com/kubernetes-sigs/prow/tree/main/pkg/plugins/dco), and the `/check-dco` command.

When the section is configured, each `pull_request` / `pull_request_target` run on `opened`, `reopened` and `synchronize`...

🔗 [Link](https://github.com/cncf/prow-github-actions/pull/800)

**Metadata:**
- Created: 2026-12-12
- Comments: undefined
- State: open
- Draft: No


---

*This content was automatically collected on 2026-12-12 13:39:10*
