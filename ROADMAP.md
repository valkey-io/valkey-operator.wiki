This page lists the priorities for valkey-operator and what comes after 1.0. The maintainers agree it at the [weekly meeting](https://github.com/valkey-io/valkey-operator/wiki/Weekly-meeting). Per-issue status lives on the [valkey-operator 1.0 project](https://github.com/orgs/valkey-io/projects/78), where the `GA` field marks each issue as `Blocker`, `Should` or `Known limitation`.

To tell us what matters to you, react with 👍 on the issue, or open a [Discussion](https://github.com/valkey-io/valkey-operator/discussions) if there is no issue yet.

_Last updated: 2026-10-13 by @jdheyburn._

## 1.0 (GA)

| Milestone | Date |
|---|---|
| Feature freeze | 1 December 2026 |
| GA | week of 11 January 2027 (tentative) |

1.0 covers `ValkeyCluster` only. `Valkey`, `ValkeySentinel` and `ValkeyCell` follow after 1.0.

1.0 is about cluster stability: fixing bugs in existing features, adding the metrics and logs needed to troubleshoot a cluster, and moving `ValkeyCluster` to a beta API. From the freeze to GA, work moves to finding bugs, documentation and monitoring.

### What blocks GA

A known bug blocks 1.0 if it can lose acknowledged writes, or leave the cluster stuck until someone intervenes by hand. A blocker that needs a design decision we cannot finish before the freeze may ship as a documented known limitation instead.

Bugs:

| Issue | Problem |
|---|---|
| [#459](https://github.com/valkey-io/valkey-operator/issues/459) | Replica scale-down deletes a primary's ValkeyNode without failing it over first |
| [#462](https://github.com/valkey-io/valkey-operator/issues/462) | Only one shard recovers when several primaries are lost at once (fix in [#477](https://github.com/valkey-io/valkey-operator/issues/477)) |
| [#445](https://github.com/valkey-io/valkey-operator/issues/445) | Reverting a scale-in right after the drain leaves an empty shard the operator never recovers |
| [#444](https://github.com/valkey-io/valkey-operator/issues/444) | Asynchronous slot migration failures are retried silently and never surfaced |
| [#461](https://github.com/valkey-io/valkey-operator/issues/461) | A superseded pod is probed at a stale PodIP that is never refreshed |
| [#403](https://github.com/valkey-io/valkey-operator/issues/403) | A ValkeyNode with unparseable topology labels wedges the cluster (fix in [#426](https://github.com/valkey-io/valkey-operator/issues/426)) |
| [#256](https://github.com/valkey-io/valkey-operator/issues/256) | Quorum loss with persistence gets stuck when a pod cannot come back |
| [#267](https://github.com/valkey-io/valkey-operator/issues/267) | A primary's roll waits with no status signal while its shard has no synced replica (fix in [#483](https://github.com/valkey-io/valkey-operator/issues/483)) |

API and versioning:

- `spec.users` moves to `spec.acl.users` ahead of the `v1beta1` cut, so ACL work that builds on it can start ([#486](https://github.com/valkey-io/valkey-operator/issues/486), part of the ACL epic [#485](https://github.com/valkey-io/valkey-operator/issues/485)).
- `ValkeyCluster` moves from `v1alpha1` to `v1beta1`. The remaining breaking schema changes go into that one cut:
  - Fixes from adopting kube-api-linter ([#476](https://github.com/valkey-io/valkey-operator/issues/476)).
  - `spec.config` rejects keys the operator owns, as a CEL rule in the `v1beta1` schema ([#393](https://github.com/valkey-io/valkey-operator/issues/393), [#399](https://github.com/valkey-io/valkey-operator/issues/399)).
- Existing clusters move to `v1beta1` through a documented one-time migration. The migration must not delete the running cluster. One way is for the operator to adopt the existing ValkeyNodes under the re-created resource. (Issue to be opened.)
- `ValkeyNode` stays `v1alpha1`. It is internal, and it stays alpha until the remaining CRDs (`Valkey`, `ValkeySentinel`, `ValkeyCell`) are scoped.
- A support matrix and versioning policy for Valkey and Kubernetes versions ([#375](https://github.com/valkey-io/valkey-operator/issues/375)).

Pod template:

- A no-op init container on every Valkey pod, with its script in the ConfigMap ([#526](https://github.com/valkey-io/valkey-operator/issues/526)). Adding it changes the pod template and rolls every cluster once. Shipping it before GA means later jobs (per-node config at boot, config validation for [#430](https://github.com/valkey-io/valkey-operator/issues/430), Sentinel primary discovery) arrive as script changes that do not roll pods.

### Also in 1.0

- Centralised Valkey client creation ([#266](https://github.com/valkey-io/valkey-operator/issues/266)): the `ClientProvider` stack ([#455](https://github.com/valkey-io/valkey-operator/issues/455), [#456](https://github.com/valkey-io/valkey-operator/issues/456), [#457](https://github.com/valkey-io/valkey-operator/issues/457)) and a pool of long-lived clients ([#470](https://github.com/valkey-io/valkey-operator/issues/470), [#469](https://github.com/valkey-io/valkey-operator/issues/469)).
- Automatic failback ([#311](https://github.com/valkey-io/valkey-operator/issues/311)). After a failover, the operator fails back to the intended primary, both during rolls and once a returning replica has caught up. It is on by default and can be turned off. [#247](https://github.com/valkey-io/valkey-operator/issues/247) depends on it.
- Live configuration ([#141](https://github.com/valkey-io/valkey-operator/issues/141)), under consideration: revert a key to its default when it stops being managed ([#211](https://github.com/valkey-io/valkey-operator/issues/211)), and stop rolling pods when a key joins live management ([#227](https://github.com/valkey-io/valkey-operator/issues/227)).
- Observability: metrics and logs for troubleshooting a cluster, plus dashboards and documentation on how to monitor it. The scope is still being worked out. One candidate: export the cluster's conditions as a metric, so an alert can tell how long a roll has been running. Today the only metric is `status.state`, where `Degraded` hides `Reconciling`, so a stuck roll with a pending pod restarts any `for` timer (found while reviewing [#483](https://github.com/valkey-io/valkey-operator/issues/483)). Related: [#334](https://github.com/valkey-io/valkey-operator/issues/334), [#114](https://github.com/valkey-io/valkey-operator/issues/114) and [#313](https://github.com/valkey-io/valkey-operator/issues/313). (Epic to be opened.)
- A settled values model for the `valkey-resources` Helm chart, so the chart does not break after 1.0.
- A verified workaround for loading modules (`docs/using-modules.md`), tested end to end.
- Documentation of the `default` user, with a production recommendation to disable it ([#489](https://github.com/valkey-io/valkey-operator/issues/489)).
- An example NetworkPolicy in the docs ([#454](https://github.com/valkey-io/valkey-operator/issues/454), for [#428](https://github.com/valkey-io/valkey-operator/issues/428)).
- `serviceAccountName` for cluster pods ([#414](https://github.com/valkey-io/valkey-operator/issues/414), [#415](https://github.com/valkey-io/valkey-operator/issues/415)).
- CI at the minimum supported Kubernetes version (issue to be opened), and e2e coverage for staged and version rolls ([#362](https://github.com/valkey-io/valkey-operator/issues/362), [#368](https://github.com/valkey-io/valkey-operator/issues/368)).

### Merges if ready

These are welcome before the freeze but do not hold GA.

- The rest of the TLS certificate work ([#360](https://github.com/valkey-io/valkey-operator/issues/360)).
- External access for clients outside Kubernetes ([#276](https://github.com/valkey-io/valkey-operator/issues/276), [#367](https://github.com/valkey-io/valkey-operator/issues/367)).
- Unmanaged ACL users, for example from Vault ([#413](https://github.com/valkey-io/valkey-operator/issues/413), discussion [#446](https://github.com/valkey-io/valkey-operator/discussions/446)).
- ACL roles, new in Valkey 9.2 ([#487](https://github.com/valkey-io/valkey-operator/issues/487)).
- `ACL DIGEST` in place of the revision user ([#416](https://github.com/valkey-io/valkey-operator/issues/416)).
- A narrower `CONFIG SET` grant for the operator's own user ([#335](https://github.com/valkey-io/valkey-operator/issues/335)).
- Valkey 9.1 database-level ACL permissions ([#262](https://github.com/valkey-io/valkey-operator/issues/262)).
- A 2s role poll once the client pool is in (issue to be opened).
- Per-node ConfigMaps ([#404](https://github.com/valkey-io/valkey-operator/issues/404)).
- Overridable default images ([#417](https://github.com/valkey-io/valkey-operator/issues/417)) and the operator's default scope and resources ([#407](https://github.com/valkey-io/valkey-operator/issues/407)), both waiting on their authors.
- CI and contributor experience: faster CI ([#371](https://github.com/valkey-io/valkey-operator/issues/371), [#373](https://github.com/valkey-io/valkey-operator/issues/373)), a merge queue ([#353](https://github.com/valkey-io/valkey-operator/issues/353)), and a simpler `Reconcile` ([#185](https://github.com/valkey-io/valkey-operator/issues/185)).

### Known limitations at 1.0

- A config mistake in `spec.config` is written to every node's config at once. A typo or a directive the image does not support crash-loops any pod that restarts, including pods outside the roll ([#430](https://github.com/valkey-io/valkey-operator/issues/430), [#422](https://github.com/valkey-io/valkey-operator/issues/422), [#423](https://github.com/valkey-io/valkey-operator/issues/423)). Test config changes outside production first.
- [#256](https://github.com/valkey-io/valkey-operator/issues/256) and [#267](https://github.com/valkey-io/valkey-operator/issues/267) above, if their fixes do not merge before the freeze.

### Testing during the freeze

- The release readiness run: upgrade from the previous release under continuous writes, and failover, drain, scaling and TLS scenarios.
- Long soak runs with the chaos suite ([#203](https://github.com/valkey-io/valkey-operator/issues/203)).
- Scale tests with more shards and larger datasets.
- Upgrades across each supported Kubernetes and Valkey version.
- Deployments to real Kubernetes clusters, not only kind.
- Possibly release candidates for the community to try on their own setups.

## After 1.0

No dates yet.

Deployment models:

- `Valkey`: standalone and primary/replica ([#388](https://github.com/valkey-io/valkey-operator/issues/388), [#390](https://github.com/valkey-io/valkey-operator/issues/390)).
- `ValkeySentinel`: replication with Sentinel ([#198](https://github.com/valkey-io/valkey-operator/issues/198), discussion [#387](https://github.com/valkey-io/valkey-operator/discussions/387)).
- `ValkeyCell`: client-side sharding across independent instances ([#226](https://github.com/valkey-io/valkey-operator/issues/226)).

Operations:

- Backup and restore to object storage (discussion [#325](https://github.com/valkey-io/valkey-operator/discussions/325), prototype [#478](https://github.com/valkey-io/valkey-operator/issues/478)).
- Surge rolls with a temporary replica ([#255](https://github.com/valkey-io/valkey-operator/issues/255), discussion [#411](https://github.com/valkey-io/valkey-operator/discussions/411)).
- Per-shard PodDisruptionBudgets ([#303](https://github.com/valkey-io/valkey-operator/issues/303)) and a role label on pods ([#443](https://github.com/valkey-io/valkey-operator/issues/443)).
- A `ValkeyACL` resource that several clusters can include ([#488](https://github.com/valkey-io/valkey-operator/issues/488)).
- Module support in the API ([#122](https://github.com/valkey-io/valkey-operator/issues/122)).
- Automated Helm chart updates ([#199](https://github.com/valkey-io/valkey-operator/issues/199), [#200](https://github.com/valkey-io/valkey-operator/issues/200)).

Ideas without an issue yet: cross-region active/passive replication (discussion [#323](https://github.com/valkey-io/valkey-operator/discussions/323)), zero-downtime migration of existing Valkey into the operator, and calculated resource sizing (discussion [#47](https://github.com/valkey-io/valkey-operator/discussions/47)).

## Changes to Valkey itself

Changes to Valkey that came out of operator work:

- Merged: `ACL DIGEST` ([valkey#4446](https://github.com/valkey-io/valkey/pull/4446)), which the operator will use ([#416](https://github.com/valkey-io/valkey-operator/issues/416)).
- Merged: `VALKEYCLI_USER` for `valkey-cli` ([valkey#4126](https://github.com/valkey-io/valkey/pull/4126)).
- Raised: `maxmemory` as a percentage of the cgroup memory limit, so a resized container gets a matching `maxmemory` ([valkey#4798](https://github.com/valkey-io/valkey/issues/4798)).

## Open questions for the weekly meeting

- Do the dates hold?
- What are the minimum Valkey and Kubernetes versions for 1.0 ([#375](https://github.com/valkey-io/valkey-operator/issues/375))?
- Which values model does `valkey-resources` use?
