---
title: "Upstream Github - 2026-12-09"
description: "CNCF upstream activity from github"
pubDate: 2026-12-09
category: "Notes"
tags: ["upstream", "CNCF", "kubernetes", "issue", "language/es", "needs-triage", "website", "language/en", "release", "sig/storage", "kind/feature", "kind/flake", "sig/testing", "priority/important-longterm", "kind/bug", "sig/api-machinery", "area/custom-resources", "sig/node", "pr", "sig/scheduling", "release-note", "size/S", "kind/api-change", "cncf-cla: yes", "needs-ok-to-test", "do-not-merge/hold", "needs-priority", "size/L", "area/test", "area/release-eng", "release-note-none", "sig/release", "area/apiserver", "area/kubelet", "do-not-merge/work-in-progress", "sig/apps", "area/code-generation", "size/M", "size/XS", "lgtm", "ok-to-test", "triage/accepted", "kind/cleanup", "approved", "area/e2e-test-framework", "do-not-merge/cherry-pick-not-approved", "area/provider/openstack", "kops", "community", "kube-state-metrics", "area/cluster-autoscaler", "autoscaler", "area/provider/magnum", "area/provider/utho", "area/provider/azure", "size/XXL", "kind/dependency", "size/XL", "area/vertical-pod-autoscaler", "priority/important-soon", "kind/documentation", "sig-release", "sig/network", "area/access", "area/infra", "area/groups", "sig/k8s-infra", "k8s.io", "sig/docs", "area/github-management", "org", "area/jobs", "area/config", "area/artifacts", "test-infra", "prometheus", "envoyproxy", "gateway"]
draft: false
---

## Overview

This is an automated collection of upstream activity from github.

## 🔥 High Priority Updates

### kubernetes/kubernetes#144821: KEP-4049: Graduate StorageCapacityScoring to GA

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/de...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144821)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144812: kubelet: pull image volumes only once on pod startup

#### What type of PR is this?

/kind bug
/sig node

#### What this PR does / why we need it:

To align closer to the original KEP-4639, pull image volumes with pullPolicy: Always only once on pod startup, and not again when a container crashloops. Modify the API description to match the KEP.

Also, ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144812)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10816: azure: remove legacy E2E tests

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

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10816)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10815: [cluster-autoscaler-release-1.34] azure: migrate to track-2 SDK and azclient v0.14.3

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

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10815)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10810: [WIP] VPA: handle DRA node allocatable resources (KEP-5517)

#### What type of PR is this?
/kind feature

#### What this PR does / why we need it:

With KEP-5517, a pod can get CPU and memory through its DRA claims. The node reserves them on top of the requests in the pod spec. VPA recommends requests that cover all the usage of a container, so the usage that...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10810)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/k8s.io#10295: Add gateway-api-security@kubernetes.io mailing list

**What this PR does / why we need it**:

Adds a private mailing list (`gateway-api-security@kubernetes.io`) for the new Gateway API Security Response Committee under SIG Network to handle confidential vulnerability reports, triage, and embargoed security coordination.

/sig network
/area infra
/cc @...

🔗 [Link](https://github.com/kubernetes/k8s.io/pull/10295)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

## Updates

### kubernetes/website#60452: [es] Inconsistent "pod"/"Pod" and "fichero"/"archivo" in Spanish pages

**This is a Bug Report**

**Problem:**

The Spanish localization guide lists `Pod` (capitalised) as a Kubernetes object that is not translated, and translates *file* as «archivo»: https://kubernetes.io/es/docs/contribute/localization_es/

In 10 Spanish pages I checked, the object is written in lower...

🔗 [Link](https://github.com/kubernetes/website/issues/60452)

**Metadata:**
- Created: 2026-12-08
- Comments: 1
- State: open

### kubernetes/website#60450: Inconsistencies in Secret configuration examples

### Description

While reviewing the Kubernetes documentation page [[Managing Secrets using Configuration File](https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-configuration/)](https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-configuration/), I noticed two inconsis...

🔗 [Link](https://github.com/kubernetes/website/issues/60450)

**Metadata:**
- Created: 2026-12-08
- Comments: 3
- State: open

### kubernetes/website#60448: [Docs] Incorrect link to Prometheus exposition formats documentation

## Description

In the [[System Metrics documentation](https://kubernetes.io/docs/concepts/cluster-administration/system-metrics/)](https://kubernetes.io/docs/concepts/cluster-administration/system-metrics/), at line 317, the hyperlink to the Prometheus documentation for exposition formats redirects...

🔗 [Link](https://github.com/kubernetes/website/issues/60448)

**Metadata:**
- Created: 2026-12-08
- Comments: 2
- State: open

### kubernetes/kubernetes: v1.37.4


See [kubernetes-announce@](https://groups.google.com/forum/#!forum/kubernetes-announce). Additional binary downloads are linked in the [CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.37.md).

See the [CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.37.md) for more details.





🔗 [Link](https://github.com/kubernetes/kubernetes/releases/tag/v1.37.4)

**Metadata:**
- Version: v1.37.4
- Published: 2026-12-09
- Prerelease: No

### kubernetes/kubernetes: v1.36.8


See [kubernetes-announce@](https://groups.google.com/forum/#!forum/kubernetes-announce). Additional binary downloads are linked in the [CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.36.md).

See the [CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.36.md) for more details.





🔗 [Link](https://github.com/kubernetes/kubernetes/releases/tag/v1.36.8)

**Metadata:**
- Version: v1.36.8
- Published: 2026-12-09
- Prerelease: No

### kubernetes/kubernetes: v1.35.12


See [kubernetes-announce@](https://groups.google.com/forum/#!forum/kubernetes-announce). Additional binary downloads are linked in the [CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.35.md).

See the [CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.35.md) for more details.





🔗 [Link](https://github.com/kubernetes/kubernetes/releases/tag/v1.35.12)

**Metadata:**
- Version: v1.35.12
- Published: 2026-12-09
- Prerelease: No

### kubernetes/kubernetes#144819: mount-utils: add context-aware Mount API using exec.CommandContext

### What would you like to be added?

Add an optional `ContextMounter` interface (extending `mount.Interface`, following the `MounterForceUnmounter` pattern) in `staging/src/k8s.io/mount-utils`:

- `MountContext(ctx, source, target, fstype, options)`
- `MountSensitiveContext(ctx, source, target, fst...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144819)

**Metadata:**
- Created: 2026-12-09
- Comments: 1
- State: open

### kubernetes/kubernetes#144817: [Flaking Test] [sig testing] GCE node bootstrap: mounter.tar download killed by curl --max-time 300, pushing job past timeout (ci-kubernetes-gce-conformance-latest)

### Which jobs are flaking?

ci-kubernetes-gce-conformance-latest (sig-release-master-blocking, "Conformance - GCE - master")

### Which tests are flaking?

No e2e test fails. The job times out because node bootstrap (InstallGCIMounterTools in cluster/gce/gci/configure.sh) is slow.

### Since when h...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144817)

**Metadata:**
- Created: 2026-12-09
- Comments: 4
- State: open

### kubernetes/kubernetes#144815: MutatingAdmissionPolicy: values read from object cannot be used in JSONPatch value when matchConditions is evaluated (SchemalessTypeRef leaks from condition evaluation)

### What happened?

A MutatingAdmissionPolicy that has `matchConditions` fails when a JSONPatch `value` contains a value read from `object` (for example `object.spec.tolerations`). The request is denied with:

```
The pods "test" is invalid: : policy 'copy-tolerations' with binding 'copy-tolerations...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144815)

**Metadata:**
- Created: 2026-12-09
- Comments: 2
- State: open

### kubernetes/kubernetes#144814: CRD CEL rule cost estimate is MaxUint64 for `url(...).getQuery()['k'][0]` even with maxLength, so the CRD is rejected

### What happened?

A CRD validation rule that indexes into `url(...).getQuery()`, like `url(self.val1).getQuery()['k'][0].matches('^[a-z]+$')`, gets an estimated cost of `math.MaxUint64` even when `val1` has `maxLength: 300`, so the CRD is rejected.

For context, CEL cost estimation for CRD rules r...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144814)

**Metadata:**
- Created: 2026-12-09
- Comments: 1
- State: open

### kubernetes/kubernetes#144809: client-go v0.37.3 silently drops min-connection-pool-size from an untouched kubeconfig cluster entry

### What happened?

With `kubectl v1.37.3`, running `kubectl config use-context second` removes `min-connection-pool-size: 4` from the `first` cluster entry on disk. The command succeeds without warning. A 1.38 client that later reads the same file loses the configured value.

The field was added in...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144809)

**Metadata:**
- Created: 2026-12-08
- Comments: 2
- State: open

### kubernetes/kubernetes#144808: Support ephemeral-storage in PriorityClass-scoped ResourceQuotas

### What would you like to be added?

Allow `ephemeral-storage`, `requests.ephemeral-storage`, and `limits.ephemeral-storage` to be used in `ResourceQuota` objects scoped by `PriorityClass` via `spec.scopeSelector`.

Currently, `IsResourceQuotaScopeValidForResource` in `pkg/apis/core/helper/helpers....

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144808)

**Metadata:**
- Created: 2026-12-08
- Comments: 1
- State: open

### kubernetes/kubernetes#144807: kube-controller-manager: --concurrent-*-syncs=0 is accepted for 10 controllers, which then do nothing

### What happened?

I set --concurrent-namespace-syncs=0 on a kind cluster. kube-controller-manager started fine, logged "Starting namespace controller", and never processed anything after that. Deleted namespaces stay Terminating.

The Validate() for these options is empty, so 0 (or a negative valu...

🔗 [Link](https://github.com/kubernetes/kubernetes/issues/144807)

**Metadata:**
- Created: 2026-12-08
- Comments: 1
- State: open

### kubernetes/kubernetes#144820: mount-utils: add ContextMounter for context-aware mount cancellation

#### What type of PR is this?

/kind feature
/sig storage

#### What this PR does / why we need it:

Adds an optional `ContextMounter` interface (extending `mount.Interface`, following the `MounterForceUnmounter` pattern) to `staging/src/k8s.io/mount-utils` so callers can pass a `context.Context` to...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144820)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144818: [part3] Add riscv64 to the e2e test images build matrix

**[part3] Add riscv64 to the e2e test images build matrix**

**What type of PR is this?**
/sig release
/kind feature

**What this PR does**

Adds `linux/riscv64` to the e2e test images build matrix for six images whose base images are already published for riscv64 by their upstream projects, and bum...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144818)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144816: Do not leak SchemalessTypeRef from condition evaluation into mutations

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

When a MutatingAdmissionPolicy has `matchConditions`, values read from `object` (for example `object.spec.tolerations`) cannot be used in a JSONPatch `value`. The request is denied with:

```
JSONPath valueExpression...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144816)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144813: kubelet/devicemanager: deregister by Client instance and close gRPC conn on Connect error

#### What type of PR is this?

/kind bug
/sig node

#### What this PR does / why we need it:

Fixes two bugs in `pkg/kubelet/cm/devicemanager/plugin/v1beta1` that affect device plugins reusing a static Unix socket path (follow-up to #135437 and #139338):

1. **Over-broad deregistration by `socketPat...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144813)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144811: Fix pulled-record lookup to use repo digests

Fixes the credential verification bypass in #137024: the pulled-image record is filed under the digest reference returned by CRI PullImage, but MustAttemptImagePull looks it up by the CRI image ID, so the lookup misses and the image is mistaken for preloaded.

This patch resolves the record through ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144811)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144810: volume: log markFailedError instead of nil err in node expander

#### What type of PR is this?

/kind bug
/sig storage

#### What this PR does / why we need it:

When node volume expansion fails with a final error, `expandOnPlugin` marks the PVC as infeasible or failed. If that status update fails as well, the kubelet logs it, but the log call passes `err` instea...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144810)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/kubernetes#144806: kubelet: fail Pending RestartPolicy=Never pods when sandbox dies after container creation

#### What type of PR is this?

/kind bug
/sig node

#### What this PR does / why we need it:

A pod with `restartPolicy: Never` and an init container can remain stuck in `Pending` (`PodInitializing`) forever if the pod sandbox / runtime shim dies after the init container exits `0` and before the mai...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144806)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144805: cri-client: join split log lines per stream before writing them

<!--  Thanks for sending a pull request!  Here are some tips for you:

1. If this is your first time, please read our contributor guidelines: https://git.k8s.io/community/contributors/guide/first-contribution.md#your-first-contribution and developer guide https://git.k8s.io/community/contributors/...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144805)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144803: client-go/transport: honor DisableCompression without TLS settings

#### What type of PR is this?

/kind bug
/sig api-machinery

#### What this PR does / why we need it:

`tlsTransportCache.get` returns the shared `http.DefaultTransport` when a
config needs no custom TLS settings, dialer, proxy or connection pool. That
shortcut was added before `DisableCompression` ...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144803)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144802: e2e framework: remove unused flake report

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

Removes the e2e framework's flake report: `flake_reporting_util.go` (`FlakeReport`, `NewFlakeReport`, `RecordFlakeIfError`, `GetFlakeCount`) and its wiring in `framework.go`, including the exported `Framework.Rec...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144802)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144801: Automated cherry pick of #142571: Fix static Pod readiness restoration after kubelet restart

Cherry pick of #142571 on release-1.35.

#142571: Fix static Pod readiness restoration after kubelet restart

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144801)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144800: Automated cherry pick of #142571: Fix static Pod readiness restoration after kubelet restart

Cherry pick of #142571 on release-1.36.

#142571: Fix static Pod readiness restoration after kubelet restart

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144800)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144799: Automated cherry pick of #142571: Fix static Pod readiness restoration after kubelet restart

Cherry pick of #142571 on release-1.37.

#142571: Fix static Pod readiness restoration after kubelet restart

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type of PR is this?
/kind...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144799)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144788: Automated cherry pick of #144702: apiserver: encode the 401 and the invalid-timeout 400 with metav1.Unversioned

Cherry pick of #144702 on release-1.35.

#144702: apiserver: encode the 401 and the invalid-timeout 400 with metav1.Unversioned

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type o...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144788)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144787: Automated cherry pick of #144702: apiserver: encode the 401 and the invalid-timeout 400 with metav1.Unversioned

Cherry pick of #144702 on release-1.36.

#144702: apiserver: encode the 401 and the invalid-timeout 400 with metav1.Unversioned

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type o...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144787)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144786: Automated cherry pick of #144702: apiserver: encode the 401 and the invalid-timeout 400 with metav1.Unversioned

Cherry pick of #144702 on release-1.37.

#144702: apiserver: encode the 401 and the invalid-timeout 400 with metav1.Unversioned

For details on the cherry pick process, see the [cherry pick requests](https://git.k8s.io/community/contributors/devel/sig-release/cherry-picks.md) page.

#### What type o...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144786)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144785: cronjob: requeue status update conflicts without logging an error

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

The CronJob controller logs this error for a fraction of CronJob runs, a few seconds after each Job completes:

```
"Unhandled Error" err="error syncing CronJobController <ns>/<name>, requeuing: Operation cannot be f...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144785)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kubernetes#144782: Fix nil dereference in coordinated leader election and kubelet cm/podcertificate crash bugs

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

Fixes three verified bugs uncovered by static analysis and unit-test reproduction:

1. **Coordinated leader election nil pointer dereference (`pkg/controlplane/controller/leaderelection`)**:
   In `reconcileElectionS...

🔗 [Link](https://github.com/kubernetes/kubernetes/pull/144782)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kops#19151: OpenStack: nodeLabels keys with `_` or uppercase letters are changed on their way through Nova metadata

Hi kops folks, hope you're all doing well!

On OpenStack, instance group `nodeLabels` whose keys contain `_` or uppercase letters come back changed after their trip through Nova server metadata, so the node either gets a wrong label or the whole label patch fails.

A bit of context first, and thank ...

🔗 [Link](https://github.com/kubernetes/kops/issues/19151)

**Metadata:**
- Created: 2026-12-09
- Comments: 0
- State: open

### kubernetes/kops#19145: gce: keep info-level daemon logs off the serial console

GCE images ship /etc/rsyslog.d/90-google.conf, which forwards all daemon and kernel logs to /dev/console. The console is a 115200 bps UART, and systemd blocks on it behind the output of nodeup, containerd and kubelet when it writes unit status, which slows down node bootstrap.

Narrow the rule in th...

🔗 [Link](https://github.com/kubernetes/kops/pull/19145)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/community#9287: sig-node: add new subproject in-memory-node-liveness-detector

ref: https://github.com/kubernetes/org/issues/6870

cc: @kubernetes/owners

/assign @kubernetes/sig-node-leads 

🔗 [Link](https://github.com/kubernetes/community/pull/9287)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/kube-state-metrics#3255: Ingress and Service metrics export duplicate series when list entries repeat

**What happened**:

When an Ingress or Service repeats an entry in a list, four metric families export the exact same series more than once: `kube_ingress_path`, `kube_ingress_tls`, `kube_service_spec_external_ip` and `kube_service_status_load_balancer_ingress`.

These are the metrics people use to ...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/issues/3255)

**Metadata:**
- Created: 2026-12-09
- Comments: 1
- State: open

### kubernetes/kube-state-metrics#3257: chore(deps): bump k8s to v0.37.4, x/net to v0.64.0 and Go to 1.27.5

#### What this PR does / why we need it:

- Bump k8s.io/* dependencies from v0.37.3 to v0.37.4
- Bump golang.org/x/net from v0.62.0 to v0.64.0 (pulls golang.org/x/crypto v0.59.0 → v0.60.0)
- Bump Go from 1.27.4 to 1.27.5

#### How does this change affect the cardinality of KSM: *(increases, decrease...

🔗 [Link](https://github.com/kubernetes/kube-state-metrics/pull/3257)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10819: Cluster Autoscaler v1.36.2: update x/net, x/crypto, and gRPC for eight dependency advisories

### Which component are you using?

Cluster Autoscaler.

/area cluster-autoscaler

### What version of the component are you using?

[v1.36.2 release tag](https://github.com/kubernetes/autoscaler/releases/tag/cluster-autoscaler-1.36.2), commit `6247bf3`.

### What k8s version are you using?

The dep...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10819)

**Metadata:**
- Created: 2026-12-09
- Comments: 1
- State: open

### kubernetes/autoscaler#10817: [cluster-autoscaler] civo, utho, bizflycloud, scaleway and magnum: DecreaseTargetSize can remove running nodes when a timed out scale up is reverted

Hi everyone, hope you're doing well! I was reading through how timed out scale ups get reverted and I think five providers can end up removing running nodes when that happens.

**Which component are you using?**:

/area cluster-autoscaler

**What version of the component are you using?**:

Component...

🔗 [Link](https://github.com/kubernetes/autoscaler/issues/10817)

**Metadata:**
- Created: 2026-12-09
- Comments: 1
- State: open

### kubernetes/autoscaler#10818: [cluster-autoscaler-release-1.36] csr: fix GetUpcomingNodes to count backed upcoming nodes without active scale up request

#### What type of PR is this?

/kind bug

#### What this PR does / why we need it:

After a Cluster Autoscaler restart on 1.36, booting nodes stopped counting as upcoming, so CA asked for the same capacity again, and this PR counts them again.

This is a manual cherry pick of kubernetes-sigs/cluster...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10818)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10814: [cluster-autoscaler-release-1.36] azure: update Azure libs for 1.36

#### What type of PR is this?

/kind dependency

#### What this PR does / why we need it:

This PR updates the Azure client libraries on `cluster-autoscaler-release-1.36` to a set that is compatible with each other and with Kubernetes 1.36. This unblocks the release-1.36 dependabot PRs (#10725...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10814)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10813: [cluster-autoscaler-release-1.35] azure: update libs to 1.35

#### What type of PR is this?

/kind cleanup

#### What this PR does / why we need it:

This PR updates the Azure libraries on release-1.35 to the cloud-provider-azure 1.35 line. Once it merges, the dependabot PRs for this branch (#10724, #10727) can be rebased and pass CI.

Right now #10724...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10813)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: No

### kubernetes/autoscaler#10811: VPA: accept a comma-separated list in --vpa-object-namespace

#### What type of PR is this?

/kind feature

#### What this PR does / why we need it:

`--vpa-object-namespace` now accepts a comma-separated list. Each component builds one informer per listed namespace and reads them through a composite informer and indexer in a new `pkg/utils/multinamespace` pac...

🔗 [Link](https://github.com/kubernetes/autoscaler/pull/10811)

**Metadata:**
- Created: 2026-12-08
- Comments: undefined
- State: open
- Draft: Yes

### kubernetes/sig-release#3154: Cut v1.35.12 release

## Scheduled to happen: Tue, 2026-12-08

_Note for v1.x.0 releases: Having this issue in open state will stop the
periodic run of [`krel fast-forward`](https://testgrid.k8s.io/sig-release-releng-blocking#git-repo-kubernetes-fast-forward)
to avoid conflicts with releases running in parallel. The fast...

🔗 [Link](https://github.com/kubernetes/sig-release/issues/3154)

**Metadata:**
- Created: 2026-12-08
- Comments: 2
- State: open

### kubernetes/sig-release#3153: Cut v1.36.8 release

## Scheduled to happen: Tue, 2026-12-08

_Note for v1.x.0 releases: Having this issue in open state will stop the
periodic run of [`krel fast-forward`](https://testgrid.k8s.io/sig-release-releng-blocking#git-repo-kubernetes-fast-forward)
to avoid conflicts with releases running in parallel. The fast...

🔗 [Link](https://github.com/kubernetes/sig-release/issues/3153)

**Metadata:**
- Created: 2026-12-08
- Comments: 2
- State: open

### kubernetes/sig-release#3152: Cut v1.37.4 release

## Scheduled to happen: Tue, 2026-12-08

_Note for v1.x.0 releases: Having this issue in open state will stop the
periodic run of [`krel fast-forward`](https://testgrid.k8s.io/sig-release-releng-blocking#git-repo-kubernetes-fast-forward)
to avoid conflicts with releases running in parallel. The fast...

🔗 [Link](https://github.com/kubernetes/sig-release/issues/3152)

**Metadata:**
- Created: 2026-12-08
- Comments: 2
- State: open

### kubernetes/org#6884: Add tiny-li to sig-docs-zh-owners

I would like to apply to join the sig-docs-zh-owner team.

I have met the [requirements for approver](https://github.com/kubernetes/community/blob/master/community-membership.md#approver):

- Member of Kubernetes for 6+ months
-  Reviewer of kubernetes/website Chinese documents for 3+ months
- 300+ ...

🔗 [Link](https://github.com/kubernetes/org/pull/6884)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### kubernetes/test-infra#38422: Bump kpromo to v4.8.2

Bump the kpromo image of the artifact promotion jobs from v4.8.1-0 to  v4.8.2-0 in the following jobs:

- pull-k8sio-cip
- pull-k8sio-file-promo
- post-k8sio-file-promo
- post-k8sio-image-promo
- ci-k8sio-file-promo
- ci-k8sio-image-promo
- periodic-release-verify-image-signatures

/hold

The v4.8.2...

🔗 [Link](https://github.com/kubernetes/test-infra/pull/38422)

**Metadata:**
- Created: 2026-12-09
- Comments: undefined
- State: open
- Draft: No

### prometheus/prometheus: 3.17.0-rc.1 / 2026-12-08

Small rc bump to include big opt-in optimization for remote write users 🤗 

<img width="3200" height="1800" alt="image" src="https://github.com/user-attachments/assets/81880ca2-458b-49fb-ac11-d2755297e8c9" />

- [FEATURE] Remote Write: Add experimental `queue_config.shard_by_labels` to shard remote-write queues by configured label values. #20714


🔗 [Link](https://github.com/prometheus/prometheus/releases/tag/v3.17.0-rc.1)

**Metadata:**
- Version: v3.17.0-rc.1
- Published: 2026-12-08
- Prerelease: Yes

### envoyproxy/gateway#10848: Telemetry backendRefs inherited from GatewayClass EnvoyProxy resolve in Gateway EnvoyProxy namespace

While preparing a fix for #10613, found a little problem. 

*Description*:

When the Gateway-level `EnvoyProxy` has `mergeType: StrategicMerge`, merged `EnvoyProxy` takes `metadata` from the Gateway one, because of `utils.Merge()` works that way overriding object into the patch _including metadata_....

🔗 [Link](https://github.com/envoyproxy/gateway/issues/10848)

**Metadata:**
- Created: 2026-12-08
- Comments: 1
- State: open


---

*This content was automatically collected on 2026-12-09 09:34:37*
