# Weekly meeting schedule
We typically have a weekly meeting every Friday at 15:00 UTC.

## Past meetings

### Tech call 2026-06-19 (15:00 UTC)

- No discussion we will continue next week 


### Tech call 2026-06-12 (15:00 UTC)

- 0.2 released this week -- thank you to all contributors and testers!
- 0.X Release cadence, aim for every 2 weeks
  - Release train - if its available to released, it does so - otherwise it gets released in the next cycle
- 1.0 roadmap, broken down into 0.X cycles - Joe
- Issues to raise (create labels categorising them)
  - 9.1 introduced db=X ACLs, CRD to support this
    - https://valkey.io/blog/valkey-9-1-delivers-improvements-in-security-performance-and-more/
  - Version gating features
    - We're supporting 9.0+, there may be features released that 
    - Having a mechanism to gate features based on the version being deployed would be useful
- 0.3 themes
  - Reduce tech debt from features in 0.2
  - Design on topology options: https://github.com/valkey-io/valkey-operator/issues/146
- Dev use cases
  - Appears to be working well for use cases
- 1.0 timelines
  - Sept/Oct
  - Don't let perfect be the enemy of good
  - We can aim for a state where it's production-ready for caching workloads
- Consider API versioning now to get experience ahead of 1.0


### Tech call 2026-06-05 (15:00 UTC)

- Additional support; standalone, replication, sentinel
  - Use `Valkey` CR, does that commit users to the non-Cluster implementation?
  - Will users default to Valkey over ValkeyCluster, given that the preference today is to start with ValkeyCluster
    - Ensure documentation is in place to guide folks to the implementation to use (`Valkey` vs `ValkeyCluster`)
- `spec.replicas`, Valkey vs K8s context - consider replacing with a distinct field to remove ambiguity (e.g. `spec.replicationFactor`) 
- How to migrate from Valkey -> ValkeyCluster, managed and non-managed by operator
  - Future plan after 1.0
  - Other migration tools exist already, e.g.: https://github.com/tair-opensource/RedisShake
  - Consider how much we can do with existing tooling today - documentation for this
- PRs
  - Chaos PR
  - Live Configs
- AI reviewing tools
  - Sticking with greptile for now
- Valkey VPA, consider what we can do to make Valkey "container aware"

### Tech call 2026-05-29 (15:00 UTC)

- Helm chart sync
  - Understand how kube-prometheus-stack does it
- Try to get 0.2 released mid-week on the changes we have on main:
  - Pod disruption budgets
  - Lower operator memory use
  - Increased Cluster stability
  - Hope to get in:
    - Topology spreads
    - Live config updates
- Voting and user outreach on features and design, their rank will determine priority for 0.X releases
- Make use of subissues and project tracking for features
- Roadmap to 1.0
  - Priorities
    - Cluster stability
    - Live config changes
    - Additional support
      - Standalone
      - Replication (Sentinel or Operator managed)
    - Enhanced topology spreads
    - Enhanced TLS
    - Metrics + observability
    - Research and document basic module use today
      - Some modules don't have high complexity, we might be able to support it today
  - Deferred after 1.0
    - External access
    - First class module support (via CRD), requires research and understanding how community uses them today
    - Backup and restoration
    - Active-passive cross-region rpelication and failover
    - Migration to the operator
    - Managed configs (required dataset capacity, calculates replication backlog, calculated container memory resources)

### Tech call 2026-05-22 (15:00 UTC)

- Discussed how to keep Helm chart and CRDs in sync.
  - Investigate how other projects handles it.
  - Possibly auto-pull CRDs from valkey-operator's main branch or trigger a creation of a PR when crds are changed.
    - A `helm install` _should_ install the latest **stable** chart version published in the Helm repository index.
    - We should be able to use semver prerelease suffixes in charts.

### Tech call 2026-05-15 (15:00 UTC)

- Roadmap in progress
  - What should be included for 1.0
  - Voting mechanism for most requested features
  - Sentinel support not guaranteed for 1.X, although @jdheyburn would love to spend a couple of days thinking about the design
  - Modules will not be in 1.X
- 0.X releases going forward
  - Suggest aiming for a 0.X release every 2-3 weeks

### Tech call 2026-05-08 (15:00 UTC)

- Release 0.1
    - We will get the documentation PRs merged first, then we could tag a `v0.1.0`
- Persistent storage
    - Since [#149](https://github.com/valkey-io/valkey-operator/pull/149) is merged we can close [#85](https://github.com/valkey-io/valkey-operator/pull/85)
    - Deepak will check if there is anything missing from #85. Will create an issue with leftovers if that is the case.
- Supporting valkey-ldap
    - We talked about if valkey-operator support LDAP.
    - Since [valkey-ldap](https://github.com/valkey-io/valkey-ldap) is a module its most likely dependent on the outcome of [#122](https://github.com/valkey-io/valkey-operator/issues/122).

### Tech call 2026-05-01 (15:00 UTC)

- Merge queues
    - Worth adding an e2e test on main
    - Audit how often it fails, then revisit alternatives
- Documentation
    - Adding docs:
        - Introduction
            - What the operator is doing for you
        - Features
            - TLS
            - Persistence
            - Users
            - Config
        - Overwriting containers
        - Design
            - Diagram of architecture
            - ValkeyNode
- Operator helm chart
    - Pending review
- Live configs
    - Discussed an implementation idea with per node config maps
    - Start small (support only one config to be applied live) in order to get the framework and logic right, then iterate on that
- Affinities
    - Discussed stories

### Tech call 2026-04-24 (15:00 UTC)

- Github merge queues
    - Let's continue push main to PR in cases where there is risk of clash/failures, and keep observing the result of merged PRs. We can follow-up if get into problems again.
- 0.1 release
    - Do an audit of current docs and dev-docs
    - Add issues on missing docs ([@Bjorn Svensson (Ericsson)](https://valkey-oss-developer.slack.com/team/U031KP0FLUD))
- Github issue labels
    - Go through what label we have and should use (@Kyle)
- Live configs
    - There are configs that can be changed in runtime, some needs a restart, and some are hidden.
    - Produce the list of configs that need a restart.
    - Possibly create a PR for next step (@Matthew)
- Shard-aware placement
    - [Comment/add requirements](https://github.com/valkey-io/valkey-operator/issues/146) (@all)
- Persistent volumes
    - Should we do additional validation of config when PVC are used?
    - [Comment](https://github.com/valkey-io/valkey-operator/pull/149)/add [requirements](https://github.com/valkey-io/valkey-operator/issues/121) (@all)

### Tech call 2026-03-27 (15:00 UTC)

- Matthew is working on extra config PR: https://github.com/valkey-io/valkey-operator/pull/44/
  - We agreed to put modules into another PR while we work out the process for getting modules loaded in, however we are good and happy with the CRD design
- Extra CI checks need to be exposed to the user - we have a precommit PR in progress but perhaps it would be good to get these included in a `make` cmd
- Tests: Ginkgo vs std test
  - Opt for consistency, perhaps some inconsistency might've snuck it's way in
- Volume design CRD: https://github.com/valkey-io/valkey-operator/issues/121
- Kyle would like to discuss docs strategy with valkey-docs

### Tech call 2026-03-20 (15:00 UTC)

- Discussed open PRs:
  - [ValkeyCluster sequential roll](https://github.com/valkey-io/valkey-operator/pull/116)
    - Approved and merged as of writing
    - Follow up PR to check for cluster health before rolling pods
  - [pre-commit hooks](https://github.com/valkey-io/valkey-operator/pull/115/changes)
    - Pending action on comments
  - [ACL type filter](https://github.com/valkey-io/valkey-operator/pull/117)
    - Pending review, no concern otherwise
    - Matthew to help review as author of the ACL feature
  - [Build info metrics](https://github.com/valkey-io/valkey-operator/pull/106)
    - e2e tests to be in a follow up PR
  - [Container image publishing](https://github.com/valkey-io/valkey-operator/pull/102)
    - Still blocked on Github creds
 - Config management
  - Unblocked after sequential rolls issue is out
  - Matthew will work 2 PRs for this:
    - Add extra configs (requiring pods to be rolled to pick it up)
    - Apply configs live
  - We discussed about how to manage repeating configs such as `include` and `loadmodule`
  - Ultimately improvements to valkey core config needs to be made, its an old model from 2009
  - Decided to get _something_ out there, and potentially cause breaking changes while we're in alpha
  - Issue raised to discuss the design: https://github.com/valkey-io/valkey-operator/issues/118

### Tech call 2026-03-13 (15:00 UTC)

- Discussed open PRs:
  - [ValkeyNode integration with ValkeyCluster](https://github.com/valkey-io/valkey-operator/pull/113)
    - In review currently
  - [Container overrides / additional containers (strategic merge patch)](https://github.com/valkey-io/valkey-operator/pull/108)
    - Consider podTemplateSpec instead? Seems to be indifferent really
    - Weigh up pros/cons quickly (Joe will take a look)
  - [fix race condition between forget and failover](https://github.com/valkey-io/valkey-operator/pull/105)
    - Agreed to get this merged
    - Pending status checks and trivial comments, will be merged in
  - [Container image publishing](https://github.com/valkey-io/valkey-operator/pull/102)
    - Pending help from a Valkey org admin to expose credentials for pushing to registry
  - [Build info metric](https://github.com/valkey-io/valkey-operator/pull/106)
    - Pending review
- Operator version as annotation on resources created
  - For troubleshooting user issues, (what version of the operator was this deployed with?)
  - Updates to resources may cause resources to churn unnecessarily for a trivial change
  - Perhaps we should have a higher level means of investigating user issues
- Live updates to user ACLs that don't involve a pod roll
  - Co-incides with applying configs live
  - Might be worth bundling the both of these in together given they are similar
  - Worth picking up once ValkeyNode in integrated

### Tech call 2026-03-06 (16:00 UTC)

- Welcoming Deepak to the meeting
- Discussed open PRs
  - [Shard rebalancing](https://github.com/valkey-io/valkey-operator/pull/100/changes)
    - Supports just scale outs for now, scale ins will be in follow up PR
    - @Joe will play around with it locally before approval
  - [Image publishing](https://github.com/valkey-io/valkey-operator/pull/102/changes)
    - Look to [valkey-automation](https://github.com/valkey-io/valkey-release-automation)) repo for how that is set up to publish an image
    - @Ben to take this
  - [ValkeyNode initial PR](https://github.com/valkey-io/valkey-operator/pull/94)
    - Ready for review, already approved, will leave it for the weekend for any other reviewers before merging
- Open Issues
  - [Generic sidecar](https://github.com/valkey-io/valkey-operator/issues/62)
    - Joe proposed a solution to allow for exporter container to be customised, while allowing for extra containers to be injected
    - Matthew to review
  - [Cluster cannot recover from deleted deployment](https://github.com/valkey-io/valkey-operator/issues/103)
    - Issue author to review the draft PR to see if that fixes it for them
- Once container images are published, we can start work on the helm chart
- Timelines for 0.1 and 1.0

**Meeting time from next week will be at 15:00 UTC**

### Tech call 2026-02-27 (16:00 UTC)

- Discussed release plans
- Joe moved 0.2 items to 0.1, we should only release 0.1 when we're happy with it
- What to include in 0.1? We discussed
  - ValkeyNode implementation (@Joe is working on this actively), it blocks:
    - Configuration management, we should aim for this in 2 PRs:
      - Static configs (read once on pod start)
    - Persistence via Volumes
      - Allow data to persist during pod rolls
    - Affinities to avoid colocating nodes of a shard together
  - Cluster resharding (@Yang)
  - Batteries-included users (user for metrics-exporter, operator admin, etc)
    [Issue](https://github.com/valkey-io/valkey-operator/issues/110)
  - Building operator container images, artifact pipeline (@Ben)
- What to include for 1.0? We discussed:
  - Additional Valkey CRDs for Standalone, Replication (Operator + Sentinel)
    - Hopeful that once ValkeyNode is in place, we should be able to start iterating on these
  - Live configs (do not make it necessary to roll pods when configs change)
  - Observability
    - Metrics at the very least
    - @Ben suggested that we should revisit good Status outputs, since they can be reused in kube-state-metrics
      - Expose as much of the internal state of operator activities
    - Ensure logging is up to scratch (can it be _too_ verbose?)
    - Exclude tracing
  - Helm-charts for deploying the operator
    - Operator includes basics for deploying to k8s, however we should provide a helm chart to package everything nicely
    - Should be in the valkey-helm repo
  - Documentation strategy (@Roberto - valkey-docs as a location for docs, consistency with remainder of the Valkey brand)
    - Including user guides on getting started with development, etc
  - Enhance e2e testing with more failure handling (introducing chaos)
    - We all agreed that we could spend some more time deliberately breaking things and seeing what happens)
- Perhaps not necessary for 1.0
  - Volume expansion when % full

### Tech call 2026-02-06 (16:00 UTC)

- Meeting visibility, not open to the public
  - Roberto to investigate this, and look into where historical meetings can be retrieved without obstacles
- CRD design
  - Joe demo'd a POC of ValkeyNode
    - Will raise its own RFC and poll for whether it should be implemented
- Yang to raise a poll for resharding PR
- Valkey Operator Marketing
  - Identifying opportunities to market the operator
  - Focus should be on the software for now this early on, but plan for opporunities
- 1.0 Release
  - Understand what we would want in a 1.0 Release
    - "production ready Valkey Cluster"
    - What does "production ready" mean?
      - RFC to propose this, then implement from there
  - Kyle to work to get the RFC ratified + a project board created for 1.0.0, aiming for ~ 16th Feb

### Tech call 2026-01-30 (16:00 UTC)

- 0.1.0 release
  - We are nearly there for 0.1.0, talked about outstanding items.
  - Lets skip TLS in 0.1.0, will fit in 0.2.0.
  - We might need to improve the documentation, describe what configs that are used/unused before releasing 0.1.0.
  - Release machinery. Investigate what we need. Support Ben Kochie who started to look into this.
- Quick walk-through of open PRs
  - Some knowledge sharing

### Workgroup call 2026-01-23 (15:00 UTC)

- Introducing X. Li (Reddit) to the project, status update, priorities
  - Exclusively Valkey Cluster
  - Want to split into smaller Valkey Clusters (away from one large)
  - Require cross-cluster connection and traffic
  - POC done with nodePorts, would like to contribute
  - Advised to create a discussion once a design is in place so that community can feedback and agree on direction
- 0.1.0 release
  - Needed some GH issues grouped into the 0.1.0 project to visualise progress
    - @jdheyburn does not have this ability
  - We are nearly there for 0.1.0, some items are outstanding preventing 0.1.0
- Future releases roadmap (0.2.0)
  - Starting to think about what to include for 0.2.0:
    - Any day 2 operations ideas/issues that get surfaced
    - Higher degree of confidence that the operator manages Cluster ops
- @jdheyburn produced an RFC for CRD designs beyond ValkeyCluster
  - https://github.com/valkey-io/valkey-operator/pull/63

### Tech call 2026-01-16 (16:00 UTC)

- Improving local development
  - Make it easier to develop on the operator locally
  - Follow up with #32 and the comment around devcontainers (development environments in a container)
  - Any Docker references should mention Podman as an alternative
  - Contribution QUICK_START.md: "Got a PR to raise? Follow these steps:..."
  - Any documentation in kubebuilder for reloading a controller? Try to stick to what kubebuilder suggests given we back onto them
  - Change references of minikube to kind (possibly in CONTRIBUTING.md)
- CRD Design
  - Joe to take some time in February to come up with some concrete CRD proposals, so that we can use them as a reference point
- StatefulSet implementation
  - Reiterated that a ValkeyNode CRD could abstract away the StatefulSet and Deployment implementation
- Volumes
  - Avoid volumes in volumeClaimTemplate
  - Have the operator create the volume before StatefulSet/Deployment; reference the managed volume in `volumes`
- Handling master on cluster failover
  - Where should the failover logic sit?
  - If it's a proactive failover (pod being rescheduled), Operator should handle the process to make that failover as least disruptive as possible
  - If it's a reactive failover (pod disappears), if Cluster manages this already then keep it within Cluster - avoid Operator conflicting with established processes already

### Workgroup call 2025-10-31 (15:00 UTC)

* Summarized previous Tech-call meetings and reiterated PVC and CRD design.
* Will start a break down of work items in Discussions for valkey-operator v0.1.0.
* Will move Slack discussions and general ideas to Github Discussions.
* Look into e2e testing and CRD wrapping.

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