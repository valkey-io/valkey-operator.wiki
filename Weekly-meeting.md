# Weekly meeting schedule
We typically have a weekly meeting every Thursday at 14:00 UTC.

## Future discussion items

In some sort of priority order:

1. 1.0 readiness
2. valkey-k8s team and Maintainers policy (what do we need to establish a MAINTAINERS.md file)
    - please check your 2fa status
    - Joe's proposed MAINTAINERS.md doc: https://github.com/valkey-io/valkey-operator/pull/869
3. 1.1 roadmapping
4. Data on K8s day at Kubecon EU 27 ( Should we present something )??


## Past meetings

### Tech call 2027-01-07 (14:00 UTC)


### Tech call 2026-12-31 (14:00 UTC)
cancelled

### Tech call 2026-12-24 (14:00 UTC)


### Tech call 2026-12-17 (14:00 UTC)

#### Housekeeping
- GitHub 2FA enforcement: Deepak was removed from the valkey-helm repo today because of the 2FA change and needs to be re-added. Daan's access on the operator was also affected. Ishan reminded everyone to check their passkeys and 2FA setup.
- Holiday calls:
  - 24 Dec: runs as office hours. Ishan will be there and will post to the meeting notes if anything comes up; otherwise it wraps early. Kyle, Joe and Bjorn are off; Daan is undecided.
  - 31 Dec: cancelled.
  - The main TSC call on 28 Dec is also cancelled.
  - Next regular call: 7 Jan.
- valkey-helm: no updates. Daan's batch of PRs has been reviewed and merged. Team focus is on the operator and its charts (operator and valkey-resources), so valkey-helm is effectively in feature freeze. Nothing new on the standalone chart.
- Operator images on Docker Hub: Bjorn has taken over the publishing PR from Ishan.
- KubeCon EU, Data on Kubernetes (DoK) Day:
  - Sergey confirmed there is a DoK Day. Ishan, Joe and Kyle are attending.
  - Options: a panel, or a regular session (two speakers max). CFP deadline is 10 Jan.
  - Kyle supports submitting a panel and can help next week. Joe would rather not speak this year (day job commitments after GA) but is happy to advise. Daan has bandwidth to help or speak.
  - Ishan has created a group for this and will add Daan. Ishan and Kyle will follow up async.
 
#### Maintainer policy (Joe, [valkey-operator#869](https://github.com/valkey-io/valkey-operator/pull/869))
- Problem: access is inconsistent across valkey-helm and valkey-operator, and some people with access are dormant. The project should have a small, active set of maintainers, and keep the list refreshed so new people are not blocked from joining.
- First draft defines what being a maintainer means, separates maintainers from active contributors/committers (committers can review PRs, not just open them), and lists expectations. It references the Valkey org and core governance to avoid repeating them. The lists in the draft reflect current access. Dormant maintainers will be handled after the policy is agreed. Feedback welcome on the PR.
- Kyle: use "emeritus" instead of "former maintainers", with a defined pathway back. Add an on-leave status (e.g. parental leave) that doesn't take up a slot and carries no expectations. Kyle will comment on the PR. Joe agreed.
- Affiliation:
  - Bjorn asked whether listing affiliation is a Linux Foundation rule. Kyle: no. The one-third-per-company rule exists only in Valkey core, to limit any one organization's influence, and isn't a concern here. Listing affiliation can be an anti-practice (people may not want to, e.g. after losing a job). Kyle prefers no rules unless needed.
  - Ishan: contributors should be able to list themselves as "independent contributor" without naming their employer, as with the TSC.
  - Joe: the affiliation field can probably be dropped. Bjorn: listing it can show that a company gives people time for the project.
- Adopters: Joe suggested a list of adopters/users on the README or docs, since adoption by known companies carries more weight than maintainer affiliations. Daan pointed to CloudNativePG's `ADOPTERS.md` ([cloudnative-pg#10396](https://github.com/cloudnative-pg/cloudnative-pg/pull/10396/changes)): anyone can add themselves, and it's separate from maintainership. Kyle will raise an issue and PR ([valkey-operator#871](https://github.com/valkey-io/valkey-operator/issues/871)).
- Daan's role: he isn't listed in the draft, can apparently approve in valkey-operator but isn't in the org, and is in the valkey-resources chart's maintainers YAML. He wants clarity so he can do due diligence on reviews. Joe: his contributions likely qualify him as a maintainer; the point of the policy is one standard across both repos.
- Kyle (context): some in the project believe publishing the full maintainer list is a security risk, so there is no org-wide public list and GitHub teams are only visible to org members. Several people have maintainer access without knowing it. A manually maintained MAINTAINERS file makes sense.
- valkey-helm access (Ishan shared screen): Bjorn write, Ishan admin (since yesterday), Joe write, MK Raven admin, Sadhar maintain, Sandeep some access, Daan none, Deepak removed by 2FA. Admins are the people who started the project. valkey-helm was started by MK Raven and Silvio; Ishan was added for redundancy because MK Raven has been dormant for about five months. Ishan: each repo needs at least two active admins.
- Path to maintainership:
  - Deepak: people who regularly attend, help shape the roadmap and review PRs should be considered for maintainership by a vote of existing maintainers. He also needs this to justify the work at his company.
  - Joe: invite rather than auto-promote, since not everyone wants the responsibility; invite once existing maintainers agree with quorum.
  - Kyle proposed a contributor ladder (common in Apache projects): documented, measurable criteria for each level (e.g. number of merged changes, reviews in the last 365 days), a vote at each step, and the ability to stop bad-faith candidates. Makes it deterministic rather than in-group/out-group, though it takes effort to get right.
  - Joe likes metrics over vibes, if the Valkey org backs self-governance. Bjorn: look at lessons learned from Valkey core, which has many maintainers.
  - Deepak: metrics matter more with many contributors. With few regular contributors, big decisions (e.g. CRD v2) should wait for key people like Joe. Tenure is a good signal; newcomers should gain access and weight in decisions gradually. Suggested a veto role.
  - Joe acknowledged he shouldn't be a blocker; after 1.0 he will publish guidelines on what he looks for in CRD design.
- Kyle expects contributor numbers to go up sharply after 1.0.
- Discussion continues on 7 Jan.
 
#### Valkey Operator: RC1
- RC1 was released on 16 Dec. Thanks to everyone who contributed.
- Upgrades:
  - Joe upgraded his one cluster; it was seamless.
  - Deepak is on 0.9 and working on upgrading to the RC.
  - Daan got pushback on deploying an RC two days before his code freeze, but expects to deploy to engineering environments, including some high-traffic ones.
- Nodes unreachable on pod roll (Joe): deleting a pod during a roll triggers a reconcile, which tries to scrape the missing pod, times out and emits a nodes-unreachable event. Root cause is how much logic depends on `pod.status.podIP`; the design to remove that is planned for 1.1. No data safety impact, just noise. Issues/PRs are already raised.
- RC2:
  - Daan: not worth it unless something major (e.g. data loss) turns up; put fixes straight into 1.0. Deepak: ship 1.0 with known limitations.
  - Kyle: give testers a week or two in January (people need time, especially this time of year); if nothing comes back, cut 1.0 with confidence.
  - Joe: any RC2 would not be before January. Leaning toward shipping 1.0 with documented known limitations.
- Chaos testing (Bjorn): found one double-fault issue, where a crash while a worker node is unavailable can cause data loss. Daan: such edge cases are very hard to catch before running at scale (he found long-standing bugs of this kind in CloudNativePG). Agreed these can go to 1.1.
- Adoption: Joe compared it to waiting for a patch release of Valkey core. Kyle disagreed: many people are waiting for 1.0 because policies block adopting Valkey without a 1.0 operator, so expect a lot of new bugs from new users. Ishan: a Nutanix user mentioned running their own operator, and others run alternative Redis operators.
 
#### Release communications
- 1.0 blog post: discussed before but no action items yet. Kyle (valkey.io blog editor): release posts take precedence over the backlog (some 9.2 content is still pending), with about a two-week turnaround, so start a draft before the end of the year or early in January. Daan and Edith offered to help (Edith co-authored the Helm blog with Silvio and Kyle).
- Newsletter: the December edition is drafted and goes out automatically at the end of the month. Kyle could add the RC, but the open rate is low and most RC testers likely already follow the project. Most people won't run an RC anyway; the 1.0 blog post is what will bring them in.
 
#### Support matrix and docs
- Joe started the support matrix locally as part of the docs work; he'll pick it up the first week of January. The proposed layout is in an issue and was posted in Slack without pushback.
- Bjorn ran most of the end-to-end tests across a range of Valkey and Kubernetes versions before RC1, via a CI job, and linked it on Joe's issue as an example.
- Joe: consider a page on how the operator was developed and battle-tested, to reassure users.
- Kyle: decide whether that is user docs (published to valkey.io) or developer docs (GitHub only); don't try to make it both.
- Joe wants to keep everything under `docs`, with a developer-docs subfolder excluded from the valkey.io sync (via front matter or a directory that isn't scanned).
 
#### Helm charts for the operator
- Operator chart: Joe raised a draft of chart 1.0.0 today, to be published only with Operator 1.0. No RC chart: RC users can stay on chart 0.10, update the CRDs manually and swap the operator image tag (steps are in the RC upgrade notes).
- Daan's exporter secure endpoint PR is ready for review (rebased, comments addressed). Not a 1.0 blocker since it's only Helm templating. Ishan will review once Daan rebases.
- valkey-resources chart: work ongoing.
 
#### Community
- Valkey London Meetup, 9 Feb ([event page](https://ocgroups.dev/valkey/group/valkey-uk-lhr/event/sz7rsu4)), the first one. Edith invites everyone to register; Joe has been suggested as a speaker. Ishan has a DoK contact in London who can connect with Edith.

### Tech call 2026-12-10 (14:00 UTC)

#### Valkey Helm

- A new chart version is out.
- Two people opened issues asking to run Valkey across multiple Kubernetes clusters. We need to understand the use case better before deciding anything.
  - Action: ask them to start a GitHub Discussion that describes the use case, and follow up with questions there.
- Next for the chart is authentication. Sentinel and Valkey currently manage users in different ways, and the goal is a single user management model for both.
  - Action: send Silvio an overview of how the operator handles user management, as a reference.
- [valkey-helm#312](https://github.com/valkey-io/valkey-helm/pull/312) (generate passwords automatically in `usersSecret`): push back on the current approach and suggest alternatives on the PR.

#### Valkey Operator

- Consider running the chaos tests against multiple Valkey versions.
- Valkey 9.2.2 adds new features, including post-quantum TLS support.
- These items block promoting the API to v1beta1:
  - [#794](https://github.com/valkey-io/valkey-operator/issues/794) Bound ValkeyCluster strings and lists before v1beta1
  - [#795](https://github.com/valkey-io/valkey-operator/issues/795) Replace ValkeyNode `status.ready` with the Ready condition
  - [#804](https://github.com/valkey-io/valkey-operator/pull/804) Reject adding or removing `networking.tls` on a running cluster
- [#596](https://github.com/valkey-io/valkey-operator/issues/596) (two nodes claiming a shard's slots lose data on a roll) is at risk for 1.0. It only affects clusters without persistence.
  - Action: ask praveenc7, who reported it, how likely the scenario is. If it is an edge case, demote it from Blocker to Should.

### Tech call 2026-12-03 (14:00 UTC)

#### Housekeeping
- Valkey version bumps: Sarthak's Valkey bot now opens a PR automatically whenever a new Valkey version is released. Silvio merged the bot's PR and closed Ishan's earlier one (which had already been updated to 9.2.1).
- Operator images on Docker Hub: the repository now exists ([[valkey/valkey-operator](https://hub.docker.com/r/valkey/valkey-operator)](https://hub.docker.com/r/valkey/valkey-operator)), set up with Roshan's help. Ishan still has one PR to update so the images are actually published there.
- Helm charts stay on GitHub, since `helm install` pulls them from GitHub releases. The [[Docker Hardened Images valkey-chart](https://hub.docker.com/hardened-images/catalog/dhi/valkey-chart)](https://hub.docker.com/hardened-images/catalog/dhi/valkey-chart) is maintained by Docker, not by the project. Ishan and Silvio took the rest of this offline.

#### Valkey Operator: 1.0 RC open issues (Joe)
- Feature freeze has been in effect for the last couple of days.
- Joe spent the past week trying to break clusters and find edge cases, filed a batch of issues, and split them into blockers and shoulds on the board. Joe started a "future items to discuss" list on the weekly meeting wiki page so topics raised in Slack don't get lost.
- Blockers:
  - Almost all have PRs. Joe has finished reviews on two of melancholictheory's PRs but hasn't posted them yet.
  - #595 and #596 have no owner or PR. Bjorn will take one; Joe will ask in Slack for someone to take the other.
- Shoulds (don't block 1.0, can go in if ready):
  - A recently merged PR added two status fields: cluster node ID (read from Valkey cluster) and data volume ID (useful when the node ID changes but the data is still there). New issues move logic that currently relies on the pod IP status field (has the pod rolled, is it alive) onto these fields. The pod IP field was meant for observability and has grown many other uses.
  - Performance issues found when simulating 500 to 1,000 monitored nodes. Unlikely anyone runs that scale on day one of 1.0.
- Whatever shoulds don't land move to the 1.1 board. The 1.1 board also holds work that is ready but blocked by the freeze, plus minor edge cases (for example, someone editing a generated ACL secret: not something users should do, but the operator should still protect against it).
- A 1.2 project now exists for longer-term items. First entry: the Valkey ACL custom resource.
- Bottleneck is reviewer capacity: issues get PRs almost overnight, but reviews lag, and the holidays are coming.
- Kyle: link the 1.1 and 1.2 boards from the README so feature requests can be answered with "planned for 1.1". Joe will do this as part of the docs cleanup (README and other markdown files need a once-over).

#### Grafana dashboards
- Ishan proposed shipping recommended dashboards in the Helm chart, off by default, similar to [[CNPG's cluster chart monitoring](https://github.com/cloudnative-pg/charts/blob/main/charts/cluster/monitoring/metrics-clusters_postgresql_cnpg_io.yaml)](https://github.com/cloudnative-pg/charts/blob/main/charts/cluster/monitoring/metrics-clusters_postgresql_cnpg_io.yaml).
- Sergey has no strong opinion but doubts it is useful in the chart; he suggests publishing to the Grafana dashboard library, where people usually look. He will ask Gabriele (CNPG) whether shipping dashboards in the chart has proven useful.
- Decision: for 1.0, provide a suggested Grafana dashboard available on the Grafana website. Deployment through Helm charts will be decided after 1.0.

#### Valkey Operator: Kube API Linter follow-ups
- Still a blocker. The first PR (required/optional markers, matching existing requirements) is merged.
- Joe's suggested next steps: make `containers` a list-type map keyed on `name`, and require exactly one of the two trust source fields. The plan for the PR is unclear, so Joe rates it amber, leaning red.
- No-bools rule:
  - Bjorn flagged the boolean on/off for the exporter.
  - Joe agrees with the rule in general (enums are more extensible), but ACL user fields that map directly to ACL strings (`enabled` to `on`/`off`, `nopass`, `resetpass`) can stay booleans, and he is willing to accept the exporter `enabled` boolean too.
  - Since this is v1beta1, a `mode` enum can be added later (additive) and `enabled` deprecated.
  - The inconsistent field (boolean on ValkeyNode, string on ValkeyCluster) should be fixed before v1beta1. It is already listed as blocking the v1beta1 promotion issue. Daan volunteered: low effort, since ValkeyNode is managed only by the operator. He has time set aside tomorrow.
- Limits (max lengths, max items):
  - Bjorn: start as strict as possible and loosen later. Joe: loosening doesn't need an API version bump (e.g. `maxItems` 10 on containers, maybe 100 on tolerations).
  - Daan: tightening an absurd limit later can be shipped as a breaking change without a new API version; functionality matters more than API hygiene and this shouldn't block the release.
  - Joe: a new API version is the right moment for breaking changes, so we don't have to break the API again in three months.
  - Action: look at what other operators set and adopt similar restrictions. Daan offered to drive the issue, since the assignee wasn't on the call.

#### Valkey Operator: RC and GA timeline
- 0.10 was cut and released on Monday, leaving little time to cut an RC this week.
- Joe doesn't want an RC for its own sake. First land the blockers that have PRs, especially the data safety ones. Target: late next week, at the latest early in the week of 14 Dec.
- Kyle:
  - Decide how long the RC stays open and how that interacts with the holidays. An RC on 18 or 19 Dec with a week of testing is not useful. Set a cutoff date after which the RC moves to January.
  - Define rules for RC2 up front. Ideally RC2 has zero changes from GA. Avoid endless RC cycles (early Redis 3 releases went to around RC12 and took a year).
- Joe:
  - Wants an RC out before the holidays for people who have spare time to test.
  - The RC should sit for about a month, plus the holidays.
  - RC2 only if RC1 testing surfaces new bugs not already tracked and deferred.
- GA window: agreed in September/October as January to March. Joe wants to lean early: chaos testing gave much more confidence about recovery and data loss. Working plan: RC around 11 Dec, GA in the week of 11 Jan or 18 Jan.
- Joe plans to deploy the RC to production after that and move non-caching workloads onto it. Daan can deploy the RC before his own freeze starts on 18 Dec.
- Production readiness:
  - Daan runs the operator in many places (a few thousand ops/s in a shadow data center, Envoy rate limiting on about 8 clusters, fail-open) with no issues so far. Those workloads aren't critical and rarely use persistence, so he wouldn't call it battle-tested yet. Even CloudNativePG, with years of mileage, still has bugs.
  - Joe: 1.0 could be declared production ready for ephemeral workloads such as caching, with caution advised for source-of-truth data.
  - Kyle: probably fewer than 50 users today; expect a 10x to 100x jump at GA, with issues to match. One of his customers plans to run 183 isolated instances but won't touch it before GA, and many cautious on-prem customers are waiting for 1.0. Balance caution against further delay.
  
#### Documentation
- Docs are written in each repo. A GitHub Action will copy markdown one way into valkey-doc, and valkey.io will index it through the valkey-io.github.io repo. Kyle is also working on a way for doc writers to merge markdown changes in specific folders without write access to the repo (a proxy user, based on something Amazon is building). Expected to be in place by GA in January.
- Ishan: valkey-helm went GA last month without docs, and two more charts go GA in January/February.
- Kyle: the operator and each Helm chart (operator, valkey-resources, valkey) need a dedicated `docs` folder (a GitHub README can't be pulled in), possibly with a single table-of-contents markdown file.
- Structure:
  - Joe will start a sitemap and break up the monolithic ValkeyCluster markdown: resources, overview (what it is, when to use it), architecture, available options.
  - Silvio suggested following Kubernetes docs: a concepts/guide page per resource that links to a full API reference ([[Deployment concepts](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), [[Deployment API reference](https://kubernetes.io/docs/reference/kubernetes-api/apps/deployment-v1/)](https://kubernetes.io/docs/reference/kubernetes-api/apps/deployment-v1/)).
  - Kyle: that's the standard reference plus topic pattern used on valkey.io (command reference, docs by topic).
- Kyle will connect Joe with Dragos, the project's only professional docs writer, who is reorganizing the Valkey docs. He can also review as someone new to the operator.
- Roadmapping moved to a later call.

#### `preferredEndpointType` / per-node Services (Daan)
- Related PR: [[valkey-operator#378](https://github.com/valkey-io/valkey-operator/pull/378)](https://github.com/valkey-io/valkey-operator/pull/378) (option to create a Service per Valkey node and announce it in `CLUSTER NODES` instead of pod IPs).
- Problem: Envoy Gateway and Atlantis (both Go, both using radix) never reconnect after a full roll of the cluster when there was no traffic during the roll. The client keeps the stale pod IPs and never calls `CLUSTER NODES` again. Arguably a client bug, but much more common on Kubernetes, where all IPs can change. Switching to per-node Services fixed both for Daan.
- Joe: valkey-helm's cluster mode already announces the Service. He disagrees with changing the default because of one poorly implemented client; prefers documenting it in a production readiness guide or a FAQ/troubleshooting section. His dev workloads use pod IPs without problems.
- Bjorn: many clients take a seed address (the Service) to rediscover the cluster when all known nodes fail.
- Latency of the extra hop: Daan and Silvio expect it to be negligible, since it's a kernel-level destination rewrite (iptables or eBPF/Cilium) with no inspection.
- Joe raised the principle of least astonishment: users may ask why services are used when they didn't configure them. Ishan: an opt-out and clear docs would cover that.
- Outcome: not for 1.0. Daan will open a low-priority issue to discuss options: document it, set it in default values, or make it the default long term.

#### After the call: incoming issues and PRs (Ishan, Silvio)
- valkey-helm downloads: about 50,000 to 60,000 from GitHub releases versus about 150 on Artifact Hub. Usage is clearly growing and issues are coming in.
- Silvio reviews every issue. Many are AI-found corner cases (e.g. a few seconds of stale reads if a pod dies mid-write). These reflect Valkey's asynchronous replication; fixing them would add replication latency. He won't act on these without real-world reports.
- Issue: switching the image to valkey-bundle drops the JSON module. Silvio will test, since the bundle image should include JSON. If the cause is outside the project, document it and point users to the image maintainers.
- Modules have limited support in cluster mode (e.g. search), so some won't work with the operator, which only runs clusters.
- Silvio will clear the backlog.


### Tech call 2026-11-26 (14:00 UTC)
  
#### Housekeeping
- Deepak is OOO this week. Ishan is OOO from the evening of 8 Dec to 12 Dec; Joe will chair the 10 Dec call.
- GitHub org access:
  - Ishan tried to add Daan to the project board, but Daan (and several regular contributors on this call) are not in the `valkey-io` org, so they can't be assigned from the board. They can still be assigned from the issue or PR itself.
  - Kyle: wants regular contributors in the org and will chase an update. Right now only one person can add members, and seats may be limited. In the meantime, the board can be driven by labels/GitHub Actions instead of manual moves.
  - Ishan has asked in the contributors channel for a "Valkey K8s" GitHub team (there are 18 teams today) and is waiting for a green light before creating it. Kyle supports it, since it would unify the Helm and Operator groups.
#### valkey-helm: adoption metrics
- The numbers don't agree: roughly 48,000 pulls reported for valkey-helm since 1.0, while Artifact Hub shows about 150.
- Post-GA activity is picking up: Sentinel users are filing issues and feature requests, and outside PRs are coming in. Plan is to triage, merge and release every 2-4 weeks.
- Kyle asked what the numbers are for: overall traction, or who uses which mode (standalone, replicated, Sentinel)?
  - There is no reliable way to get Helm usage numbers. Chart assets point at GitHub releases; they could point at a Valkey-owned S3 bucket instead, but that adds little over GitHub's download counts, which can be inflated by automation.
  - The operator at least has image pull counts. Operator images currently go only to GHCR (see Docker Hub section below).
  - Ishan: people outside this group are now mentioning Valkey Helm in talks, which is a better signal. A pull count as a target would run into Goodhart's law.
- Kyle (chat): will ask the Linux Foundation for a full view of the traction of blog and social posts around the Helm 1.0 launch, to give a trajectory.
#### Valkey Operator: 0.10 and RC timeline
- Daan has two PRs for 0.10 with reviews from Bjorn and Joe; remaining comments are small and he expects to merge today or tomorrow.
- Joe: 0.10 may be cut tomorrow or Monday, depending on the remaining issues.
- Ishan: if 0.10 lands this week, the RC would follow in the week of 7 Dec (around 10-11 Dec). Joe estimates the RC cut in about 10 days to 2 weeks.
#### Valkey Operator: project board
- "GA" is a custom project field Joe created, not a label, so it can only be set from the project view. Ishan added Daan's PR #697 to the project.
#### Valkey Operator: GA blocker review (Joe)
- Bjorn has been running chaos tests for two days. The issue already assigned to Joe shows up a lot. He also found a new one: when scaling shards and deleting the primary pod right after scaling, its slots get taken over instead of a replica being promoted, which loses data. Issue and PR filed today.
- Secrets-related issue: no PR exists; not a blocker. Downgrade to a known limitation ("make sure your secrets are defined correctly").
- Forced takeover (PR #494):
  - Reworked so the user sets a forced-takeover annotation and the operator then orchestrates the takeover. The earlier approach (automatic forced takeover after quorum is lost for a timeout) risked data loss without user consent and is gone.
  - Joe had considered downgrading this to a known limitation with documentation for manual `CLUSTER FAILOVER TAKEOVER`/`FORCE`, but the PR moved overnight.
  - Daan: data guarantees matter and manual recovery is where people get stuck, so it is worth getting in.
  - Decision: keep it as a blocker and aim for 1.0. Daan will review again.
- Joe took over two PRs he wants in 0.10, and assigned himself another issue he wants in 1.0 (current solutions are still a bit messy).
- Manually edited ValkeyNode labels (Daan's PR):
  - The issue only occurs when someone edits labels by hand. Daan's latest suggestion (correct labels when sure a node is primary) grows the scope. Joe floated storing node/shard index on the ValkeyNode spec instead of user-mutable labels.
  - Daan: defending against manual edits like this would lead to many more issues of the same kind; you can break most Kubernetes resources by editing labels.
  - Decision: mark as a known limitation. Daan to comment on the PR. Bjorn: document that users should not touch ValkeyNodes directly.
  - Joe: many blockers were added only so they weren't lost sight of.
- Governance/policy/docs issue: Joe will pick it back up after the RC cut and flesh it out in December or January.
- CRD linting with Kube API Linter:
  - Kept as a blocker because any API-changing recommendations should land while still in alpha, before promotion to beta. Not required for 0.10.
  - The results are two months old. Bjorn will rerun the linter on the current version and comment with the warnings. Joe left a message on the issue: if the assignee doesn't respond by Friday, it moves to Bjorn.
  - The assignee replied during the call offering a PR. Daan: a PR based on two-month-old results isn't useful; rerun first.
  - Ishan noted the run used the default linter config. Joe and Daan: no reason to tune it now; revisit around `v1beta2` or `v1`.
  - Policy (Joe): if adding limits, make them strict from the start. Loosening a limit (e.g. raising `maxItems`) is fine within the same API version; tightening one needs an API version bump. Many min/max lengths have already been added since the original run (e.g. Deepak's max cluster name length work).
- AI review bots: CodeRabbit is too eager with its "learnings". Ishan: CodeRabbit and Greptile learnings apply org-wide, not per repo. Follow-up from ValkeyConf: find where these learnings are stored and correct the bad ones.
- Contributors not on the call: melancholictheory (contributor) and Sandeep (maintainer) likely can't make this slot because of time zones. Not every contributor can be expected to join.
#### Valkey Operator: "should" items
- melancholictheory has PRs up for some of these; one was blocked on Joe's per-node ConfigMap change and has now been updated, so it can be reviewed and merged.
- Failback: the primary starts on node index 0 but can fail over to another index over the cluster's lifecycle. Initial API sketch lets users configure failback after a quiet period.
  - Daan: consider jitter, so that many Valkey clusters in one Kubernetes cluster don't all fail back at once.
  - Marked as a "should"; 1.1 is a realistic target since it needs more discussion.
- Primaries balanced across workers: blocked on the failback issue; closes when that lands.
- Reconciliation performance metrics: already captured, but documentation is missing. Tagged as documentation; will be covered in a round-up of missing docs.
- Dashboards: Joe will share a scrubbed Grafana dashboard for operator-managed clusters (uses kube-state-metrics to turn status fields into metrics). Intended as a baseline starting point, not an opinionated dashboard. Daan has a similar one for Postgres.
- Valkey Admin (Ishan's question):
  - Joe: the operator's job is observability of what the operator is doing (healthy, reconciling, stuck on a missing pod). Observability into Valkey itself is for tools like Valkey Admin or BetterDB.
  - Valkey Admin can be attached today as a sidecar via `spec.containers`, though it is a bit messy. Joe's feedback to the Valkey Admin team at ValkeyConf: avoid needing a sidecar, or support dynamic reload so updates don't require rolling database pods.
  - Edith (chat): example of the Percona Postgres operator adding PMM as an optional sidecar that registers with the server on startup ([pmm.go](https://github.com/percona/percona-postgresql-operator/blob/498d50bf74e57c90a13cb374047ff2bd0ee42aeb/percona/pmm/pmm.go#L246-L283)). Something similar could make Valkey Admin optional at install time.
  - Ishan to follow up with Joe by DM, or at the 17 Dec call after RC1.
#### AI review instructions and human PR descriptions (Daan)
- Related PR: [valkey-operator#507](https://github.com/valkey-io/valkey-operator/pull/507) (already merged).
- Daan: a human-written description forces the author to think about and understand the change. An alternative that works for his team: keep the AI description but have it leave the human section empty, and instruct the AI to be concise and always explain why the change is needed.
- Bjorn: AI tools may fill in the human section anyway, even when told not to.
- Joe: fine with AI doing the "paperwork", as long as there's a short human paragraph on what is being added. The AI part can sit in a collapsible section.
- Inspiration: [Simon Willison on details/summary](https://simonwillison.net/2026/Nov/9/details-summary/)
#### Helm charts for the operator and valkey-resources (Ishan)
- Ishan dropped the single shared project board topic for now.
- Joe: the operator Helm chart matters more than valkey-resources and needs little work beyond the PR he needs to deploy the operator with Argo CD (input welcome from anyone experienced with Argo CD).
- valkey-resources does not need to ship at the same time as 1.0; there is more time to settle its values. Ishan: refactor the valkey-resources architecture after the operator RC.
- Priority: operator 0.10, then the 1.0 RC.
#### Operator images on Docker Hub (Ishan)
- Operator images are pushed only to GHCR. Kyle's earlier answer was that Docker Hub would come at 1.0.
- Daan asked what problem this solves, since it adds complexity. Ishan: visibility; people search Docker Hub. The operator currently only shows up there under Docker Hardened Images. Valkey core is pushed to both registries, so that's the pattern to follow.
- Bjorn: the publish workflow needs updating. Daan: Valkey's Docker Hub credentials probably already exist.
- Ishan will create an issue, self-assign, and aim to have it working before the RC.

### Tech call 2026-11-19 (14:00 UTC)

#### Housekeeping
- Valkey 9.2 public release at 15:00 UTC (10 AM New York); Kyle dropped early to coordinate it.
- The Valkey Helm announcement blog has been cross-posted to the DoK blog (thanks Sergey).
- Ishan is OOO 9-12 Dec; Joe volunteered to chair the 10 Dec call.

#### Valkey Operator: release plan and API versioning (Joe)
- v0.9 released last week; v0.10 planned for next week.
- Feature freeze remains 1 December.
- A v0.11 after 1 Dec has been floated as a pre-1.0 migration step onto the `v1beta1` CRD API version. Not decided yet.
  - Daan questioned whether it is needed: if v0.10 starts rejecting deprecated fields, we may be able to go straight to 1.0. Daan drafted an issue on promotion to beta that explains the process; Joe to review it alongside the support matrix and versioning plan.
- An RC is planned before 1.0.
- Proposed `spec.config` change: move from `map[string]string` to a list of `{name, value}` entries.
  - Provides an abstraction over a Go primitive, enables Kubernetes patterns such as `valueFrom` (e.g. downward API), and allows duplicate keys like `loadmodule` (not the primary reason).
  - Migration impact still to be worked out. Rationale: this is the last chance for a breaking change before committing to beta.
- On the "~14 months" figure (Kyle's question): this is Kubernetes API convention, not SemVer. A beta API version signals roughly a year without breaking changes; alpha makes no promises.
  - Deepak: beta allows minor modifications, `v1` is the stable commitment.
  - Joe: promotion to `v1` usually follows 1-3 years without changes. Within beta, prefer adding new fields and deprecating old ones (or a `v1beta2`) over breaking changes.

#### Valkey Operator: 1.0 board and blocked PRs (Joe)
- Several PRs blocking 1.0 were opened by contributors who are now unresponsive. Volunteers needed to pick them up.
  - Joe to post the list in Slack; Ishan asked for it to also go to the Valkey help-wanted channel.
- Forced takeover PR: needs to change direction, but the author has pushed new commits recently.
  - Daan suggested explicitly asking the author whether they can continue in the next 1-2 weeks.
  - Decision for 1.0: the operator should not act automatically where there is a risk of data loss; this stays a manual operation.
  - Bjorn: the PR is large but the fix should be small. Daan has bandwidth this week and next to help.
- Priority: data-safety items are blockers. Other issues on the board can slip to 1.1. Joe wants to avoid scope creep from newly reported bugs.
- Bjorn asked for a way to see Sentinel-related issues; a Sentinel label exists and Deepak will apply it.
- Joe has limited time right now (on call for Black Friday next week) and expects more time in December.

#### Valkey Operator: PR triage
- As of 13:00 UTC: 55 open PRs (3 approved, 31 awaiting approval, 7 active drafts, 14 stale).
- Many are reviewed but waiting on merge order:
  - Config map refactoring (to fix bugs) is blocking several PRs.
  - Daan's change to stop reconciling a Valkey node without an owner had to land first; Joe now has a stack of 5 PRs for per-node config maps, which in turn blocks 2-3 more.
  - Parallel cluster state lookups block the hibernation feature contributed by Sergey.
- Improvement: mark PR dependencies explicitly with blocked-by relationships in GitHub.

#### Valkey Operator: Sentinel / standalone (Deepak)
- Several PRs merged. The Valkey CRD is merged on the feature branch; the Valkey controller PR is pushed and being tested.
- Contributions are coming in (e.g. from Shashi). Deepak is asking reviewers to go through PRs in sequence.
- No dedicated meeting slot needed; it will be covered in the operator section, with more focus after 1.0.
- Question: merge the alpha-gated CRD and controller to `main` now?
  - Joe: wait until the 1.0 release branch is cut (around the 1 Dec freeze/RC) to avoid exposing unready features. Ishan and Bjorn agreed.
  - Deepak will keep raising sync PRs from `main` into the Sentinel branch and will raise it again if the churn gets too heavy.
- 1.0 GA is estimated for early/mid January, with a target of Q1 2027.

#### Contributor growth (Ishan)
- Contributors are mostly the people already on this call.
- Kyle: the current number is healthy; more is not always better. Contributors usually come from job interest, so the focus should be on finding other organisations that care.
  - Operator: we are intentionally not making noise before GA, which limits inflow until then.
  - Helm: be very responsive to issues after 1.0 and engage those reporters. Ishan has started triaging Helm issues.

#### Documentation (Bjorn's question)
- After 9.2, documentation moves out of `valkey-doc` into the individual repos over the next ~30 days. The website will pull Markdown directly from each repo.
- No docs changes until then, since 9.2 will bring a lot of traffic to the docs.

#### valkey-helm: CHANGELOG and release notes
- valkey-helm has no CHANGELOG in its chart directory, unlike the operator and valkey-resources charts. Issue created and assigned to Silvio.
- Kyle: dislikes duplicating information, since release tags already generate notes.
- Joe showed that the generated notes are only commit summaries. The CHANGELOG is human-readable and gives one place to see what changed between versions (e.g. 0.8 to 1.0).
  - Current process: contributors add an entry under `Unreleased` in their PR; at version bump, `Unreleased` is renamed to the version (manually).
- Kyle: the operator does more here than the rest of the project; Helm currently looks like core/modules. Releases should be mechanical and not depend on people following conventions.
- RC release notes:
  - Joe: each RC lists changes since the previous RC; the GA release lists changes since the last GA release.
  - Kyle: this differs from the rest of the project, where each tag compares to the previous tag (linear). Fine, but be aware of it.
  - Silvio: RCs are uncommon for charts. RC entries in the CHANGELOG should be temporary and collapse into the final version at release.
- Silvio proposed a separate "upcoming" file that a release script moves into the CHANGELOG and into the GitHub release notes at version bump.
  - Agreed: start manually, script it later.
- References: [valkey-operator v0.9.0 release](https://github.com/valkey-io/valkey-operator/releases/tag/v0.9.0), [Kubernetes CHANGELOG format](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.37.md#changelog-since-v1371) (Deepak's example), [Slack thread](https://valkey-oss-developer.slack.com/archives/C09JZ6N2AAV/p1794912410625069)

#### valkey-helm: 1.1 release
- Ishan has a PR open for valkey-helm 1.1 with Valkey 9.2.0.
- The 9.2 changelog is not small, so Silvio will run his test suite against a live EKS cluster first (end-to-end, failovers) and then merge and release.
- Silvio will save and share his test setup and prompt; live-cluster testing should become part of the normal release process.

#### valkey-resources: first-class values (Joe's PR)
- Ishan and Daan tested the functionality and it works. Ishan likes the values file approach but not the embedded JSON.
- Silvio: likes the proposal as a lower barrier to entry, as long as we can maintain it.
- Daan: uses his own chart. Prefers explicit values with comments and suggested settings over defaults and extra abstractions.
- Deepak: Helm should be a tool, not a service; any "intelligent" configuration belongs outside the chart (they use a parent operator that sizes clusters from QPS and data size).
- Ishan: we should avoid a kube-prometheus-stack-sized values file.
- Joe: the operator CRD is already the abstraction. Adding another layer in Helm risks confusion when the operator docs say one thing (e.g. `spec.scheduling...`) and Helm uses different keys. Limit Helm-side changes to working around Helm quirks, e.g. dictionaries instead of lists so hierarchical overrides merge.
- Silvio: the CRD's deep nesting (e.g. TLS under networking) is a barrier for new users; the examples help. Suggested a guided generator or tutorial.
  - Joe: that is the aim of story-driven, user-facing docs, starting next month.
- Keeping the values schema in sync with the CRD is currently manual (issue open). Joe: not a priority; once the operator 1.0 spec is fixed, generate it and hand-edit if needed. Schema validation matters more for valkey-helm, where values change often.
- Release order: the operator Helm chart ships the same day as Operator 1.0 (Deepak and Daan both use it). valkey-resources can follow later.
- Reference: [Slack thread](https://valkey-oss-developer.slack.com/archives/C06RQ5P6QPL/p1795016545624889)

#### valkey-helm: project board and resource defaults (Ishan, Silvio, after the call)
- Ishan proposed a Kanban-style project board for valkey-helm covering bugs, tests and feature requests, with a release train every 2-4 weeks.
  - Silvio: stay close to how upstream Valkey works; he has been using milestones so far.
  - Ishan to set up the board with Kyle, in line with upstream.
- Resource defaults issue: Silvio is against default CPU/memory requests and limits (risk of OOM kills or evictions in different environments). Prefers documenting tested sizes and exposing `maxmemory` as an explicit chart option with no default. To continue async on the issue.

#### Action Items
- Joe: post the list of 1.0-blocking PRs that need owners in Slack (and the help-wanted channel); explicitly ask the forced takeover PR author whether they can continue; review Daan's beta promotion issue; add blocked-by relationships between PRs; chair the 10 Dec call.
- Daan: help unblock the forced takeover PR and other 1.0 blockers.
- Deepak: apply the Sentinel label; keep syncing `main` into the Sentinel branch.
- Silvio: valkey-helm CHANGELOG issue; test and release valkey-helm 1.1 (Valkey 9.2.0); share the live-cluster test suite.
- Ishan: set up the valkey-helm project board with Kyle; triage valkey-helm issues.

### Tech call 2026-11-12 (14:00 UTC)

* Welcome Maitri
* Valkey Helm
    * 1.0.0-rc1 still in RC
        * Released today or tomorrow
        * Documentation being written too
        * Valkey 9.2 being released next Tuesday
        * https://valkey.io/valkey-helm/
            * This will be modified to include a link to the README docs
        * Update blog post announcing Helm chart that its now GA
    * Why Operator over Helm chart?
        * Running Valkey on Kubernetes, documentation topic, choice points, what does this look like, what does that look like, etc.
        * Lots of great reasons to use Helm/Operator
        * It should be the first point on the repo, what is the recommended way to run Valkey on Kubernetes
            * Cluster = Operator
            * Single instance for cache = Helm
            * 300 Single instances for cache = Operator
* Valkey Operator
    * What is the scaling limit of Operator?
        * TODO in perf testing
        * 
    * 0.9 releasing today
    * [[Release v0.9.0 · valkey-io/valkey-operator · GitHub](https://github.com/valkey-io/valkey-operator/releases/tag/v0.9.0)](https://github.com/valkey-io/valkey-operator/releases/tag/v0.9.0)
        * Update spec.users guide
    * Daan
        * Drafting an issue v1beta1
            * Going from v1alpha1 to v1beta1
    * Deepak
        * `spec.acl.userManagement` for Vault
    * Explicit about certain people experiment with it

### Tech call 2026-11-05 (14:00 UTC)

#### Agenda
1. valkey-helm: GA release and blog post
2. valkey-helm: Documentation on valkey.io
3. valkey-helm: New issues
4. Operator: Support matrix proposal
5. Operator: API deprecation and migration path
6. Operator: Config design proposal
7. Operator: Sentinel and standalone scope
8. Operator: Default user

#### valkey-helm: GA release
- RC2 went out this week. GA is targeted for **next week**, because Valkey 9.2 ships the week after and we don't want two releases in the same week.
- Ishan is out all next week, so Silvio is covering the release.
- Silvio: no blockers so far, and no complaints on RC2.
- Praveen (new attendee, evaluating Valkey internally) raised [valkey-helm#309](https://github.com/valkey-io/valkey-helm/issues/309): because of how the ClusterRoleBinding is configured, an operator scoped to one namespace can use its certificate to reach other namespaces.
  - This is against the **operator** Helm chart, not the standalone `valkey/` chart that is going GA, so it is **not a GA blocker**. The PR will be reviewed in due course.
  - Ishan asked Praveen to also test the operator and resources charts and file issues, since those are next.
- Blog post: Edith is drafting it. It still needs a README re-review (Silvio made minor changes) and input from Silvio. The plan is to publish alongside GA.
  - Kyle asked for draft PRs so the work is visible early. Edith will open a draft PR today.

#### valkey-helm: Documentation on valkey.io
- Ishan: the [chart README](https://github.com/valkey-io/valkey-helm/blob/main/valkey/README.md) has all the parameters, but how does that get onto valkey.io?
- Kyle: the site is mid-transition, and the CI jobs that pull content across repos aren't done yet. Guidance for now:
  - User-facing docs go in valkey-doc (valkey.io). Developer-facing docs stay in the README.
  - A README can have a short summary that links to valkey.io. Docs should have one canonical location.
  - Kyle offered to help with the valkey-doc PR.
- [valkey.io/valkey-helm/](https://valkey.io/valkey-helm/) is GitHub Pages from the repo. It serves [index.yaml](https://valkey.io/valkey-helm/index.yaml), which the release action updates automatically. It **must be kept** for HTTP-based `helm repo add`. The landing page content can be changed separately and is not the documentation.
- Ishan proposed a Deployment > Kubernetes > Helm section under Topics that covers all three charts.
- Silvio: the [installation guide](https://valkey.io/topics/installation/) and Get Started page should link to Helm/Kubernetes so people can find it. Current installation content is accurate.
- To continue async on Slack.
- Open (from chat): Edith asked who is working on [valkey-helm#286](https://github.com/valkey-io/valkey-helm/issues/286), which was raised in last meeting's notes.

#### valkey-helm: New issues
- [#307](https://github.com/valkey-io/valkey-helm/issues/307) Overriding valkey.conf settings in Helm
- [#302](https://github.com/valkey-io/valkey-helm/issues/302) (Silvio)
- Both are post-GA.
- From chat (Silvio): valkey-helm depends on Valkey 9.x features for Sentinel failover. Backporting to 8.x would need shell-script workarounds, so there are no plans for it unless there is strong user feedback.

#### Operator: Support matrix proposal ([#375](https://github.com/valkey-io/valkey-operator/issues/375#issuecomment-6612948860))
##### Joe's proposal
- **Operator versions:** only one major version is supported at a time, and only the latest minor.
- **Valkey versions:** in principle, follow whatever Valkey itself supports. At 1.0, only **9.0+** is supported.
  - 8.0 is blocked by missing legacy slot migration. An issue is open for anyone who wants to contribute it.
  - A contributor PR lets 8.0 pods start. They currently fail because the default shutdown-on-SIGTERM failover setting only exists in 9.0. We have version gating on configs but not on config enums, and that is needed anyway.
  - Proposal is to not support 7.2, since it goes EOL shortly after GA. Kyle expects 7.2 support may be extended.
- **Kubernetes versions:** officially support only non-EOL versions, but don't block deploying on EOL versions (no guarantees).
  - Currently pinned to 1.31 because of a topologySpreadConstraints feature.
  - New features should consider workarounds for older versions. The same applies to Valkey: for example, Joe's upstream config-defaults PR would only land in 10.0+, so the operator should have a workaround for earlier versions.
##### Discussion
- Deepak: the operator should encourage users to move to newer Valkey versions.
- Joe: people at several companies are stuck on 8.x for lack of capacity. Adoption is the top priority, which argues for supporting older versions.
- Kyle: research shows new versions are taken up slowly. Running a version behind is common, and upgrading to the latest minor within 3 months is uncommon. He suggested a calendar-based policy, e.g. supporting Valkey versions released within the past year.
- Bjorn: Ericsson lags at least a year, partly because of bugs found during internal tryouts.
- Ishan: 8 to 9 was a substantial engine change, and with few contributors, supporting 8 would add to Joe's maintainer load.
- **Agreed:** 9.0+ only for 1.0. Revisit 8.0/7.2 support after 1.0. Legacy slot migration is out of scope for 1.0.
- Legacy slot migration isn't only for 8.0: modules may not support atomic slot migration even on 9.0. The operator could detect this at runtime and fall back.
##### Operator versioning
- Ishan asked whether the operator goes to v2 when Valkey 10 ships. Joe: no. New Valkey features land in **minor** versions, with feature gating by Valkey version. Unsupported features are surfaced through an event, status or condition. There are no plans for a major bump.
- Kyle: the core team discussed Valkey 10 possibly being a long-lived major with minor releases. Possible triggers for an operator major bump: durability in Valkey 10, and Cluster V2 (consensus-based quorum). Deepak agreed Cluster V2 would change how the operator manages member joins.
- 1.0 means "ready for production".
##### Default image
- Bjorn: should the default image be in the matrix, or should users be required to set it?
- Joe favours removing default images from the code. Users would set the image in the spec, or pass defaults as an operator startup parameter (an existing issue already requests this). That way users control when upgrades happen, with no surprise version bumps on a pod roll ([principle of least astonishment](https://en.wikipedia.org/wiki/Principle_of_least_astonishment)).
- Pinning the image will go in the production readiness guide (not yet written).

#### Operator: API deprecation and migration path
- As GA nears, move away from "recreate your clusters" towards gentle migrations:
  - Support both `replicas` and `replicasPerShard`, mark `replicas` deprecated, and drop it in a later API version. Same for `spec.users` to `spec.acl.users`.
  - Daan: a field defaulting to zero during the transition is a danger zone.
- Release plan: currently 0.8, then 0.9, 0.10, then 1.0.
- Deepak asked whether deprecation follows: deprecated in V, both supported in V+1, removed in V+2. Joe is leaning towards absorbing breaking changes in CRD API versions instead: v1beta1 supports the deprecated fields, and v1beta2 drops them. v1 means no breaking changes without v2.
- Kyle: in product terms, beta means feature complete, and RCs are betas. Daan checked the Kubernetes definition: beta means the API is mostly stable, and breaking changes are allowed only with a migration path, which matches what we are doing. ([Kubernetes deprecation policy](https://kubernetes.io/docs/reference/deprecation-policy/))
- **Agreed:** move the CRDs to beta. The operator is called 1.0 because it is production ready.
- Joe will update the proposal with the comments raised.

#### Operator: Config design proposal
- A shared ConfigMap across the whole cluster causes bugs. For example, a new config that the running Valkey version doesn't support gets picked up when a container restarts (failed liveness probe, OOM).
- Proposal: **per-node ConfigMaps**. The issue collects the related config bugs and works as a design proposal/epic.
- Joe aims to flesh this out before 1.0. Please comment on the issues.

#### Operator: Sentinel and standalone
- Nothing for Sentinel or standalone goes into `main` before 1.0. Development continues on a separate protected branch (announced in Slack), tracked in Deepak's epic [#572](https://github.com/valkey-io/valkey-operator/issues/572).
- Decoupling refactors could go to `main` later, probably not before 1.0.
- The branch will get Docker images so people can try it. The plan is to merge it into `main` around 1.1/1.2.
- Ishan confirmed RC1 (first week of December) won't include Sentinel/standalone. He suggested a 1.1 RC about 2 weeks after GA. Joe: that's the goal.

#### Operator: Default user
- [#489](https://github.com/valkey-io/valkey-operator/issues/489) (documenting the default user) is to be superseded by [#593](https://github.com/valkey-io/valkey-operator/issues/593).
- Today, Valkey creates a default user even when `spec.users` is empty or only defines other users (e.g. Alice, Bob). That is effectively a backdoor.
- Proposal: disable the default user unless it is explicitly enabled in `spec.users` (e.g. `enabled: true`).
- Daan: in the valkey-resources chart values, include the default user commented out so it's visible.

#### Not covered
- Handling quorum loss
- Waiting for caught-up replicas when draining a primary ([#562](https://github.com/valkey-io/valkey-operator/pull/562))
- Child resource naming: settled (Deepak)

#### Action Items
- **Edith:** open a draft PR for the Helm GA blog post and README changes (today)
- **Silvio:** review the blog post and README; cut valkey-helm GA next week
- **Silvio, Edith, Kyle, Ishan:** settle Helm docs placement on Slack; open a PR to valkey-doc and link it from the installation guide
- **Praveen:** test the operator and resources charts and file issues
- **Maintainers:** review the PR for valkey-helm#309; find an owner for valkey-helm#286
- **Joe:** update the support matrix proposal (#375) with comments; flesh out the per-node ConfigMap design before 1.0
- **Joe / contributors:** remove default images from the operator (piggyback on the existing issue)
- **All:** comment on #593 (default user) and the config issues

### Tech call 2026-10-29 (14:00 UTC)
 
#### Meeting logistics
 
- Ishan is unavailable for the next two weeks (travelling to Pune with limited connectivity, then Diwali). He may join on 5 November but cannot promise.
- 5 November: Kyle will chair.
- 12 November: Bjorn volunteered at the start of the call, and Joe later offered to take the chair back. Confirm who runs it.
- Deepak introduced two teammates, Souvik and Krishna Priya (KP), who will start contributing over the coming year.
- Ishan asked Souvik to join the Valkey K8s Operator Slack channel and help test the valkey-resources PRs Joe raised. Ishan has reviewed and tested all of them and they look good, but more eyes are better. Daan has been asked to review them too and will look tomorrow.
#### Inactive maintainers and the review policy
 
- Inactive maintainers (also a topic at the Contributor Summit):
  - Kyle: not resolved at the project level. Core also has inactive maintainers. Normally people are asked to give up maintainership if they will not be active, but maintainers who are simply missing stay on.
  - A "maintainer emeritus" status has been discussed: an acknowledged inactive state that can be reactivated. It reduces the risk of live access and full responsibilities staying with someone who has not participated for a long time and then returns to disrupt plans.
  - There is no process today. A broader decision would go to the core TSC.
  - Daan: he is a passive maintainer on valkey-helm (he created a chart once and became a maintainer). Happy to do more if expected, and equally fine not to be a maintainer.
- Reviews and bandwidth:
  - Ishan prefers two reviews on every PR, but with limited reviewer bandwidth PRs go stale across the charts.
  - Kyle: if the maintainer is confident in the area, a one-maintainer rule keeps PRs moving. Two maintainers are not necessary for every change, but maintainers should not merge their own non-trivial code.
  - Daan agreed: rely on trust and judgment, and ask for a second reviewer on complex or impactful changes. He also raised GitHub's setting to block self-approval, and a security angle: maintainers can usually cut releases, so a compromised account could push a change into an official release. Kyle prefers convention over enforcement but accepted the point.
  - Silvio: straightforward fixes can go through with one review, new features and complex changes ideally get more than one reviewer.
- Outcome: write it down. Open a PR to the maintainers document (MAINTAINERS.md) that uses a label (for example feature or major feature) to require two maintainers, and leaves simple changes to judgment. Silvio: "documented, or it doesn't exist".
#### valkey-resources: dropping the `-valkey-resources` name suffix
 
- Today a release named `test` produces resources named `test-valkey-resources`. Ishan raised the PR (part of a stack Joe wrote) removing the suffix, and is in favour. Ishan approved it during the call.
- Joe: other charts do not append their chart name. It looks like boilerplate that was never removed. He is migrating dev workloads to the charts to dogfood them.
- It is a breaking change for existing releases. The documented workaround is to override the full name values. The chart is pre-1.0, and Daan (who added the suffix originally) agrees it should go and expects very few users to be affected.
- Silvio: check the subchart case. When the chart is a subchart, the release name comes from the parent (for example `nextcloud`), so resources such as ConfigMaps can collide unless a suffix like `-valkey` is applied. A configurable suffix value, defaulting to `valkey`, would cover it.
- Joe: defer that. If someone makes the case, a value to enable infixing can be added later.
#### Naming and taxonomy
 
- Kyle: the project's position is to avoid embedding "Valkey" in names where it is not needed.
  - Infix naming caused real headaches when the project forked, and legal advice had to get involved. The Valkey name is owned by the Linux Foundation, so descriptive names let a future fork avoid carrying the trademark.
  - This is not ironclad. Minimise rather than eliminate, and especially avoid it where it would force breaking changes later. Where it makes sense in context (for example subcharts), use it.
- Daan: these are two separate topics (the `-resources` suffix, and putting Valkey in names at all). Naming pods or services after Valkey still makes sense to him.
- Joe: the operator already prefixes some of the resources it creates with `valkey`.
- Roberto: the trademark is not the problem since this is an official project under the org. What matters is a consistent taxonomy (for example `valkey-<domain>-<thing>`). Core inherited inconsistent client repository names from the Redis equivalents, and an attempt to rename them consistently was dropped because of breakage risk. Write the taxonomy down and keep to it.
- Kyle: naming is hard and names get sticky quickly once they are in YAML, so move cautiously.
  - Example: the Helm release blog uses "standalone" and "replicated" as separate modes, but in Valkey standalone includes replicated, and its opposite is cluster mode. Some providers also call Sentinel a "cluster", which it is not in Valkey.
  - Needed: a definitive project glossary. Until then, if you are unsure what to name something, tag people on the PR or issue for second opinions rather than charging ahead.
- Ishan: agrees a glossary is needed.
#### Consistent values across the three charts
 
- Joe: when building the valkey-resources PRs he asked his AI agent to keep values consistent with the other charts. He does not want different value structures for the same thing (for example network policy) in different charts.
- Ishan: agreed. Kubernetes-native settings such as network policies should look the same in all three charts so users do not have to relearn them.
#### Replicas per shard rename
 
- Bjorn added the issue for renaming the `replicas` field so it is explicit that it counts replicas per shard (agreed on last week's call).
- Ishan's recap: 1 replica per shard means one primary and one replica (two pods). 0 means a single primary pod. A shard owns a range of cluster slots.
- Joe and Roberto are fine with it, the language is clearer. Joe added the issue to the 1.0 board.
#### valkey-helm RC1
 
- The RC PR is up and Silvio is testing it, with Roberto helping. Some issues found during testing are being worked through.
- Silvio finished the last RC task and expects to cut RC1 (standalone and Sentinel) by the end of today.
- Roberto will hold the Valkey newsletter so it can announce the RC (about a couple of dozen recipients, the best channel to get people testing), and can ask for a social media post. Silvio will tag him on Slack as soon as it is released.
- A blog post is planned for GA, so the RC announcement is aimed at testers.
#### Valkey Operator update (Joe)
 
- v0.8 of the operator and its charts was released last Friday. Please upgrade.
- 1.0 board: most of the issues blocking 1.0 now have PRs against them. About a month remains until feature freeze (1 December).
- New issues are arriving, and bugs should be squashed as a priority. Joe has not yet triaged the newest issues to see whether they block 1.0.
- Joe is wary of new major feature requests so late. Small additions are fine (recent example: service account support). Capture bigger requests as backlog issues (Roberto agreed: stabilise, ship the first release, then add more).
- Contributors are welcome to build larger features on their own branch and drip-feed PRs, as long as it fits the 1.0 schedule. Reviewing PRs and triaging bugs is the biggest unblocker for velocity.
- Joe's GitHub notifications are in poor shape for now. Ping him on Slack rather than tagging on GitHub.
- Joe's remaining to-dos: outline what is expected after 1.0 (1.1 and beyond). His time is tight because of Black Friday preparations.
- Data safety and recovery (Bjorn):
  - A few recovery and data safety issues should land before the next release. #550 looks mergeable and Bjorn will merge it if nobody objects. #477 helped a lot in his chaos testing runs. He will focus on these.
  - Joe confirmed both are on the board and can prioritise them if they are critical.
- TLS and mTLS (Daan):
  - A contributor's certificate and mTLS work is split into four PRs and the first is close to ready. Merging only the early phases could leave something half-working, so merging needs coordinating.
  - Daan would like it in 1.0 but accepts other work comes first. Joe asked the author to split it and will work with them to land the PRs in quick succession before the next release (the week after next). If the series is incomplete at release time, the partial commits can be reverted for the release and merged back into main afterwards.
  - Daan's team also found an upstream Valkey bug with loading certificates.
- Community: the operator repository reached about 400 stars in the last week (Joe is wary of stars as a popularity measure but will take it). valkey-helm is at 338. Ishan noted a new interested team asked about the operator on Slack, and Daan reported that another service moved to production on Valkey last week.
#### Roadmap document vs Kanban board
 
- Paul asked which to use for what is covered by 1.0.
- Joe: the Kanban board is the source of truth. The roadmap document was written about a month ago and he will update it to point to the board. The replicas per shard rename is an example of an item added to the board that is not in the document.
- Paul will work from the board while helping someone with data safety queries.
#### Prometheus rules and monitoring PR
 
- Context: a PR proposes shipping Prometheus rules and a dashboard in the operator repo (Daan raised the topic two weeks ago).
- Daan: alerts about the clusters the operator produces do not belong in the operator repo. If they are shipped, they should live in the chart that deploys the cluster (valkey-resources). Personal view: do not enforce many alerts, alert on symptoms rather than causes, and keep any alerts advisory.
- Ishan: make them opt-in, off by default.
- Joe: guidance on monitoring the operator should not be Prometheus-only. The PR also changes the exported metrics, so it is not atomic. The metrics change should be its own PR and he is happy to add additional metrics. He suggested a Helm value to enable Prometheus rules for the operator itself, not for the Valkey instances it provisions.
- Outcome: Joe will leave a comment and close the PR. Everyone agrees the work belongs in the Helm repo behind an opt-in value.
#### Automated PR and release testing
 
- Roberto asked whether there is a system to test PRs mechanically.
- Joe has an agent skill for reviewing PRs open in the valkey-operator repo. It acts as a first pass for readiness for human review and standardises what is checked. He also uses a separate skill when testing a release, which introduces failures. PRs are tested on a real kind (Kubernetes in Docker) cluster. He wants feedback on the PR and still has comments to address.
- Roberto: please share it. He will work with the EKS team to run it against EKS and is still waiting on Google for GKE access. The goal is to test every release, or at least merges to main, across multiple environments.
- Joe: lean on Bjorn's chaos testing suite, and look at Chaos Mesh for anything reusable. Ideal workflow: when a PR is raised, deploy it to a real cluster, verify that it does what it says, then try to break it and check for instability. This needs cloud resources.
- Roberto: AWS can provide resources, but more than one cloud is preferred. Joe will ping him on Slack.
#### Operator with persistent storage
 
- Daan asked whether anyone runs the operator with persistent storage. He only runs in-memory today, and is wary of low mileage before GA.
  - Based on his experience with CloudNativePG (a few hundred databases): volume mount failures and pods that cannot be scheduled.
  - His setup uses OpenEBS local volumes. Ideally the operator would let him declare a node dead and have the pod replaced without manual intervention on the PVC. This has been raised before and is not needed for 1.0, but he wants to understand how the operator exposes such failures.
- Joe: he plans to run dev workloads as a StatefulSet with persistence enabled, wants partial resyncs when pods are cycled, and can be the guinea pig. Deterministic zone scheduling should keep pods in the same zone as their volume.
- Bjorn: chaos testing shows StatefulSets getting stuck when a Kubernetes node is killed. Ericsson uses Deployments (no persistence) for this reason. Documentation on how to handle the situation is needed.
- General agreement that the volume issues are not Valkey specific, and the question is how the operator surfaces and handles them. Daan will try persistence himself in the next few weeks and report back.
#### Post-1.0 work and upcoming topics
 
- Deepak is working on the post-1.0 items: the Valkey controller, the Sentinel controller, and Valkey ACL. The related issues are labelled post-1.0, so those PRs will stay open for now. Joe will catch up with Deepak on a few points.
- Ishan posted discussion #544 on native S3 and blob storage support. To be discussed next week (Joe pointed to a similar existing discussion).

### Tech call 2026-10-22 (14:00 UTC)

#### valkey-helm: release candidate and GA timeline

- RC1 for the standalone and Sentinel chart has not been cut yet. A few more PRs came in yesterday and Silvio expects to wrap them up tomorrow.
  
  - RC1 targeted for Friday 23 October or Monday 26 October.
- Silvio floated a 1.0 the week after RC1 if nobody reports issues. Kyle and Ishan: RCs should bake for at least 2 weeks, so GA follows two weeks after RC1.
- Next week's call will review any feedback on the RC.
- Kyle to tell anyone known to be using the chart that the standalone and Sentinel RCs are available to test. These are the real users, so their feedback matters most.
- Early adopters:
  
  - Kyle knows of companies running it in dev environments but cannot disclose them.
  - Mads's team is believed to be running it in test, but not in production.
- No other major Helm topics this week. Silvio is working through a number of open PRs.

#### valkey-helm: documentation ([[#286](https://github.com/valkey-io/valkey-helm/issues/286)](https://github.com/valkey-io/valkey-helm/issues/286))

- Ishan asked whether Dragos is working on the docs. Dragos was out today, Kyle will double-check with him. Ishan has had limited capacity recently and will pick docs back up.
- Rushabh presented #286, a proposal to improve the chart README and docs, based on a review of other well-maintained charts such as Argo CD:
  
  - The current README has no basic Helm install commands, no versioning badges and no Artifact Hub information, so a newcomer cannot get started from the README alone.
  - There is no contributing guide for the chart.
  - Proposal: a top-level README with a basic install, generated values tables and the different installation types, followed by contribution docs. The first PR covers the top-level README.
- Silvio supports the direction:
  
  - He maintains the charts and uses helm-docs to generate the values tables so they stay maintainable.
  - The README is already very long, largely because many incoming PRs are AI-assisted. It needs to be streamlined.
  - Start with the first PR and break the rest down from there.
  - A README listing all values is standard. Install guides, caveats and architecture can live in the repo, on the website, or both.
- Kyle: Valkey documentation is being federated to the relevant repos. The markdown files will live in the valkey-helm repo and be rendered on valkey.io.
  
  - Keep the README to the bare minimum to avoid duplication and drift: how to get started, plus what only a GitHub README should carry (the contribution model and project process such as this meeting).
  - User documentation belongs in the markdown files that render on valkey.io. The README links there for deeper docs.
- Ishan: this matches the Contributor Summit conclusion that documentation lives where the code lives. All three Helm charts get their own docs.

#### valkey-helm: GA blog post and communication

- Sequence agreed: update the README first, then publish the blog post.
- Purpose of the blog post:
  
  - Announce that the chart exists and give a short getting-started slice (it is fine for this to be replicated in the README).
  - Call to action at the end linking to specific README sections: try the chart, and how to contribute.
  - Thank the contributors (Kyle named Ishan, mk-raven, Silvio and everyone else who contributed).
  - Cover what comes next and how subsequent releases are tracked.
- Kyle: be careful about leaning on the operator in the post. Operator GA is still about 4 months away. Mention that the team works closely with the operator team, but do not go deep, so nobody delays adopting the Helm chart while waiting for the operator. Silvio: still make the distinction clear between when to use the Helm chart and when to use the operator.
- Edith created an issue for the Helm GA blog on the [[valkey-io.github.io](https://github.com/valkey-io/valkey-io.github.io/issues)](https://github.com/valkey-io/valkey-io.github.io/issues) repo. Silvio and Edith will work on the blog in the meantime.
- Rushabh suggested a follow-up series after the announcement: installation, then upgrade and migration and breaking changes, with canonical backlinks, plus community use cases.
  
  - Kyle: the upgrade post fits best with the next release (for example the 1.1 announcement includes how to upgrade from 0.x to 1.0).
  - Further blog ideas: open an issue on the valkey-io.github.io repo with the `blog` label so it can be tracked.
- Kyle will get the launch slotted into the Linux Foundation managed Valkey social media. A video is finished and waiting to be released.

#### Artifact Hub

- Rushabh noticed the Valkey Helm chart on Artifact Hub is published under mk-raven's personal user, not under a Valkey org.
- Silvio: the chart was imported into the Valkey org, but there is no official Valkey user on Artifact Hub yet. One chart needs to be marked official, and more than one person needs to be able to manage it.
- Kyle: the Linux Foundation manages a shared username and password vault. A Valkey user will be created on Artifact Hub, credentials stored in the vault, and access given to the maintainers. Kyle takes the action.
- Ishan: project knowledge is fragmented because both projects were inactive from roughly February to June and have picked up again since July. Everything needs to be patched up before GA.

#### Valkey Operator: v0.8.0

- A bug was blocking the v0.8.0 release. Joe raised a fix PR and it was approved just before the call.
- Goal is to release today or tomorrow. Joe is running AI agent reviews over the commits and PRs merged this cycle to catch problems before tagging (relayed by Bjorn).

#### Valkey Operator: open PRs and issues

- Daan is helping review PRs and fix bugs. He asked Bjorn to look at [[#537](https://github.com/valkey-io/valkey-operator/pull/537)](https://github.com/valkey-io/valkey-operator/pull/537) (a crashed primary coming back up with an empty data directory).
- Bjorn is running chaos testing and found that failure as one of the problems.
  
  - Related concern: without AOF enabled, waiting for a crashed primary to restart can lose more data than failing over to a replica. Bjorn may open an issue for discussion.
- Daan: happy to be pinged for a second pair of eyes on any issue.

#### Valkey Operator: naming of `spec.replicas` ([[discussion #241](https://github.com/valkey-io/valkey-operator/discussions/241)](https://github.com/valkey-io/valkey-operator/discussions/241))

- Question: should `spec.replicas` be renamed (for example to a Valkey-specific name), and to what?
- Background:
  
  - Bjorn recalled an earlier discussion where Roberto wanted more Valkey-specific naming.
  - Ishan recalled Madeline saying the project should follow Kubernetes-native naming where possible.
  - In Kubernetes `replicas` means the total number of pods, whereas here it means replicas per shard, which is the source of confusion.
- Replication factor was considered and rejected. Daan: it overlaps with Kafka, where a replication factor of 1 means a single copy, whereas one replica in Valkey means two copies.
- Preferred option: a replicas-per-shard name. Ishan and Daan both favour it, because it removes the ambiguity entirely.
  
  - 0 means a primary only (1 pod), 1 means a primary and one replica (2 pods), 2 means 3 pods, and so on.
- Decision (initial): go with replicas per shard. Bjorn will post the decision on the discussion thread so it is recorded, and anyone who objects can do so there. Joe was not on the call.

#### Shard terminology

- Kyle asked for care with the word shard. In Valkey a shard is a collection of nodes that serve the same set of slots and replicate from each other. Ishan's description (one primary plus 0 to N replicas) matches how the operator uses it.
- If the operator ever deviates from the Valkey or the Kubernetes definition of a term, it must be explicit about it, both in code and in documentation.
- No need to take this to the TSC. Kyle will add the quote of the shard definition to the discussion.
- The 27 August naming notes cover primary and replica as the preferred terms, but do not address the word shard.

#### Distribution support and testing matrix

- Bjorn asked whether anyone runs the operator on OpenShift. Kyle has not heard of anyone, will follow up with a contact, and knows of one team planning operator and Kubernetes work on OpenShift early next year.
- Bjorn: OpenShift may use a different networking layer, which could affect the operator. Some Ericsson teams use OpenShift and report differences. Worth testing at least once.
- Kyle: as soon as the operator is released, expect questions on OpenShift, EKS, GKE and other distributions. There is no defined testing matrix today.
- Ishan understood from Roberto that EKS and GKE contacts would join this call to help with testing. Roberto reported that an EKS contact at ValkeyConf was not aware of the Helm chart or operator work. Nothing is confirmed. Kyle did not see the EKS team at ValkeyConf, but Roberto may have had separate conversations.
- Parked for now. Anyone who needs OpenShift support can raise an issue.

#### Project health (context from Kyle)

- A Linux Foundation presentation showed Valkey engagement (views, reads, followers) is well above average for LF projects.
- Share of voice between the two projects is now about 33% Valkey and 66% Redis, up from about 5% a year ago.

### Tech call 2026-10-15 (14:00 UTC)
  
- Transcripts are not generated when Kyle does not join the call. Zoom reports that transcript requests could not be sent because the host has not joined, even though Kyle created the meeting. The host is technically LFX.
- Ishan noticed the pattern over the last few weeks: no transcript on the calls Kyle missed. The minutes are generated from the transcript, so this directly affects them.
- Kyle checked the LFX control center: the AI summary only shows a summary from 13 August, around when the call time was changed. Not resolved on the call, to be figured out offline.
#### valkey-helm: RC1 and 1.0 plan (Silvio)
 
- RC1 is almost ready.
  - Silvio is merging the breaking changes today, as no further comments came in. Two more commits go out today, then Greptile reviews them before they are merged.
  - One contributor wants to rebase a couple of their changes on top of the breaking changes merge. RC1 goes out as soon as those are in.
  - Target: RC1 on Saturday or early next week. If there are no complaints or new requests, 1.0 GA by the end of the week after the RC. Another RC can follow if needed.
- Testing
  - Rushabh is helping test the RC PRs and find issues. Ishan has limited time right now, vouches for Rushabh and asked whether more testers are needed.
  - Silvio has tested a lot and also used Claude to run a bunch of scenarios. It has been rock solid so far, so he considers the testing good enough.
  - Once the RC is out, ask the community to test it against their own use cases. With no feedback, release 1.0. Most issues will probably surface after release and get fixed as they come.
- Sentinel startup time
  - The Sentinel startup scripts work and were tested extensively, but they are complex (marker files that get touched, configs that change during boot) and Silvio thinks startup is delayed because of it.
  - Silvio wants Joe's help after the release to simplify startup, in particular to understand how Sentinel works out which nodes are online during boot.
  - Joe: some startup time is expected when replicas sit in one StatefulSet and progress waits for all of them to be healthy. The Sentinels need to come up, discover the current primary, then tell the replicas one by one to replicate. He has not looked at the script yet.
  - Silvio to post a summary of how the startup script works on Slack. Joe will set a reminder to look at it.
- Blog post
  - Silvio will draft a blog post for the Helm release. Order of work: RC first, then docs, then the blog post. Silvio is happy to start planning on Slack.
#### valkey-helm documentation
 
- Follow-up from the Contributor Summit: the valkey.io/valkey-helm page should be deprecated and the documentation moved into the Valkey docs.
  - Today the page is a stub covering installation only (Valkey standalone, the operator and the managed cluster chart). It says nothing about features or what each option does.
- Kyle: documentation is being decentralised. Rather than one central docs repo, each repo gets a docs folder that the website build picks up. The website may still hold some metadata, and the details are in flux. Dragos on Kyle's team is leading the transition. Kyle suggests a docs folder with a markdown file in the Helm repo.
- Joe: that page appears to be used by Helm for adding the repo, so any change must keep the `helm repo add` instructions valid. Kyle thinks there is GitHub Pages metadata that Helm uses, and Joe believes so too (not verified yet).
- Kyle's concern: anyone in the Valkey GitHub org can create these GitHub Pages and there is no conflict resolution, so what gets published depends on build timing. This should be centralised, and the piece Helm consumes (not fully understood yet) should be separated from the actual documentation.
- Silvio: probably one set of documentation for all the Helm charts, linking out to each specific chart.
- Action: Ishan to create an issue on the website repo and one on the Helm repo, link the two, and then investigate how to address it as a project.
#### Valkey Operator: 1.0 blockers and releases (Joe)
 
- Focus is clearing the 1.0 blockers.
  - The client provider refactor is progressing and should be fully deployed by the end of the week. It reduces CPU and memory use in the operator and centralises client configuration.
  - Joe raised a PR adding a no-op init container, so adding an init container later does not roll pods. It has review comments and Joe will get back to them.
  - Review priority: PRs that fix bugs first, new features when time allows. Joe asked for help reviewing, and to ping him on anything that is burning.
- Operator 0.8 is targeted for next week, with the client provider refactor and the bug fixes that land before then.
- Per-database ACL permissions would be good to land before 1.0, since ACLs are being refactored anyway, but it is not the highest priority.
- TLS and external access
  - Joe is not up to date on TLS. The plan is to ship TLS and external access in whatever state they are in at 1.0, possibly described as limited TLS and external access features. He asked others to join those discussions.
  - Joe scoped out the TLS API design and it is approved, but the components are not built yet. Bjorn: a PR is almost finished but has been hanging for a while.
  - Daan has a higher need for mTLS, but neither mTLS nor external access is meant for GA. As long as basic TLS is part of GA it is fine. Take the rest async.
- CRD migration to beta
  - No issues exist yet. It has only been discussed, with the intention of moving the CRD to beta. Joe would appreciate an extra pair of hands.
  - Daan is back after a few weeks away. He will focus on the open bugs first, then raise the CRD migration issue.
- Client refactor and open PRs
  - Deepak asked whether the client refactor will cause merge conflicts on open PRs. Joe: possible, one contributor already tried a rebase midway through the related merges. Once they are all merged, Joe will announce on Slack that client creation was refactored and PRs should rebase on main.
  - Deepak: merge it as soon as possible, since many PRs depend on it, including his Valkey CR work. Joe: the Valkey CRD work may be affected while everything is consolidated before 1.0.
  - Deepak raised a PR earlier that day to start removing coupling in the codebase. Joe: decoupling is a priority, so that after 1.0 is cut (possibly from a branch) work on the Valkey controller can start.
  - Deepak's PR currently mixes the general refactor with the Valkey controller. He will raise the general refactor as a separate PR. Joe: fine if it removes coupling or abstracts away cluster specifics, he will review when there is time.
- Tracking post-1.0 work
  - Kyle: no scope expansion before 1.0, but features marked as fast follow need to be clearly tracked. Joe: they are in his head for now, which does not scale. Agreed to create a board for 1.1.
  - Kyle takes the action to sort items onto a board based on this feedback and the summaries, and will need collaboration from Joe to get it right.
#### Alerting and production readiness
 
- Daan asked whether there is guidance or ready-made alerting for running Valkey with the operator.
- Joe: a production readiness guide is planned. The quickstart cluster is seven lines, but production will want topology spreads, probably persistence and more, so the guide will recommend a well architected config.
  - Still pending: the metrics and status conditions to watch and alert on. Joe would include this under production readiness.
- Daan: not necessarily needed for GA. Something like excessive failovers (a failover storm) or high memory usage would be nice, but an advisory first is fine, with examples reviewed later. He does not want to push alerts onto people.
  - Alert on symptoms, not causes: if Valkey starts failing, the application should alert. Long term the operator alerts may be enough without alerting on the clusters themselves.
  - Joe: that is the idea, alert on metrics emitted by the operator and on status conditions on the resources. Status should also be output as metrics (Daan believes he implemented this already).
- Scope split (Deepak and Daan)
  - Operator alerts cover operator errors and reconcile times (for example P99), not the state of the Valkey resources.
  - A cluster stuck in provisioning is a valkey-resources chart concern. The resources chart deploys the cluster and would carry alerts produced by the cluster. The operator chart carries only operator metrics.
- Chaos and performance testing
  - Joe wants as much perf testing as possible. Chaos Mesh was suggested to him as a tool for benchmarking the different failure conditions.
  - Joe hopes to spend more time on this in December, trying to break things and causing failover storms to see how the operator handles them.
- Action: Daan to post his thoughts in Slack first (audit trail, feedback), then turn them into a GitHub issue. Low on his list.
#### Adoption and awareness
 
- Ishan spoke with Roberto, who met someone from the EKS team offering to help with the operator and the Helm chart. No update yet. The EKS team did not know the project existed. Ishan: only people who make it to this call know the state of the project.
- At ValkeyConf only a small number of attendees said they run Valkey on Kubernetes (Joe: countable on one hand).
  - Kyle (his guess): the number who want to use it is much higher than the number using it today, because the work here is not yet active. Bjorn: many are waiting for 1.0.
  - Joe: the ValkeyConf room was roughly 50/50 service providers and users. A Valkey focused talk at KubeCon would likely get many more hands raised. What people need is a good way of doing it.

### Tech call 2026-10-01 (14:00 UTC)

#### Valkey Operator: 1.0 roadmap (Joe)

- 1.0 GA will not land for ValkeyConf due to capacity; it has been pushed back.
- Provisional timeline (not set in stone, revisit in ~2 weeks):
  * Until 1st December: normal feature development continues.
  * 1st December: feature freeze and RC1. No PRs adding new functionality; iterate on RCs and bug fixes only.
  * GA target: second week of January 2027 (loose, could move to the 18th).
- GA blockers are tracked in the Valkey Operator 1.0 project, filtered by the `GA` label = blocker:
  * Bug fixes and data safety (never lose acknowledged writes).
  * Move `spec.users` to `spec.acl.users`.
  * Production readiness documentation for the default user (part of the ACL strategy epic).
  * Promote the CRD from alpha to beta. CRD linting (#476) assigned to Ishan, since any breaking API changes must happen now.
  * Documentation on moving to 1.0 / migrating from alpha to beta.
  * Versioning policy: supported Valkey and Kubernetes versions.
- `ValkeyNode` stays on alpha: it is an internal CRD that users should not manage directly, and it will keep changing as `Valkey`, `ValkeySentinel` and `ValkeyCell` are added.
- Merge if ready, but not blocking 1.0:
  * TLS beyond the basic scenarios (e.g. split TLS), unmanaged ACL users (e.g. from Vault).
  * Client refactoring (Joe, in draft), automatic failback to restore the desired scheduling topology, live config enhancements so adding a live config does not roll all pods, observability.
  * Example network policies, CI fix for the minimum Kubernetes version.
- valkey-resources values API: scoping work starts after RC1 (1st December), with issues created for contributors.

#### Valkey version support

- Operator supports Valkey 9.0+ only, because atomic slot migration (ASM) is the only slot migration method implemented.
- Supporting pre-9.0 (legacy slot migration) is open to contributions but not planned.
- TLS certificate live reload (Valkey 9.1) is handled via the existing version gating logic.

#### Modules

- Valkey Search disables ASM (secondary indexes must be updated while keys move). Bloom, LDAP and JSON work per key and should be fine. Legacy or custom modules may also block ASM.
- Decision:
  * Valkey 9.0 with ASM is a hard requirement for the operator.
  * Keep the module workaround docs, heavily caveated, and document the ASM incompatibility as a known limitation.
  * First-class module support comes after 1.0, prioritised by user demand. Leaving it open may also draw contributions from the AWS/Google folks working on Search.
- Kyle to confirm the exact mechanism by which modules block ASM.

#### Config handling: per-node ConfigMaps vs init container

- Today one shared ConfigMap is used across all nodes. A version-gated config can get reloaded into a Valkey version that does not support it. Same issue on downgrade (Bjorn).
- Options discussed:
  * Per-node ConfigMap tied to the node's Valkey image.
  * Init container that detects the Valkey version and strips unsupported configs (also a future-proof shim so the cluster can self-heal without the operator).
- Decision: first address the underlying problem of config handling on version mismatch/rollback, then decide on the implementation.
- Known limitation for 1.0: an invalid config (typo, non-existent key) leaves pods in CrashLoopBackOff. Users should test configs in non-production first. Pre-flight validation could come in 1.1/1.2.
  * A new config info command in Valkey core could help here; Kyle to check whether it is in 9.2.

#### Testing and security

- CVE/vulnerability work: Ishan has capacity in October and will start now rather than after 1st December (limited availability in November).
- Testing during the freeze:
  * Automated, agent-driven testing that repeatedly spins up kind/local/cloud test clusters, reusing Bjorn's chaos testing.
  * Joe to share the agent setup he uses for operator PR reviews; Ishan is building a Helm PR-review agent that spins up kind clusters.
- Large-scale testing:
  * Roberto to request AWS hardware (EKS, bare-metal class instances) for functional testing first, performance later; also ask Google for GKE access.
  * Goal: a large EKS cluster running many Valkey clusters with spot and chaos testing, to check how many large clusters the operator can manage without being OOM-killed. Run per minor release.

#### RCs and release timing

- Roberto suggested pushing GA to announce at FOSDEM (end of January, Brussels) for LF marketing support.
- Kyle: think in RCs, not GA. Keep cutting RCs and make GA a retag of the final RC, rather than holding releases to hit an event.
- Concern about holiday testing capacity: many orgs have production code freezes (e.g. 24 Nov to 4 Jan), so RC testing will mostly be in non-prod environments. RCs are not for production.
- Number of RCs: as many as needed.
- KubeCon EU (Barcelona, March) is too late for the launch, but a good opportunity for an operator talk.
- Joe and Bjorn will present a condensed roadmap at their ValkeyConf talk on Monday.

#### valkey-helm

- Silvio (via chat):
  * #234 introduced a regression on standalone; issue is open and Silvio is fixing it.
  * #235 is ready to merge.
  * Breaking changes before GA will be posted in the channel for feedback: align values naming (Deployment vs StatefulSet/Sentinel use different storage keys) and add missing storage persistence options. Last chance for breaking changes.
- Release plan:
  * RC to be cut by Ishan and Silvio today or over the weekend; Kyle to share it at ValkeyConf.
  * GA (standalone + Sentinel) by mid-October, start of November at the latest.
- Documentation:
  * The current page (https://valkey.io/valkey-helm/) only covers installation, not each `values.yaml` option.
  * Open an issue in valkey-doc for a Helm documentation topic and agree on a minimum viable version. Docs define the public API under semver.
  * North star examples: prometheus-community/helm-charts and the Argo CD charts.
  * Launch with a blog post (point in time) plus evergreen documentation.
- Chart rollout:
  * valkey-helm (standalone/Sentinel) first.
  * Operator Helm chart RC/GA alongside the operator RC/GA.
  * valkey-resources work ramps up after the operator RC, aiming to follow 3 to 4 weeks later.
- Versioning: the three charts are versioned independently.
  * valkey-helm minor versions track Valkey releases (e.g. Valkey 9.2 → chart v1.1). A breaking chart change bumps the major version regardless of Valkey's version, with a compatibility matrix published.
  * Operator Helm chart tracks the operator version.
  * Kyle agreed, as long as chart majors are not tied to Valkey majors.

#### ValkeyConf / Contributor Summit

- Contributor Summit (Tuesday) will be livestreamed; Roberto to share the link.
- Add Helm and Operator topics to the unconference thread on the Valkey Slack (e.g. ~15 min for Helm, ~15 to 20 min for the Operator). Ishan to join remotely.
- Next week's call overlaps with ValkeyConf: run it as office hours with whoever is available (Ishan, Silvio, Deepak), or skip.


### Tech call 2026-09-24 (14:00 UTC)

- Valkey Helm: Sentinel support
  - The Sentinel PR was tested by Silvio, then reviewed and merged during the call
    - Large change: roughly 3,000 lines, about 1,000 of them unit tests, plus README, values and schema changes. It was AI-assisted
    - Concern raised about reviewing very large AI-generated PRs, and whether a single feature like this should be split into individual PRs or GitHub stacked PRs
    - Silvio will mark Sentinel as experimental in the README so people know it is meant for testing
  - Design: two StatefulSets, one for replicated Valkey and one for Sentinel (Joe's suggestion)
    - The Sentinel count stays independent of the number of Valkey replicas, avoiding one Sentinel sidecar per pod on large deployments
    - Use an odd number of Sentinels for quorum, 3 or 5
  - Follow-up: test Sentinel end to end and remove leftover values that are no longer used
- Valkey Helm: [#231](https://github.com/valkey-io/valkey-helm/pull/231) (align the operator ServiceMonitor with secure metrics)
  - Dan has addressed Joe's nitpicks and it is ready to merge
  - Dan asked specifically for Joe's review. Joe had not seen it as notifications are not set up for the valkey-helm repo, and will take a look
  - Ishan will re-test over the weekend
- Kubernetes version support for the Helm chart (open issue)
  - Ishan looked at how the Strimzi chart documents which Kubernetes versions its operator is tested against
  - Silvio:
    - Fine to add a chart check that blocks unsupported versions, but keep the hard cutoff and the documented support separate
    - Enforce 1.28 as the minimum only because Sentinel needs pod index and there is no workaround. Do not raise the cutoff unless a feature requires it
    - Document 1.31 and above as supported. For issues on older versions the answer is to upgrade and retest
  - Kyle: align with the cloud providers' end-of-life and extended-support windows (EKS, GKE, AKS) and do not support versions upstream has already retired
  - Testing today: Ishan tests on 1.35 and 1.36 (1.37 in a week or two). Joe tests mostly on kind and has not yet exercised real cloud clusters, where differences such as persistent volumes would show up
  - Kyle and Bjorn: the support matrix and where it is tested must be clear at a glance
  - Bjorn: the upper bound also depends on the Kubernetes versions supported by kubebuilder and the libraries built into the operator. Ishan will research and add this to the issue
- Valkey Operator releases
  - valkey-resources chart 0.2 was released
  - Five operator PRs were merged since last week
  - v0.7 is targeted for this week (Joe will try tomorrow, otherwise early next week). It includes a TLS feature a user asked for that is already merged
  - v0.8 is planned for the week of 19 October, as ValkeyConf falls in between
  - [#442](https://github.com/valkey-io/valkey-operator/pull/442) is merged. [#427](https://github.com/valkey-io/valkey-operator/pull/427) (Bjorn) now has merge conflicts and needs a rebase
  - Bjorn would like to fix a problem introduced in this release cycle before tagging: chaos testing shows failures when scaling down replicas ([#452](https://github.com/valkey-io/valkey-operator/issues/452))
  - Joe has gone through the ready-for-review list and left comments, so most are back with their authors. Many recent PRs and issues are bug fixes, which is a good sign
  - Joe noticed 5 or 6 open issues about configuration and versioning. He wants to work out what they are collectively raising and whether a wider strategy is needed instead of fragmented issues
  - [#448](https://github.com/valkey-io/valkey-operator/issues/448) (Deepak): the ValkeyCluster persistence spec has no tests for its CEL validation rules. Labelled bug, not blocking the release. Contributors looking for work can filter on the bug label
- Valkey client management (Joe)
  - PR expected tomorrow. Not for 0.7, most likely 0.8
  - The codebase currently duplicates connection setup. The proposal is a shared pool so features borrow clients and connections that are already established
  - Builds on the `status.role` polling (every 5 seconds per instance). With pooled connections the interval could drop to around 2 seconds
  - Bjorn: the pool can also be used for health checks and pings. Memory impact needs to be measured with his smoke test, as buffers are allocated per shard
  - Kyle: Valkey 9.2 adds priority for administrative connections ([valkey#4005](https://github.com/valkey-io/valkey/pull/4005)). The operator's admin clients should use it to avoid connection exhaustion. This needs documentation rather than operator code changes, and is not a must-have as the operator does not support 9.2 yet
  - Joe: in Kubernetes the prioritisation is by IP, and pod IPs come from one shared pool, so this needs thought. Sidecars connect over localhost, so prioritising 127.0.0.1 could keep metrics scraping working when Valkey is overloaded
  - Deepak: other databases use a separate port for admin and control plane connections. Kyle: discussed many times in Valkey core, with several partial efforts (including an HTTP admin interface). This may be the first step towards separating concerns
- ACL roles and ACL design (Joe raised a discussion, screen shared)
  - Valkey 9.2 adds ACL roles: named sets of permissions assigned to users, similar to IAM roles. This is a server side feature and is transparent to clients
  - Proposal 1: group ACL configuration under `spec.acl` (`spec.acl.users`, `spec.acl.roles`), with users referencing roles
    - Moving `spec.users` is a breaking change. Deprecate the old field and support both for a brief period
    - This should be done first, ideally before 1.0. Everything after it is additive
    - It unblocks [#413](https://github.com/valkey-io/valkey-operator/issues/413) (ACLs managed by an external system, for example Vault using ACL SETUSER and DELUSER), which an external contributor wants to implement
  - Proposal 2: a separate, lightweight ACL CRD (for example "Team A") that many Valkey resources (ValkeyCluster, Valkey, ValkeySentinel) can reference, so users and roles are defined once instead of copied across clusters
    - The controller only builds a Secret or ConfigMap holding the ACL file, and consumers mount it. Comparable to the Prometheus Operator ServiceMonitor and PodMonitor CRDs, which are configuration only and deploy no workloads
    - Ishan supports it: one place for admins to manage and fewer chances for typos
    - Deepak asked whether this justifies a controller compared with other ideas, such as a cluster class that groups several Valkey clusters. Joe: it is lightweight and not a high priority now. The aim is to share the vision, agree on the design and leave it in the backlog. Priority for 1.0 is feature readiness
  - Role updates: Kyle read the core PR, which states there is no propagation cost, so updating a role appears to apply to all users with that role automatically. He will verify. The operator still regenerates the ACL file and loads it when it changes
  - An external contributor added an ACL digest command to Valkey (already merged for 9.2). The operator can use it to compare the live ACL hash with the desired one, replacing the current workaround of a disabled user whose password is the hash
  - Deepak asked whether older clients such as Jedis and Lettuce are affected. The shared understanding is no, since it is transparent to clients. Only the operator's own Go client needs updating if it calls new role commands. Kyle will double check
- Noisy neighbours and multi-tenancy
  - Ishan asked whether core is considering per-database resource requests and limits
  - Kyle: discussed a lot and very hard to solve without dedicated resources. Incremental steps (numbered databases, ACL roles, ACLs per database) set the groundwork, but it is not on the roadmap
  - Ishan: named databases, rather than numbered ones, matter more to admins right now. To discuss on the next call
- Operator 1.0 planning
  - Operator GA is still on the horizon of Q1 2027 while Valkey ships a release roughly every 6 months. Kyle: no need to chase the latest Valkey release, just define what the operator supports and when
  - Ishan: agree the feature set for 1.0 rather than a release date
  - Joe: current work is mostly bug fixes and stability, plus forward-looking design decisions such as the ACL work. People should keep raising discussions and issues for new features
  - Feature freeze options, no decision yet:
    - Joe: freeze after the first week of January, then about 4 weeks of testing and documentation, releasing at the start of February
    - Kyle: freeze as early as 1 December, deferring to the maintainers on how much testing time is needed
    - The holiday season (Diwali, Black Friday, Christmas) will reduce availability
  - Joe will revisit the 1.0 roadmap board (not formally created yet), ideally before the operator is presented at ValkeyConf
- Community and process
  - The weekly agenda will keep being posted in the Valkey K8s Operator Slack channel
  - Deepak has been selected for GopherCon India (Hyderabad, late November).
  - No new contributors joined the call. Sagar is organising an MLH hackathon next month that could bring in Valkey contributors, and will share it in the contributors channel


### Tech call 2026-09-17 (14:00 UTC)

- Meeting notes for 2026-09-10 are missing (recording/transcript not available). Bjorn will add his notes to the wiki.
- If Ishan, Joe and Kyle are all out of office at the same time, we need a fourth person to take meeting notes.

#### Meeting agenda
- Ishan built an agent that generates the agenda: merged PRs, open PRs, open issues and discussions from the last 7 days for both the operator and Helm repos.
- Feedback: useful for catching up, but keep it high level (notable changes in the last week, what is blocking people) so there is room for discussion points.
- Kyle suggested a label on GitHub to mark PRs/issues that need discussion (similar to how the TSC handles major decisions) and generate the agenda from that, rather than walking every PR.
- If there are no agenda items, we can fall back to going through open PRs.
- Ishan will post the agenda in the Slack channel 1-2 hours before the call.

#### Valkey Operator

##### Merged / in progress
- Bjorn added the Go profiler (pprof) to the operator for debugging. It should be documented as a debug-only option, since it can expose sensitive data.
- Bjorn lowered the valkey-go client read/write buffer sizes. The defaults are sized for data plane use; the operator only needs control plane traffic. Can be lowered further if needed.
- Joe: clients are currently created on every reconcile loop. Plan is a client registry/provider so connections are reused, which should further reduce memory. Joe aims to pick this up in the next couple of weeks. Buffer tuning remains important since clients will be long-lived.
- Joe's PR improving primary role tracking in status is merged. Lag is reduced from up to ~1 min to ~5s (configurable down to ~2s), and primary pod labeling uses the same logic. This is groundwork for shard-level PodDisruptionBudgets (one node per shard, and only one primary disrupted at a time across the cluster).
  * Longer term, it would help if Valkey published topology/failover events (similar to Sentinel) that the operator could subscribe to. There is an issue in the Valkey backlog for this.

##### Client library (valkey-go vs Glide)
- Deepak found a global lock in valkey-go node selection that can block writes during heavy failovers, and could not find a support channel for valkey-go.
- Glide brings in a large binary and has its own memory concerns; the Glide Go client may not be actively maintained.
- Consensus: stay on valkey-go for now; moving to Glide is not a priority.
- Kyle will open a communication channel between this group and the client maintainers.

##### Open PRs
- Config version gating script (Bjorn): extracts configs from the Valkey repo and the version each was introduced in, replacing the manual list. Approved but not urgent. Dan's alternative (issue 430) is to validate config against a running Valkey instance. Still open for discussion.
- Fix for pods stuck in CrashLoopBackOff: after a bad config is reverted, the operator deletes the broken pod so the StatefulSet recreates it.
- Standalone `Valkey` CRD types (Deepak): types first so the controller can be built on them; `ValkeySentinel` type and controller to follow. The CRD will also be used for `ValkeyCell` in the future.
- ACL e2e scan: scans the codebase for commands the operator executes and verifies the operator ACL permits them.
- Standalone `ValkeyNode` PR (external): `ValkeyNode` is meant to be an internal CR, users should not run it directly. Joe will review the underlying use case; the new `Valkey` CRD may cover it.
- Custom service account on cluster pods: adds flexibility for the service account name.
- mTLS certificate-based ACL authentication: continuation of the TLS work. Structure matches the design; Bjorn left some comments.
- Draft PRs with no activity for 2+ weeks:
  * Chaos testing (Bjorn): needs a rebase.
  * Parallel e2e (Bjorn): parallelizes on GitHub runners (more CI CPU, no local speedup). Sandeep suggested parallel runs within the suite instead.

##### Open issues
- Standalone node never starts because of a missing secret: the operator does not support standalone yet; a single shard with zero replicas is the current workaround.
- https://github.com/valkey-io/valkey-operator/issues/434 Configurable cluster-node-timeout: Joe and Bjorn approved, Deepak to go ahead with implementation.
- Deepak will follow up on his PR that has been open for a couple of weeks.
- Deepak raised that `ValkeyCluster` names are not length-limited, so child resources with added prefixes/suffixes can be rejected by Kubernetes. Also, `ValkeyCluster` lacks unit tests for persistence in the types. Deepak to raise issues for both.

##### Valkey version defaults
- The valkey-resources chart uses the operator's default image (9.0.0). Ishan's PR bumps it to 9.1.1; 9.1.2 is out.
- 9.2 RC was released today. 9.2 also introduces ACL roles, which we could support.
- At minimum, the default should be the current patch version (security baseline), ideally automated.
- Kyle: once GA, the TSC will likely expect lockstep support (test on RCs, adopt new minors within a defined time). We need to define our SLA for supporting the latest minor.
- Decision: park this until after GA. Focus is on getting the operator to GA first.
- The Valkey release process already opens automated PRs (containers, packages); we can piggyback on that. Ishan to look at the valkey-container repo and report back next week.
- Helm chart version bumps are currently manual (Ishan raises, Silvio merges); can be automated.

##### Replication compression config (Valkey 9.2)
- https://github.com/valkey-io/valkey/pull/3853 adds `repl-compression` with `no` / `yes` / `lz4`. `yes` maps to LZ4 today and may change across versions (e.g. ZSTD later), which can change CPU usage significantly.
- Kyle raised whether the operator should be opinionated here.
- Consensus: no action. Users can set it through `spec.config` directly. The operator only abstracts config where it improves UX (e.g. TLS). Users should pin an explicit algorithm and read the release notes.
- Keep an eye on it if similar config changes start causing issues for operator users.
- Operator API convention: prefer enums over booleans (e.g. `disabled` instead of `enabled: false`) to allow future modes.

#### Valkey Helm Chart
- Sentinel PR (~3k lines) is under review by Silvio. It requires Pod Index (K8s 1.28+) to generate hostnames.
- K8s 1.28 has been EOL since Oct 2024 and extended support has also ended. Agreed to drop support for K8s < 1.28.
- Rule going forward: support a K8s version only if it is still supported by upstream or offered under extended support by a major cloud provider.
- We need to document the support matrix of chart version, K8s version and Valkey version.
- Silvio found an issue with release changelogs: an operator release includes Helm changes (and vice versa) since it collects everything since the last release. Needs filtering by tag per chart. Ishan to help next week.

#### GA timelines
- Valkey Operator: Q1 2027 (best case start, worst case end of quarter). Operator Helm chart GA alongside, valkey-resources chart after.
- Valkey Helm (standalone + Sentinel): once the Sentinel PR is merged, the chart moves to v1 RC.

#### Other
- Ishan previewed his KCD talk (how the project is run across companies, the three-chart split, why the operator was needed). Deepak will join him at the booth.
- Deepak to be added as an operator maintainer; Joe to formalise.
- Kyle to check why Ishan is not yet in the valkey-io GitHub org.
- Wiki editing stays limited to maintainers. Anyone else can add topics by replying to the agenda message in Slack.

### Tech call 2026-09-10 (14:00 UTC)

The recording of this meeting failed, so here are some notes from this call:

- Operator
  * `cluster-node-timeout` not configurable (Deepak)
     - Short discussion and group agreed that it should be configurable.
     - Deepak will create an issue for a wider audience for more input.
  * Discussions on which Valkey version the operator should provide.
     - Gist of discussions: latest patch release
- Helm
  * Valkey Sentinel PR needs more eyes on
    - Review https://github.com/valkey-io/valkey-helm/pull/234
  * Mads and Qing will help out trying valkey-resources and report any issue.

### Tech call 2026-09-03 (14:00 UTC)

- Operator v0.6.0 released on Tuesday (thanks Bjorn)
  * Around 15 PRs, mainly TLS certificate changes and ACL changes (validating commands in allowed settings)
  * Metrics exporter upgraded to a newer version
  * Upgrading will trigger a rolling restart of pods due to these changes
  * Next release will support changing the Valkey version
  * Daan has rolled v0.6.0 out to 6 Kubernetes clusters
  * Review backlog on the operator is still large, reviews welcome
- valkey-helm
  * Emergency release to pick up the Valkey 9.1.2 security fixes for the standalone chart
  * Large backlog of open PRs. Closing stale PRs previously drew pushback from contributors who don't attend this call
- Docker Hardened Images (DHI)
  * Docker builds and publishes a DHI for the operator and a DHI Helm chart. This is done by Docker, not by us
  * Operator DHI currently shows 4 high and 1 low CVE, and details are enterprise only
  * Ishan raised a request for maintainer visibility in the Docker Captains channel, will follow up on the Captains call
  * Kyle: Percona has an unreleased operator image scanned with Docker Scout that should surface the same CVEs without a paywall. Kyle to check
- Default Valkey version in `valkey-resources`
  * Currently defaults to 9.0.0 via the operator CRD default
  * Agreed approach: pin the latest supported Valkey version in the chart default values, bump it with each release, and call it out in release notes. Users can override the image
  * Publish a compatibility matrix in the docs (chart version, default Valkey version, supported Valkey versions, supported Kubernetes versions), similar to Strimzi
  * Supported Valkey versions: 9.0, 9.1.x, and 9.2 once released
  * Related issue proposes an operator binary flag to report the default Valkey version
  * Image catalog CRD (CloudNativePG style) to decouple operator and Valkey versions is premature. Open a long term issue
- Why 9.0+ only
  * The operator relies on a config for failover on shutdown that does not exist before 9.0, so older versions crash
- Atomic slot migration and modules
  * Some modules (e.g. search) disable atomic slot migration when active. The operator does not handle this today
  * We need to document that the operator is not compatible with valkey-bundle until search supports atomic slot migration
  * Kyle: core is roughly 50x more used than the bundle, and much bundle usage is automated testing. Prioritising core remains the right call
  * Kyle to share the relevant issue links
- Documentation on valkey.io
  * Sub-project docs are not published on the website until RC stage, to avoid users assuming GA
  * Process: open an issue/PR on valkey-doc and tag Kyle, his documentation writers will help format
  * Create the issue now, publish at RC
  * Auto-generated CRD reference can be integrated into the valkey-doc topic page via a GitHub Action
- valkey-helm Sentinel PR
  * Long running, and AI-generated changes have added noise
  * Silvio proposes merging it as **experimental** once he confirms clear text passwords are no longer written everywhere (a no-go otherwise)
  * Known rough edge: does not work with GitLab, which requires the default user, while the chart uses a dedicated Sentinel user by default
- Release channels for valkey-helm
  * Silvio proposed separate early and stable release trains so features like Sentinel can be tested earlier
  * RC releases must go to a separate channel, otherwise tools like Renovate will pick them up as regular upgrades. The release script needs to detect RCs
  * Everything is pre-1.0 today. Revisit after 1.0, likely October
- Supporting new Valkey versions in the operator
  * The operator will trail Valkey GA: after an engine GA, release an operator RC with support for the new version, let it bake for 2 to 3 weeks, then release GA
  * Reason: features have been pulled between the final engine RC and GA, and the project has limited capacity for emergency fixes
  * Keep tracking core development (e.g. config changes) so work can start early
  * Kyle will share this sequencing with the core team
- Core meeting cross-attendance
  * Not required every week. Watch the core agenda for operator-impacting items, attend as needed, and read the notes
- Meeting agenda
  * Agreed to use the GitHub wiki for agenda items, with a cutoff before the call (e.g. 12 to 24 hours) so items are not added last minute
- Config enum values and downgrades (Bjorn)
  * Found while reviewing Sandeep's config version gating PR
  * If a user upgrades Valkey, sets a new enum value, then downgrades, the operator pushes a value the older version does not understand and Valkey crashes on startup
  * The operator already strips configs unknown to a version, but enum values add another layer
  * Options: maintain a map of enum values per version, or push core to add "since" metadata for configs (there is an open core issue to move config definitions to JSON)
  * At minimum, document the downgrade risk
  * Kyle to review the issue and raise it with core
- Passwords in clear text (Silvio)
  * Replicas and Sentinel need plaintext shared secrets, which today end up in the config file
  * Asked whether Valkey could read these from environment variables or files
  * Kyle: configs can be passed as server process arguments. Open question whether Valkey sanitizes them from the process command line. Silvio to check
  * Kyle to raise the request with core
  * Sandeep: some organisations do not allow secrets (even hashes) in Kubernetes Secrets and want to load from Vault directly, e.g. via a customisable init container. Other operators (Cassandra, Postgres) document Vault integration
  * Daan: native secret provider integrations risk scope creep and are premature before GA. Create an issue to track
- TLS, networking, and external access (Daan)
  * TLS and networking API redesign is basically done
  * External access is on the back burner. Needs a decision between one Service per shard and one Service per Valkey node, with issues favouring each. Still part of the API redesign needed before GA
  * Daan is aiming for GA before the start of next year
- mTLS
  * Daan has approval to move a region to production with the operator, and mTLS is a prerequisite
  * Sandeep's mTLS PR is ready, needs a rebase on Daan's changes, expected by Monday
- Automated operator testing
  * Daan started running an external, fuzzing-style tool that analyses the CRDs and injects faulty inputs. One bug found already


### Tech call 2026-08-27 (14:00 UTC)
 
Attendees: Ishan Jain, Kyle Davis, Joe Heyburn, Bjorn Svensson, Deepak Punjabi, Silvio Gissi, Martin Konrad, Shashikanth
 
- Chairing
  * Joe is on PTO for the next two weeks and Ishan may be travelling.
  * Kyle agreed to chair if given some notice, with Bjorn as the fallback. We will not cancel a week's call for lack of a chair.
- valkey-helm
  * Sentinel PR has been reworked for security. The original approach injected all passwords into the Valkey pod. Only the password that is actually needed now goes into the configuration, everything else is hashed.
  * Silvio still needs a final check on passwords. The Sentinel password may be injected twice. Also confirming that any plaintext password lands on a RAM-backed file rather than disk.
  * Sentinel has been tested successfully by Silvio and by another community member.
  * The earlier bug where every pod identified itself as the primary is resolved. Root cause looked like pods not being able to talk to each other in one test setup, so replication never connected. Discussed whether the operator could detect a replica count mismatch and act on it, which is not possible on a static Kubernetes deployment.
  * Plan agreed: ship Sentinel as experimental in a new minor version first, collect feedback for a couple of weeks, then cut 1.0.
  * We need a list of cleanups before 1.0. Anything that grew organically in the chart and that we do not want long term must be fixed now, since 1.0 is the last chance for breaking changes.
  * Kyle noted that 1.0 under SemVer means we do not change the documented API. It does not mean zero bugs in production, and we are unlikely to get anyone running at scale on a pre-1.0 chart. Recommendation is to define a testing plan, execute it, go GA quickly, and fix bugs as they surface.
  * We do not have a testing plan for valkey-helm today. One is needed, with specific coverage for Sentinel. Kyle will assign QA resources once the plan exists.
  * Target: valkey-helm 1.0 GA by ValkeyConf in October. Kyle will communicate this to the ValkeyConf organisers.
  * Chart scope reminder, since the 1.0 version question came up:
    + `valkey-helm` deploys standalone, replication and Sentinel using standard Kubernetes resources. It will never support cluster mode. This is the chart going to 1.0.
    + `valkey-operator` chart deploys the operator and CRDs only.
    + `valkey-resources` deploys the operator-managed CRs (cluster mode today) and requires a running operator to reconcile them.
- Operator
  * Almost all PRs merged in the last week were bug fixes. Some work around ACLs. No strong theme beyond hardening existing features. Help reviewing open PRs and picking up issues is appreciated while Joe is away.
  * Joe has been reviewing Deepak's `Valkey` and `ValkeySentinel` CRD design. The structure is good, remaining work is ironing out assumptions about how Valkey nodes get provisioned given that these CRDs reuse the same resources.
  * Joe to raise an issue proposing that Valkey instances always come up with an init container, with the scripts fed in via a ConfigMap. That way the pod template does not change when we decide the init logic is or is not needed, only the scripts change. Adding or removing an init container conditionally would otherwise roll every pod. The same idea may apply to Valkey cluster nodes.
  * Bjorn has been working on making CI run significantly faster.
  * Joe planned to cut a release the following day (0.6 or 0.7), skipping any non-critical or narrowly scoped bug fixes.
  * Deepak received review comments on the Sentinel design. No major changes needed at this stage, the comments apply to later stages and will be folded in when the Sentinel controller is written. PR order: Valkey types (already raised), Valkey controller, Valkey replication, Valkey Sentinel types, Valkey Sentinel controller, then edge cases and bug fixes.
- Operator scale and limits
  * <https://github.com/valkey-io/valkey-operator/issues/407> chore: define default deployment scope and tune operator resource limits.
  * Bjorn has been installing many clusters and scaling them up and down to find the limit. The operator OOMs when creating large clusters with many shards, because it fetches all cluster node information and builds a slot map. The constraint is operator memory, not the number of keys.
  * We need to define the deployment scope we expect to support, know where we fail before 1.0, and document how users can raise the limits. Testing so far has been on kind, not on a real or cloud Kubernetes cluster.
  * The operator reconciles one cluster at a time on a single goroutine. There is effectively no limit on the number of clusters while everything is healthy. The concern is failure cases and failure detection time on large clusters. Parallel reconciliation may be needed later and will increase memory use further.
  * Deepak: operator startup time depends on the watches we set up and the number of objects being watched, for example 10k secrets backed by a decryption or vault service. We should expose reconcile time via the standard controller-runtime metrics, which already have a generic Grafana dashboard, as part of the metrics work.
  * Shashikanth joined and is evaluating cluster mode for a large scale use case. Roughly 1 billion QPS cumulative, with individual clusters in the 150M to 250M QPS range and values under 1KB. Current setup is a custom architecture with multiple Redis instances per node and custom replication, which is becoming a maintenance burden. Prior experience with another Redis operator at around 200 nodes was that reconciliation was too slow to recover from blips, leaving the cluster unstable.
  * Shashikanth will try the operator plus `valkey-resources` charts and report back a pre-prod matrix (cluster size, number of clusters, achieved throughput), with internal details obscured.
  * Kyle on the 1 billion RPS test: <https://valkey.io/blog/1-billion-rps/>. 2000 nodes is the largest tested. It was run on AWS without Kubernetes at roughly $28k per hour. Credits and resources can be obtained if we need them, though the AWS program is year based and we are three quarters through the year.
  * Largest production Valkey deployment Kyle has seen is around 800 TB, close to a petabyte, with surprisingly low throughput requirements.
- Testing and benchmarking plan
  * Do not benchmark prematurely. Spend the next month or two defining what we want to test and check whether anything in the pipeline before 1.0 would invalidate the results.
  * Scale is multi-dimensional. Proposed a 3x3 matrix of data size against throughput (small, medium, large on each axis), plus spot tests for super jumbo on each axis separately. The 800 TB class should not be in the matrix, but we should expect issues from that class and consider a scaled-down test that simulates the same limitations.
  * Any published benchmark must state the request and value size, not just the operation count. The 1 billion RPS number was based on roughly 8KB GET and SET.
  * We also want an operator-level answer for advocacy: how many clusters can one operator handle at a given CPU and memory limit, at a given shard count per cluster.
  * A metrics stack needs to be stood up alongside the tests to measure pressure on the operator.
  * Preference for participation from multiple organisations rather than a single vendor result.
  * Ishan will take up the testing work.
  * Martin's target is 70 to 100 Valkey clusters in production within the next year, with roughly 30 to 60 GB of disk, so on the smaller end.
- Security and vulnerabilities
  * <https://github.com/valkey-io/valkey-operator/issues/405> TLS is in scope for 1.0. Daan Vinken is taking care of it.
  * Ishan will start on the vulnerability side next week with a local Docker Scout report for the operator.
  * Joe: several people said last week that identifying known vulnerabilities is a prerequisite for production use. If the scan is quick, do it and fix the low-hanging fruit, but we will not meet every requirement at 1.0 and should iterate.
  * Kyle will connect Ishan with Roshan, who handles security and vulnerability reports for Valkey core, so the operator aligns with project-wide standards rather than inventing its own. The project's standard security reporting mechanism should already be available to us.
  * Two levels exist: what the project ships, and hardened distributions from vendors such as Chainguard and Docker with SBOMs. We should align with core and let the ecosystem handle the top tier.
  * Ishan will check whether Docker can help, given they now publish hardened Valkey containers.
- Configuration and naming, feedback to Valkey core
  * Kyle asked what guidance the operator group wants to give core on how configuration options are surfaced and named.
  * Joe: prefer enums over true/false in Valkey config. The operator already abstracts booleans into enabled/disabled style modes, because an API option usually ends up extending beyond two states. This is more declarative, and these configs can already be set through the config spec, which is a map of string to string.
  * Repeated configs such as `include` and `loadmodule` remain hard to adapt to the operator. There is no desire to keep supporting that pattern. Highly complex configs also tend to go untouched by users.
  * Naming: primary and replica are the preferred terms. Some surfacing in the API makes it hard to move away fully, but master and slave should not appear in the operator where avoidable. In 9.0 a number of deprecations were reversed, and the only ones kept were master/slave terminology, which signals the project direction.
  * Deepak has used `monitorName` instead of `masterName` in Sentinel, in line with Kubernetes moving away from master/slave and blacklist/whitelist terminology. The operator uses progressive language as a wrapper.
  * The Sentinel PR currently uses master and replica. Silvio and Ishan to check with the contributor and align it.
  * Ishan proposed inviting Madelyn or someone else from core to a future call and setting aside around half an hour for the configuration and nomenclature discussion, to keep core and the operator moving in the same direction.
- Documentation and user feedback
  * Martin installed the operator on two dev clusters. It works aside from minor issues.
  * The quick start guide needs a more comprehensive cluster CRD example. What is there today does not cover enough to run something beyond a throwaway test.
  * Bug found: a ValkeyCluster was defined with an ExternalSecret providing admin credentials. The ExternalSecret was initially broken so no secret was created. Once it was fixed and the secret appeared, the operator did not notice and did not continue creating the cluster. Joe confirmed this sounds like a bug and the operator should be resilient to it.
  * Martin to raise both as issues, with the bug made reproducible, and may attempt a fix himself. All issues are welcome, they are not clutter.
- Releases and timelines
  * The operator is not GA for ValkeyConf. Operator GA is targeted for Q1, around January.
  * valkey-helm is targeted to be GA for ValkeyConf.
  * October through December is difficult for scheduling. October is festival season in India, November and December are the UK and US holiday season.
  * Version support matrix: the operator currently supports Valkey 9.0, 9.1 and 9.1.1. An issue is open and being discussed. We should start on documentation for this and get it onto the website.

### Tech call 2026-08-20 (14:00 UTC)
- Repo status
  * Operator: 5 PRs merged this week, remaining open PRs targeted at the next release, so a release can go out next week
  * valkey-helm: 2 PRs approved and waiting on a final review from Joe before merge, plus 4 open PRs and a set of issues
  * Daan has raised PRs around the networking/gateway API refactor, still pending review
  * Deepak raised a design proposal for the new Valkey and ValkeySentinel CRDs, review async and leave comments on the discussion
- 1.0 GA target moved out of ValkeyConf
  * Joe proposed not aiming for 1.0 GA at ValkeyConf
    + Data safety and recovery of an unhealthy cluster back to healthy still need verification
    + Docs need work, including moving some of it onto valkey.io under the Valkey Docs project
    + Everyone is contributing on spare cycles, so keep working as-is, revisit towards the end of the year, and target early next year, by which point more CRs beyond ValkeyCluster may be ready
  * Daan played devil's advocate: scope is being pulled in by requiring multiple deployment types before GA
    + A deliberate 1.0 of ValkeyCluster production ready with data integrity, then build from there, would ship sooner and generate real-world mileage
    + 1.0 goals are not written down anywhere, so there is a risk of the goalpost moving indefinitely
    + Willing to help fill in the open items on the 1.0 project board
  * Joe: the commitment is that 1.0 covers ValkeyCluster, plus any other CR that happens to be ready by then. The blocker is confidence and testing, not Sentinel
  * Bjorn: it would help GA credibility to be able to point at an org running it for a sustained period
  * Daan currently runs it in two non-production clusters and one production cluster
    + A few thousand WebSocket clients tracked in Valkey, roughly 1k ops/sec, 3 shards, on-prem, no persistent storage
    + Also a Valkey-backed Atlantis instance with near-zero traffic
    + People are reasonably vigilant about moving more critical workloads before the project calls itself production ready, which is a bit of a circular problem
  * Yannick introduced himself: evaluating the operator for a fairly large setup at a financial institution in Germany, wants to feed learnings and fixes back upstream, targeting running it within the next quarter
- Support matrix (Kyle's issue)
  * Bjorn: needed before GA as a baseline, otherwise it becomes a constant question. Not a blocker for the ValkeyConf talk
  * Deepak: required at 1.0, not before
  * Joe: not against it, it comes down to who has time to produce it
    + Suggest labelling the issue Help Wanted, and it may end up folded into the user guide / docs work
- Security scanning and CVEs
  * Ishan: compliance-heavy orgs cannot take medium, high or critical CVEs into production, lows can sometimes be waived, so a CVE story is needed for adoption regardless of version number
  * Bjorn: concrete first step is enabling the scanning features in GitHub and getting the dependency upgrade routine running now
  * Deepak: code churn stays high until 1.0, so new CVEs will keep landing, and maintainer bandwidth is already tight
    + Better to do the security pass as part of the run-up to 1.0 rather than now
    + Flipkart will start onboarding production use cases around October or November regardless of the operator's 1.0 status
  * Daan: separate from CVEs, GitHub code scanning (GitHub Advanced Security) is not enabled on the operator and gives good results elsewhere
    + Example: [runatlantis/atlantis#6312](https://github.com/runatlantis/atlantis/pull/6312#issuecomment-4078264588)
    + Worth aligning with how Valkey core does it and introducing the same on our repos
  * Joe: happy to add the scans. For this and any other needed work item, raise an issue with the Help Wanted label so someone can pick it up
  * Action: Ishan to run a scan locally first, bring the report back, check with Kyle how Valkey core handles this, and present next week
- Roadmap review (pulled up from the May meeting notes)
  * Live config changes: done. Additional support: scrapped. Enhanced topology spread: done
  * Enhanced TLS: ship whatever state it is in at the time
  * Metrics and observability: broadly there, but missing a guide on what to monitor once deployed, which signals matter, and how to tell when a cluster is stuck in reconciliation
  * Hardening is a large item not represented on the board
  * General agreement the project board does not map the remaining work accurately, and the outstanding items do not fit into four to six weeks on spare cycles
- Sentinel
  * Deepak's design discussion is long, review it async and leave comments. He is writing code alongside the discussion so momentum is not lost
  * valkey-helm has a long-running Sentinel support issue
  * StatefulSet separation for Sentinel and Valkey has been tested by Silvio and Quinn (Quinn could not join)
  * Silvio ran the new Sentinel PR and saw no issues, will help troubleshoot the problems Quinn hit so users do not run into the same thing
  * Silvio is currently going through the Sentinel probes issue, internal probes are not quite working
- Chaos testing and failover verification
  * Bjorn rebased the chaos testing PR [#203](https://github.com/valkey-io/valkey-operator/pull/203) and is working through the bot findings, hoping to merge it as a base for these tests
    + Finds the bots genuinely useful even though they add noise
  * Erkan tested in Docker with one shard, one primary, two replicas, and killed the primary
    + Valkey itself could not promote with no primary left, and the operator stepped in and elected a replica
    + Behaves as documented for the no-persistent-storage case
  * Daan's earlier load test used valkey-benchmark with get/set at a few thousand ops/sec, then killed a primary by shutting down the VM gracefully, producing roughly 20ms of client-side errors
    + Not operator specific, since that path is Valkey's own failover
  * Agreed the more valuable thing is real fault injection, for example killing the network interface rather than shutting a VM down gracefully, which is not comparable to a VM dying
  * Daan will open an issue asking for proper chaos testing so people can contribute the data they already have
    + Will link a paper on out-of-the-box fault injection for operators (fuzzing-style, already applied to CloudNativePG): [ACM DL](https://dl.acm.org/doi/epdf/10.1145/3600006.3613161)
  * Bjorn: this data is needed before GA so we know which scenarios we handle correctly
  * A user should never be exposed to a stuck reconciliation; if the operator is stuck reconciling, that is a bug
- Benchmark follow-up (Daan, posted in chat)
  * Re-ran with multi-threaded benchmark clients (`--threads`) and higher concurrency, since the previous single-threaded numbers were measuring the client's ceiling rather than the server
  * At moderate concurrency (4-8 threads) the gap versus Redis OSS on VMs is 5-7%, much narrower than the 15-20% reported earlier
  * At 16 threads with a 4-CPU client, the VM-based Redis pulls ahead significantly, roughly 2.2M vs 780k req/s
    + Likely the CNI overlay (Cilium IPSec + VXLAN) stacking encapsulation and encryption on top of application-level TLS, but that needs verifying
  * Caveat: mostly SET only, so far from representative. Failovers observed were unremarkable
- Image registry
  * Question raised on whether to publish to GHCR in addition to Docker Hub, given Docker Hub rate limits under frequent pulls in a cluster
  * Noted that in practice most orgs mirror or pull through their own registry anyway, so rate limits are less of an issue
  * valkey-container already publishes to both GHCR and Docker Hub, so we should do the same
  * Action: Ishan to raise an issue and update the operator publish workflows
- valkey-helm issue triage
  * Split primary and replica into two StatefulSets: previously decided against
    + Silvio wrote the replication part and will take another look, since ValkeyCluster does it for both
  * Namespace override: already merged, issue is stale and can be closed
  * Related issues: [valkey-operator#375](https://github.com/valkey-io/valkey-operator/issues/375), [valkey-helm#178](https://github.com/valkey-io/valkey-helm/issues/178)
- valkey-resources spec size
  * Question: should we start splitting or abstracting the spec instead of dumping it into the values file?
  * Daan: not the right focus at this maturity
    + The spec is still expected to change before a stable version, so build abstractions after GA once we see people hitting real pain with large values files
  * Joe raised a future direction: multiple Valkey clusters often need the same users
    + Rather than copy-pasting users across manifests, define users once and reference them from the cluster spec via a users ref
    + Worth capturing as an issue rather than acting now
  * Agreed to leave the spec as-is and revisit once more use cases are visible
- Networking API refactor
  * Daan is blocked on his own time, not on design
  * Reviews on the open PRs would be appreciated so TLS can be used on the operator in live clusters
  * He is on PTO until Wednesday, no rush
 

### Tech call 2026-08-13 (15:00 UTC)

- Operator v0.5 released this week
  * Deploys the remaining scheduling API pieces for zone spreading, needed for production use
- Valkey Helm 0.11.0 released last Friday
- valkey-resources chart still at 0.1.3
  * Should still work with the new operator, but not yet confirmed
- Compatibility matrix discussion (Operator/Helm chart versions vs supported Valkey engine versions)
  * Examples shared: [[Strimzi](https://strimzi.io/downloads/)](https://strimzi.io/downloads/), [[containerd](https://containerd.io/releases/#current-state-of-containerd-releases)](https://containerd.io/releases/#current-state-of-containerd-releases)
  * Currently supporting Valkey 9.0, 9.1, 9.1.1 only (atomic slot migration only implemented from v9)
  * Should also track Kubernetes version compatibility as a separate matrix dimension
  * Open question deferred: long-term policy on whether older Operator major versions keep getting new engine-version support, or whether that only happens via new major versions
    + Leaning towards mirroring whatever the Valkey engine project itself supports for EOL purposes
    + Revisit after GA, at ValkeyConf
  * Action: raise a GitHub discussion on the Operator compatibility matrix, target having it in place around Operator v0.6, ahead of ValkeyConf
  * valkey-resources default image version stays at 9.0.0 unless overridden in values
- Sentinel PR [[#234](https://github.com/valkey-io/valkey-helm/pull/234)](https://github.com/valkey-io/valkey-helm/pull/234) / HAProxy PR #235
  * Ishan has load and pod-kill tested #234, wants a second reviewer with more Sentinel experience
  * Joe flagged #234 currently runs Sentinel as a sidecar
    + Problematic at scale: forces a fixed minimum replica count just to hit Sentinel quorum, high egress cost
    + Will leave feedback on the PR
  * HAProxy (#235) is optional opt-in, lets non-Sentinel-aware clients reach the current master
    + Adds an extra dependency to patch/monitor for vulnerabilities (Silvio's concern)
    + Requires users to have org policies that allow HAProxy, since it must be explicitly enabled alongside Sentinel
- valkey-resources CRD/spec design
  * Question raised: should the chart abstract the spec instead of having users dump the whole CR spec into values?
  * Silvio: Helm charts should abstract away raw Kubernetes objects; dumping the full spec into values undercuts that, but validate via user feedback
  * Ishan, Sagar, Dan to discuss internally and present a proposal next call
  * Kyle's team to help collect user feedback on valkey-resources
- Singleton stateful sets for Helm (mirroring Operator architecture) — parked
  * Raised by Joe: separate stateful set per primary/replica, matching Operator design
  * Philosophy stays: Helm chart is for basic/simple deployments, complex topologies go through the Operator
  * Deferred to ValkeyConf rather than expanding scope pre-GA
- Terminology: reconfirmed "shard" follows Valkey engine terminology (slot-owning pair), cluster mode only, not standalone/replication
- E2E tests for valkey-resources need review: Sagar to review (Ishan can't review his own PR)
- Merge queues in the Operator repo
  * Current requirement (branch must be up to date before merge) working fine so far
  * Leave as is for another month before reconsidering full merge queues (known history of GitHub merge queues losing commits)
- Vulnerability scanning: parked for now
  * Docker Scout suggested as an option
  * Revisit in ~2 weeks / after ValkeyConf
  * Goal: near-zero CVEs by GA
- GA launch planning (Kyle)
  * Need to get ahead of blog posts/videos/press before GA around ValkeyConf, to avoid the project's past pattern of scrambling late
  * Will start a thread gauging who can participate given employer restrictions, and loop in the Linux Foundation PR team for coverage/spokespeople
  * Ishan can participate personally; any press quotes attributed to "Ishan Jain" only
- Qing & Mads
  * Currently on a patched Valkey Helm chart with Sentinel (not clustered), custom images, no Operator in production yet
  * Interested in migrating to the Operator; will run test setups, review the Sentinel PR, and look for other interested teams
- Deepak
  * Testing/benchmarking on the Operator, plus chaos testing via Litmus Chaos (tied into Bjorn's PR)

#### Action Items

- Ishan: raise GitHub discussion on Operator version compatibility matrix; publish meeting minutes; collect valkey-resources user feedback
- Sagar: review valkey-resources E2E test PR
- Joe: leave sidecar vs. stateful-set feedback on PR #234; confirm valkey-resources 0.1.3 compatibility with Operator v0.5
- Kyle: start a thread on GA launch collateral/press planning; research non-module cases where atomic slot migration may not apply
- Ishan, Sagar, Dan: discuss valkey-resources spec design internally, present next call

### Tech call 2026-08-07 (15:00 UTC)

- Meeting slot moves from next week onwards to Thursday 14:00-15:00 UTC (one hour earlier than today), agreed after several weeks of low attendance on the current slot
- Maintainer access still blocked
  * New maintainers are not yet members of the Valkey GitHub org (Deepak, Sagar, Dan at least), Roberto following up
  * Ishan still has no access to the project board
  * Open question: four boards (operator plus one per Helm chart) or two boards (operator plus all Helm charts). Not decided
- Operator board walkthrough (Joe)
  * Board needs a tidy up, some issues are duplicated and some epics need breaking down further
  * Config management issues largely deferred past 1.0, e.g. reverting a default config once it becomes unmanaged, workaround is to roll the pods
  * Anything touching CRDs blocks 1.0, since 1.0 moves to the beta API version and carries stronger compatibility guarantees
  * Client establishment internals rework deferred, it would be disruptive to anyone with open branches
- TLS and `spec.networking` design
  * Sandeep has a design covering the different TLS models, Joe has expanded on it and commented on the issue
  * Only phase one is proposed for 1.0: move what exists today into the new CRD shape, so everything after that is additive rather than breaking
  * Joe to create a sub issue for the move and attach it to 1.0, waiting on a thumbs up from Sandeep first
  * mTLS and split TLS go into 1.0 only if they happen to be ready in time
  * cert-manager raised by Deepak as a standard integration that belongs in the spec. Joe's understanding is the current design can consume cert-manager certificates but would not integrate with it, wants comments on issue 360 from people stronger in this area
  * External access and discovery stay deferred past 1.0. Ishan noted several PR threads asking for external access, agreed to pick it up after the conference. Joe flagged scope creep against the agreed 1.0 list, could land as 1.1
  * In cluster TLS is a hard requirement for telecom (Ericsson, Verizon) and fintech users. Joe does not use TLS today but wants TLS by default through the operator on migration
- Operator releases
  * v0.4.0 went out last week
  * v0.5.0 deferred to next week to pick up the two bug fixes now on main (the one that took down the cluster, and the one that recovers from a broken cluster) plus two PRs, one needing another round of testing and one needing review
  * Deepak to help test and review both PRs
- Sentinel support in the operator (Deepak)
  * Design almost ready, working through the earlier design and Joe's comments on master name
  * Adding DNS based discovery, the previous approach relied on IP which breaks because pod IPs are not sticky
  * Self review in progress, will raise in a couple of days along with a task split plan so it does not land as one huge PR
  * Joe suggested GitHub's stacked PR feature to break it into CRDs, then primitives, then wiring
- Operator scope: standalone, replication and replication via Sentinel are not in V1, they come in 1.x. Silvio would eventually like the operator to create small standalone instances for cache use cases, not a priority now
- Cluster mode in valkey-helm, PR 175 (Ankit Pati, Salesforce)
  * Recap of the agreed split for the guest: valkey-helm does standalone and replication (Sentinel later), valkey-operator owns cluster lifecycle, valkey-resources creates the cluster
  * Ankit's case: needed at work to move off MemoryStore for Valkey, in production since late June serving roughly 2M concurrent requests, unit tested and functionally validated, does not regress existing standalone or replication paths. Community demand is real, many orgs cannot get an operator approved or lack permission to install one
  * Silvio: no major issue with the code, but no control plane means no runtime decisions. Losing a primary that cannot come back, resharding, running out of space, none of that can be handled by a static deployment. Concern is about what we would be shipping to users, not about the PR quality
  * Deepak: same position, the operator has the brain not the server. Will review if tagged
  * Ishan: rejection was driven by PR size, the group agreed on atomic PRs so they can be tested quickly. Same standard was applied to Deepak's multi change PRs
  * Ankit: commits are atomic even if the diff is not, happy to review commit by commit or split into stacked PRs on logical boundaries
  * Ishan raised ecosystem coverage: JSON, search, Bloom filters ship via the Valkey bundle and the operator reconciles them, maintainers have to support the full ecosystem not just plain caching
  * Joe: maintaining cluster in two repositories doubles the maintenance burden on a time limited team, and terminology would have to match exactly between operator and Helm or the user experience gets confusing. Also flagged the Istio work in the PR
  * Istio: Silvio asked for it to be a separate PR. Ishan added it must be opt in, same call that was made on HAProxy in the Sentinel chart
  * Outcome: cluster mode is not landing in valkey-helm before GA. Revisit after GA, possibly for v2. Ankit to split out the functional test harness as a standalone PR covering existing chart features first, which Silvio sees as the highest value piece. No hard commitments on what else can be merged
- valkey-resources
  * Ishan landed E2E tests, PR posted in the channel, asking for human review rather than relying on the AI review. Bjorn flagged two critical comments from the AI review worth looking at. Some findings come from drift between the issue and the implementation
  * Ishan is opening draft issues to break the values spec apart, currently the whole spec file sits in values, so anything can go in. Issues are meant as contributor entry points
  * Silvio: valkey-resources has to move in lockstep with the operator as CRDs change. Bjorn: a lot of operator PRs merged last week, Helm needs to catch up
- Releases: Silvio to clean up, test and cut releases for the PRs received but not yet released, straight after this call. Ishan joining to learn the release process
- GA deadline is 4 October 2026 for the charts and the operator, effectively a week earlier given Ishan is travelling through September. Announcement lands at ValkeyConf
- Conferences
  * Valkey Contributor Summit is on the Tuesday, the day after ValkeyConf on Monday, https://events.linuxfoundation.org/valkey-contributor-summit/. Bjorn suggested it as a good venue for an operator discussion, likely a roundtable format
  * ValkeyConf submissions: Ishan and Silvio on state of the Helm charts, Bjorn and Joe on the operator. Co-speaker mix up to fix, Silvio only sees the session talk and not the lightning talk, Ishan to correct
  * GopherCon India CFP closes next Saturday. Ishan and Deepak may submit on writing the Go operator and how it integrates with Helm
  * KCD Gujarat: Ishan and Deepak attending, rest of the team to be confirmed

## Tech call 2026-07-31 (15:00 UTC)
 
- Light agenda, most topics covered in depth last week; Silvio, Dan, Bjorn, and others were out
- valkey-helm zone spreading merged to main using standard `topology.kubernetes.io/zone` label, consistent across AWS/Azure/GCP
  * Remaining: zone pinning PR, plus automated failback so node index 0 is always primary
  * User-defined topology keys considered, deferred to keep MVP scope tight
- Roberto enabled CodeRabbit on both operator and helm repos, can be invoked directly on PRs, gives useful sequence diagrams especially for the operator
- Discussed handling of AI-generated PRs
  * No blanket ban, PRs judged on fundamentals: small, atomic, reviewable, aligned with agreed design
  * Substantial features must be discussed with maintainers before a PR is raised, design work is the real value, not the code
  * Once GA, orgs will depend on the charts, so regressions have wide downstream impact, design-first discipline matters more not less
  * Kyle: review asymmetry is a real bottleneck, a PR can take minutes to generate but hours to review
  * Roberto proposed a contributors + maintainers ladder similar to valkey core, mapped by area of expertise (e.g. Joe owns Sentinel), Kyle to draft a model
  * Referenced Ghostty's (Mitchell Hashimoto) policy of rejecting untested fully-AI-generated PRs/issues, and AGENTS.md idea, balanced against not wanting the project to feel exclusive
  * Stale PRs remain an issue, several get no response when asked to rebase/clarify
  * Action: update CONTRIBUTING guidelines to codify design-first discussion, atomic PRs, AI usage expectations, consider AGENTS.md
- Helm chart backlog ~21 PRs, 2 already approved (by Dan) awaiting Joe's review
- Operator v0.5 targeted for next week, blocked on two bug fixes
  * Pods being wiped all at once (PR raised, Dan working on it)
  * Recovery when all pods in a cluster have restarted
  * Release will shift if needed to include both, cadence stays loosely 2-3 weeks
- From next week, focus shifts to raising well-scoped issues mapping the Operator spec into valkey-resources chart values
- Standalone/Sentinel design in valkey-helm needs a working session with Silvio once back from travel
- Still targeting Operator 1.0 for ValkeyConf (Prague), not rushing it, everyone is part-time on this
  * Kyle: if GA lands, want more than a single ValkeyConf session, and visibility at Open Source Summit EU, timing is a race condition
  * Biggest unblocker: real-world testing in non-prod/staging/pre-prod to surface edge cases
  * A large enterprise (unnamed) wants to participate in testing both Helm and the Operator at a defined capacity, group to define a validation scope for them
- Martin Konrad (platform DevOps engineer) looking to start using the Operator + valkey-resources chart in dev/staging/integration environments
  * Confirmed usable today for dev environments, not GA yet, READMEs cover setup, Ishan offered Slack support
- Shahtab Khandakar testing early versions in a real OpenShift environment
  * Use cases include Bloom filters for GenAI workloads
  * Main blocker: external connectivity to cluster-mode Valkey from outside the cluster (MOVED redirects, advertised address mismatch), 3-4 related issues already open on external access/ingress
  * Kyle has worked on this exact problem for a customer demo, some of it may be upstreamable, will follow up
  * Shahtab to write up findings and reference the issue in the Operator Slack channel
- Blog post proposed: joint post on Operator + valkey-resources, what/how/try-it, explicitly not production-ready yet
  * Demo code already exists, Ishan to send Kyle a draft, targeting next week (Thursday realistically)
- ValkeyConf CFP closes Sunday
  * Joe + Bjorn co-presenting a state-of-the-operator talk, CFP going in by Sunday
  * Joe registered for Contributor Summit, Kyle encouraged everyone to attend
  * Ishan's multitenant Valkey talk accepted at Percona Live
  * Same talk rejected at Open Source Summit EU as a "product pitch", recurring misconception that Valkey is a product not an open source project
    + Ishan to forward the rejection to Kyle, Kyle to raise with Linux Foundation contacts, Roberto to support
- Discussed moving the weekly meeting to Thursday, 14:30-15:30 UTC (30 min earlier than current slot)
  * Reduces clash with the active-active discussion, which currently overlaps this exact slot
  * 15:00 UTC onward works best for India, 14:30 UTC is an acceptable compromise
  * Ishan to send a poll today, change could take effect next week
- Martin flagged a broken charts link (404) at the bottom of valkey.io/valkey-helm
  * Ongoing discussion to retire that valkey.io page in favor of serving directly from the repo, Kyle to get it fixed either way


### Tech call 2026-07-24 (15:00 UTC)

- Valkey 9.1.1 released as an emergency; valkey-helm updated accordingly.

- Image/version propagation for valkey-resources
  * Default Valkey image version should be tied to the valkey-resources Helm chart, not the operator (operator currently defaults to 9.0.0 because it is baked into the Go binary).
  * PR raised to bump default to 9.1.1; Bjorn had thoughts on version gating.
  * Agreed: version should be configurable from the Helm chart. Operator can default to a newer version (e.g. 10 when it lands) while still supporting the 9.0.0 baseline for down/upgrades.
  * Keep regression tests for the 9.0.0 baseline; don't run the compatibility matrix on every PR, run it on merge to main to save test resources.

- Valkey Bundle / module support
  * Bundle is a drop-in replacement at container level; uptake still a fraction of core.
  * Next release is 9.2 (not 10). Lockstep bundle versioning hasn't worked over ~18 months; a compatibility matrix and possibly a versioning scheme decoupled from core is being proposed.
  * Bundle is intended to run with all modules enabled (cross-dependencies, e.g. Search relies on JSON); modules can be `module unload`ed to reduce surface area.
  * Open question: where does module init config live? Consensus leaning towards valkey-resources / the CRD (it's Valkey config), with the operator reconciling it - not the operator Helm chart.
  * Sergey shared Postgres-operator approaches to extensions (.so modules): pull-into-container-on-start scripts, or the newer Postgres 18 ephemeral storage/volumes approach recently adopted by CloudNativePG.
  * Kyle: push the operator's voice into the upstream Valkey 9.2 modules discussion; favours both bundle and individual modules on Docker Hub.
  * Action: Ishan to open a GitHub discussion on the valkey-helm repo; sync with Sergey (tentatively Monday).

- Maintainer access, releases and GitHub org
  * Maintainers can be added as guest contributors; a self-service option is expected soon (coordinating with Madeline). Current org perms are restrictive - only owners can add people; main thing blocked is Projects access. Ishan still lacks access despite being manually added.
  * Daan has no merge/release access and has to ping others to merge already-approved PRs. Kyle: release guidelines are loose, will grant rights once there's agreement on who is a maintainer - send names via Slack.
  * Helm chart maintainers (6): Silvio, Bloodraven21 (Ishan), daanvinken, Sergey, Joe. Operator maintainers known: Daan, Sergey, Bjorn.
  * Ishan cannot create labels (wants a `valkey-resources` label); GitHub ops need streamlining.

- Releases in flight
  * Operator: possible v0.5.0 next week when Joe is back.
  * valkey-helm: v0.11.0 PR merged; Silvio to release (status unconfirmed).
  * valkey-resources: still v0.1.0 (Daan lacks merge/release access to cut 0.1.1).
  * Ishan tested Operator v0.4 with valkey-resources v0.1; presenting it next day at a cloud-native meetup. Good numbers on a small cluster.

- valkey-resources chart direction
  * Operator Helm chart is in a good state (just follows the operator). Resources chart is a parallel, nice-to-have effort; ship minimal and see how the community responds rather than over-abstracting.
  * Principle: stay close to native Kubernetes; lead with examples over heavy opinionated abstractions.
  * Topology spread: Daan has a branch ready to push, starting with examples. Need `zone` support (in addition to `node`) so replicas can live in a different zone/DC from the primary - tracked in issue #314. Anything the operator supports can be set in the resources values file for the operator to pick up.
  * Network policies: Ishan to work on these - resources in the Valkey namespace should reach the operator namespace; ingress/external-cluster later, targeting mid-August.
  * `spec.networking` on ValkeyCluster: CRD change that must land before 0.1 (overlaps with and blocks other issues); design is extensible (TLS, discovery, external). Call-out for reviewers with authority to green-light; Joe and Sandeep already involved.
  * ACLs / secrets / users: raised for later discussion.

- Roadmap & Kanban
  * Sergey (outside view): community wants to know (1) when is GA and what it takes, and (2) whether their issue is on the roadmap and where. No public roadmap exists today - only GitHub Projects tracking micro-issues via a release train.
  * Agreed to aim for a joint (Helm charts + operator) roadmap laid out per version (1.0, 1.1, 1.2...), at least trying it for 1.1.
  * Immediate step: a simple Kanban board (Backlog / To-do / In progress / Review / Done) for both operator and Helm repos - blocked ~3 weeks on board setup and access.
  * Ishan to use meeting transcript/links to identify done vs outstanding, create fresh issues, clear stale ones (e.g. cluster mode in valkey-helm, which was decided against in favour of valkey-resources), and raise the roadmap in the locked Valkey maintainer channel (with Madeline's consent).
- GA target
  * GA for valkey-helm, valkey-operator Helm chart, and valkey-resources targeted for 4th October 2026 (ValkeyConf is 5th October). Whatever makes it in, makes it in; V1 must be production-ready, breaking changes before that date. Validate production readiness by asking users if they run it in production. V1 declaration to be decided in the call one week prior. Don't change scope while timelines are fixed.
- ValkeyConf / Contributor Summit (commercial)
  * ~1 week left to submit ValkeyConf sessions; Ishan still needs to submit. Contributor Summit runs the day after in Prague - anyone in the meeting is eligible; Kyle encourages attending both.
  * Joe plans to present an operator roadmap at ValkeyConf and may have a draft - worth pinging him. Roadmap should target having things ready before ValkeyConf, not just announced at it.
- Possible next-week sync with the core maintainer group on the roadmap (participants to come prepared).

### Tech call 2026-07-17 (15:00 UTC)

- Maintainer structure clarified across the three Helm charts: Silvio and mk-raven on valkey-helm, jdheyburn and daanvinken on the operator Helm chart, daanvinken and sagar2366 on valkey-resources, and Bloodraven21 across all three. Sagar2366 announced as new maintainer.
- Maintainers currently live only in each `chart.yaml`; need to add Dan and Sagar to the READMEs and consider surfacing the list in a markdown/maintainers doc.
- Release cadence: valkey-helm and operator on a 1-2 week cycle, valkey-resources weekly. Per Silvio's guideline, do not bump the chart version on every merged PR so commits can be reverted without a release.
- Confirmed scope: cluster mode is deployed via valkey-resources; standalone/replication/Sentinel via the normal valkey-helm chart. The normal chart remains for users who do not want the operator.
- valkey-resources v0.1 PR: comments addressed, ready to release. Clarified pod monitor vs service monitor. Pod monitors are required for Valkey metrics in the first release; service monitor selects scrape endpoints.
- Proposed an integration/E2E test suite across all three charts. Will start with valkey-resources since it is small and tests can grow with it. Need to design for CRD upgrade automation so it does not bind us later.
- Operator update (Joe): v0.4.0 targeted in the next couple of days.
  - Native topology spreads merged; zone support deferred to 0.5.
  - Pod disruption budgets refactored from string to struct, unlocking per-shard PDBs and a path toward parallel shard rolls.
  - Live config changes already in, some refactoring possible.
  - Standalone/replication/Sentinel design proposed by a contributor looks good; stalled while they are on vacation.
- Action: Roberto to create the Kanban/GitHub project boards for the operator and Helm repos after the meeting; Kyle to debug why the project board cannot be created (likely a permissions issue).
- Deepak to pick up ValkeySentinel support for operator
- Deepak (Flipkart) to explore a ValkeyConf CFP; avoid duplicating the "Caching Fire" talk at a CNCF Ahmedabad event.
- "Caching Fire: running Valkey on Kubernetes" being presented at the Noida CNCF meetup and reused for KCD. Note GA targeted before 5th October 2026.

### Tech call 2026-07-10 (15:00 UTC)

- ask roberto to create the kanban for operator and valkey-helm repo
- will start work on the valkey-resources chart next week
- https://github.com/valkey-io/valkey-operator/issues/299 Implementation of Scheduling API


### Tech call 2026-07-03 (15:00 UTC)

- Operator v0.3.0 was released on 2nd July.
- The Helm chart for the operator is at v0.3.1.
- We are following a 2-week release cycle for the operator.
- The next release, v0.4.0, is planned for 16th/17th July.
- Bloodraven21, sagar2366, and daanvinken will create the design document for the basic valkey-resources Helm chart, raise the initial PR, and create the required issues.
- valkey-resources will deploy one cluster per release.
- valkey-helm will follow a 2-week release cycle.
- valkey-resources will release a minor or patch version with every merged PR.
- For ValkeyConf, the Kubernetes team will submit two talks: one on the operator and one on the state of the Helm chart. Submit both as 30-minute sessions and as lightning talks.
- valkey-helm is working with standalone and replication.
- valkey-helm supporting Sentinel is out of scope for v1 (planned to be released before 5th October 2026).
- We are close to v1 for valkey-helm. If we have any breaking changes, now is the time to introduce them so that v1 can be a stable release. Any further breaking changes will be part of v2.
- Bloodraven21 and daanvinken will create an `agents.md` file and guidelines covering agent hygiene.
- Sagar2366 will explore automatic documentation generation for Helm.


### Tech call 2026-06-26 (15:00 UTC)

#### Agenda

1. Review operator progress over the last two weeks.
2. Discuss the future scope of the Valkey Operator.
3. Review operator and operator Helm chart releases.
4. Discuss the future scope of the Valkey Operator Helm chart.
5. Review Valkey Helm chart releases.
6. Discuss the future scope of the Valkey Helm chart.
7. Decide whether to have a single Helm chart for both the operator and Valkey instances.
8. Discuss deploying Valkey (Standalone, Sentinel, Cluster Mode) through the operator Helm chart, similar to kube-prometheus-stack.

---

#### Discussion Summary

#### 1. Valkey Operator & Operator Helm Chart

##### Release Process

- Agreed to maintain a **2-week release cycle**.
- Every two weeks will be treated as a hard release cut. Any completed and merged work will be included in the release, while remaining work moves to the next release.

##### Progress

- Released seven minor operator Helm chart versions, from **0.2.0** to **0.2.7**.
- Most planned improvements for the operator Helm chart have now been merged and released.
- Opened a general Contributing Guide PR for the operator Helm chart.

##### Design Documentation

- https://github.com/valkey-io/valkey-operator/discussions/284

---

#### 2. Valkey Helm Chart

##### Recent Work

- Updated the chart to support **Valkey 9.1.0**.
- Opened a general Contributing Guide PR.
- Discussed improving the release process so feature releases may not require a chart version bump, making reverts easier.
- Silvio will investigate possible approaches.

---

#### 3. Future Scope of the Valkey Helm Chart

- Continue supporting Standalone deployments.
- Evaluate adding Sentinel support in the future.

---

#### 4. Helm Chart Strategy Going Forward

Three Helm charts will be maintained.

##### Valkey Helm Chart

- Already exists.
- Deploys Valkey using standard Kubernetes resources.
- Will continue to support Standalone deployments.
- Will **not** support Cluster Mode. Users requiring Cluster deployments will be directed to use the operator.
- Sentinel support may be added in the future.

##### Valkey Operator Helm Chart

- Already exists.
- Deploys the operator controller and CRDs only.

##### Operator-Managed Resources Helm Chart

- Does not exist yet.
- A suitable name is still to be decided.
- Deploys Custom Resources (CRs) managed by the operator.
- Initially this will support:
  - `ValkeyCluster`
- In the future this may support:
  - `Valkey` (Standalone/Replication)
  - `ValkeySentinel`
  - `ValkeyCell`
- Users can choose which operator-managed resources they want to deploy.

##### Decision

- The operator Helm chart will **not** deploy Valkey instances directly (similar to kube-prometheus-stack).
- Operator-managed resources will instead be deployed through a separate Helm chart dedicated to operator CRs.
- The name of this new Helm chart is still to be decided.

---

#### 5. Deployment Strategy

**Question**

Should the operator Helm chart also deploy Standalone, Sentinel, and Cluster Mode (similar to kube-prometheus-stack)?

**Decision**

- No.

The agreed approach is:

- One Helm chart for deploying the operator and its CRDs.
- One Helm chart for deploying operator-managed Custom Resources (CRs).
- One Helm chart for standalone Valkey deployments using standard Kubernetes resources.

This keeps responsibilities clearly separated and allows users to deploy only the components they need.

---

#### 6. Long-term Project Direction

- Cluster deployments will be provided through the operator and its Custom Resources.
- The existing `valkey` Helm chart will continue to support standalone deployments and will **not** support Cluster Mode.
- Sentinel support may be added to the standalone Helm chart in the future.
- The new operator-managed resources Helm chart will initially support `ValkeyCluster` and will be extended to support additional CRs, such as `Valkey`, `ValkeySentinel`, and `ValkeyCell`, as they become available.
- The name of the operator-managed resources Helm chart is still to be decided.

---

#### Action Items

- Continue the 2-week operator release cadence.
- Complete and merge the Contributing Guide PRs.
- Silvio to investigate releasing Helm chart features without unnecessary version bumps.
- Create a new Helm chart for deploying operator-managed Custom Resources.
- Decide on the name of the new operator-managed resources Helm chart.
- Evaluate Sentinel support for the standalone Helm chart.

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