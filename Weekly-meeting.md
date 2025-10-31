# Weekly meeting schedule
We typically have a weekly meeting every Friday at 15:00 UTC.

## Past meetings

### Tech call 2025-10-24 (15:00 UTC)
* Github's Discussions enabled. We will move the Slack discussions we like to keep here.
* Initial CRD approved and merged, but will be evolved.
* Create a Project and add work items to get the ball rolling.

### Tech call 2025-10-17 (15:00 UTC)
* StatefulSets vs direct control of pods discussions.
* Proposal to let K8s-provided controller handle pod restarts initially, i.e. use SFS or Deployment.

### Tech call 2025-10-10 (15:00 UTC)
* v1alpha1 CRDs. We have started the work via https://github.com/valkey-io/valkey-operator/pull/5
* Discussed using a separate CRD for TLS. Should be included in ValkeyCluster as a nested struct.
* Liveness/Readiness probe. We have a script that can be used with official Valkey containers (no need for coreutils `timeout`).