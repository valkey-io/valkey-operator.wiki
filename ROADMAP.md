This page lists the priorities for valkey-operator. The maintainers agree it at the [weekly meeting](https://github.com/valkey-io/valkey-operator/wiki/Weekly-meeting). Per-issue status lives on the project boards:

- [valkey-operator 1.0](https://github.com/orgs/valkey-io/projects/78)
- [valkey-operator 1.1](https://github.com/orgs/valkey-io/projects/82)
- [valkey-operator 1.2](https://github.com/orgs/valkey-io/projects/108)

To tell us what matters to you, react with 👍 on the issue, or open a [Discussion](https://github.com/valkey-io/valkey-operator/discussions) if there is no issue yet.

_Last updated: 2026-12-08._

## 1.0 (GA)

| Milestone | Date |
|---|---|
| Feature freeze | 1 December 2026 (done) |
| Release candidate | second or third week of December 2026 |
| GA | week of 11 January 2027 (tentative) |

1.0 covers `ValkeyCluster` only. `Valkey`, `ValkeySentinel` and `ValkeyCell` follow after 1.0.

1.0 is about cluster stability. The feature freeze has passed, so work until GA is bug fixes, the API work below, documentation, monitoring and testing.

### Done for 1.0

- Valkey clients are created in one place and come from a pool of long-lived connections.
- Live configuration: the operator applies a small set of keys, such as `maxmemory`, without restarting pods. A key that leaves `spec.config` goes back to its default, and adding a key to live management does not roll pods.
- Failback: after a failover, the operator can return each shard's primary role to its intended member. It is opt-in through `spec.failover.failback`.
- Each ValkeyNode gets its own `valkey.conf` ConfigMap, and every Valkey pod runs a no-op init container whose script lives in the cluster's scripts ConfigMap.
- `spec.users` moved to `spec.acl.users`.
- `spec.config` rejects keys the operator owns when the resource is created or updated.
- `serviceAccountName` for cluster pods. The default Valkey and exporter images are operator flags.
- The operator disables Valkey's `default` user unless `acl.users` declares it.
- Documentation for an example NetworkPolicy and an mTLS quick start.

Some of these merged after v0.10.0 and ship in the next release. The [release notes](https://github.com/valkey-io/valkey-operator/releases) list what each version contains.

### What blocks GA

A known bug blocks 1.0 if it can lose acknowledged writes, or leave the cluster stuck until someone intervenes by hand. A blocker that needs a design decision we cannot finish in time may ship as a documented known limitation instead.

Three blockers are not bugs: moving `ValkeyCluster` from `v1alpha1` to `v1beta1`, the API fixes from adopting kube-api-linter that go into that cut, and a support matrix and versioning policy for Valkey and Kubernetes versions.

- Open blockers: [`GA: Blocker`](https://github.com/orgs/valkey-io/projects/78/views/1?filterQuery=is%3Aopen+GA%3ABlocker)
- Fixes we want in 1.0 that do not hold GA: [`GA: Should`](https://github.com/orgs/valkey-io/projects/78/views/1?filterQuery=is%3Aopen+GA%3AShould)

### Known limitations at 1.0

- The operator does not check that Valkey can parse `spec.config`. A typo or a directive the image does not support crash-loops the pods that load it. Test config changes outside production first.
- Any blocker whose fix does not merge before GA. The board marks these [`GA: Known limitation`](https://github.com/orgs/valkey-io/projects/78/views/1?filterQuery=is%3Aopen+GA%3A%22Known+limitation%22).

### Testing before GA

- The release readiness run: upgrade from the previous release under continuous writes, and failover, drain, scaling and TLS scenarios.
- Long soak runs with the chaos suite.
- Scale tests with more shards and larger datasets.
- Upgrades across each supported Kubernetes and Valkey version.
- Deployments to real Kubernetes clusters, not only kind.
- Release candidates for the community to try on their own setups.

## 1.1

No date yet. The themes are access control (unmanaged ACL users, ACL roles from Valkey 9.2, database-level permissions from Valkey 9.1), recovery when a node is lost or a shard loses quorum, and bringing an existing Valkey or Redis deployment under the operator. See the [1.1 board](https://github.com/orgs/valkey-io/projects/82).

## 1.2

No date yet. The theme is a shared `ValkeyACL` resource that several clusters can include. See the [1.2 board](https://github.com/orgs/valkey-io/projects/108).
