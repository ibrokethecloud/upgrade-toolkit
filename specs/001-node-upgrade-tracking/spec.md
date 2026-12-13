# Feature Specification: Node-Centric Upgrade Tracking & Hooks

**Feature Branch**: `001-node-upgrade-tracking`

**Created**: 2026-12-12

**Status**: Draft

**Input**: User description: "change upgrade logic to add track nodes in a cluster, and track
their rke2 and OS upgrade manually. For this stop updating the cluster.provisioning object,
but track each node yourself. Add pre / post hooks to a node object and change secret
controller to watch node annotations and trigger pre/post upgrade jobs."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Per-Node Visibility of RKE2 and OS Upgrade Progress (Priority: P1)

An operator runs a Harvester cluster upgrade through the UpgradePlan. Today, per-node
progress for the RKE2 agent and the OS image is largely delegated to an external
cluster-wide object (the cluster.provisioning object), so the operator cannot trust
or observe each node's individual state from the toolkit. With this feature, the
toolkit itself tracks each node's RKE2 version upgrade and OS upgrade state, and
the UpgradePlan reflects the per-node status (pending, in-progress, complete, or
failed with a reason) for every node in the cluster.

**Why this priority**: This is the core value of the feature. Without reliable
per-node tracking, the toolkit cannot deterministically order, retry, and report
upgrades, and operators cannot diagnose which node is stuck or why. Everything else
(hooks, annotation triggers) builds on knowing each node's true state.

**Independent Test**: Create an UpgradePlan against a multi-node cluster and verify
that, after each node's RKE2 and OS upgrade completes, the plan reports that node's
final state; then introduce a node that fails to upgrade and verify the plan names
the failing node and the failing component (RKE2 vs. OS) with a reason.

**Acceptance Scenarios**:

1. **Given** a cluster where all nodes run an older RKE2 version, **When** the
   upgrade plan progresses through a node, **Then** that node's record shows RKE2
   upgrade started, then completed at the target version, independent of the other
   nodes.
2. **Given** a node whose OS upgrade completes but whose RKE2 upgrade has not yet,
   **When** the operator inspects the upgrade state, **Then** the node is reported
   as partially upgraded with RKE2 still pending, rather than as either fully done
   or fully failed.
3. **Given** a node that fails its OS upgrade, **When** the plan reaches that node,
   **Then** the plan marks the node failed, records the failure reason, and does not
   silently proceed to mark the plan complete.
4. **Given** the toolkit is restarted or the controller re-reconciles mid-plan,
   **When** reconciliation resumes, **Then** node states are re-derived from the
   cluster's actual node versions and progress continues from the correct node.

---

### User Story 2 - Node-Level Pre and Post Upgrade Hooks (Priority: P2)

An operator has node-specific work that must run before and after an upgrade, per
node, that differs between nodes (e.g., a storage quiesce on some nodes, a service
stop/start on others). The operator attaches a pre-upgrade hook and a post-upgrade
hook directly to the individual node object. When the toolkit is about to upgrade a
node, the pre-hook job runs to completion first; after the node's RKE2 and OS
upgrades finish, the post-hook job runs. Hook results are observable and a failed
pre-hook blocks that node's upgrade.

**Why this priority**: Hooks give operators control over node-specific side effects
without forking the toolkit. This depends on the per-node tracking from P1 (hooks
must know which node is being upgraded and gate that node), so it is second.

**Independent Test**: On a single test node, define a pre-hook that exits non-zero
and verify the node's upgrade does not start; define a successful pre-hook and
post-hook and verify both ran (in that order, around the node's upgrade) and their
outcomes are recorded.

**Acceptance Scenarios**:

1. **Given** a node with a pre-upgrade hook defined, **When** the plan reaches that
   node, **Then** the pre-hook job runs to completion before any upgrade step touches
   the node.
2. **Given** a node whose pre-upgrade hook fails, **When** the pre-hook reports
   failure, **Then** the node is marked failed with the hook failure reason and no
   upgrade step is started for that node.
3. **Given** a node whose upgrade completed successfully, **When** the post-upgrade
   hook is defined, **Then** it runs after the upgrade, and its failure is recorded
   without reverting the completed upgrade.
4. **Given** a node with no hooks defined, **When** the plan upgrades it, **Then**
   the upgrade proceeds with no hook jobs created and no behavior change.

---

### User Story 3 - Annotation-Driven Hook Triggering (Priority: P3)

Operators and other automation prefer a declarative trigger: they set an annotation
on a node expressing the desired pre/post upgrade action (or completion intent), and
the toolkit observes that annotation and launches the corresponding hook job — the
same way the previous design used a secret-based trigger. This decouples hook
triggering from the specific object previously watched, keeps it per-node, and makes
manual triggering possible (e.g., re-run a post-hook by re-setting the annotation).
Setting the annotation MUST be idempotent: setting it again with the same value MUST
not launch duplicate jobs.

**Why this priority**: This is the mechanism enabling Story 2 to be triggered
declaratively and repeatably. It is less critical than the tracking (P1) and the
hook definition/gating behavior (P2), but is required for the operator-friendly
flow.

**Independent Test**: Set the trigger annotation on a healthy test node with no plan
in flight and verify the matching hook job is created exactly once; set it again and
verify no duplicate job appears; remove it and verify removing the annotation does
not cancel an already running job.

**Acceptance Scenarios**:

1. **Given** a node that gains the post-upgrade trigger annotation, **When** the
   toolkit observes the change, **Then** exactly one post-upgrade job is created for
   that node.
2. **Given** the annotation is updated to a different hook definition, **When** the
   toolkit observes the change, **Then** a new job reflects the new definition and the
   old one is not relaunched.
3. **Given** the annotation is unchanged across controller restarts, **When** the
   controller restarts, **Then** no additional jobs are created for that node.

### Edge Cases

- A node is removed (or its machine is deleted) while its upgrade or a hook job is
  in progress: the plan must record the node as aborted/failed and remain resumable
  for the remaining nodes; dangling hook jobs must not block plan completion.
- A node reboots (OS upgrade) and its kubelet is temporarily unreachable: the
  per-node state must distinguish "rebooting/awaiting readiness" from "failed", and
  must not be counted as failed until a readiness deadline passes.
- Pre-hook job hangs or never completes: the node's upgrade must not start, and the
  plan must surface a stalled/pre-hook-timeout state rather than waiting indefinitely.
- Concurrent plans or a node already targeted by another plan: the node must not run
  two upgrades at once; the new plan must either queue the node or explicitly refuse.
- The target version is unreachable (corrupt ISO, bad RKE2 release): per-node
  failures carry a reason, and the plan can be retried on the same nodes without
  re-upgrading nodes that already reached the target.
- A controller crash between "upgrade finished" and "post-hook triggered": recovery
  must not skip or duplicate the post-hook more than once.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST track, per node, the state of the RKE2 agent upgrade
  and the state of the OS upgrade as separate, independently observable states.
- **FR-002**: The system MUST derive per-node upgrade state from the actual cluster
  (node-reported versions and readiness) on every reconciliation, so that state
  survives controller restarts and is consistent with the real cluster.
- **FR-003**: The system MUST stop modifying the cluster.provisioning cluster object
  as part of driving node upgrades; the node upgrade flow MUST complete without
  writing to that object.
- **FR-004**: Each node targeted by a plan MUST expose (at minimum): current RKE2
  version, current OS version, target versions, per-component upgrade state, and the
  reason for any failure.
- **FR-005**: The system MUST allow a pre-upgrade hook and a post-upgrade hook to be
  defined per node on the node object itself, with hooks scoped to that node only.
- **FR-006**: A pre-upgrade hook MUST run to successful completion before any upgrade
  step is started on its node; a failed pre-upgrade hook MUST block that node's
  upgrade and mark the node failed with the hook failure as the reason.
- **FR-007**: A post-upgrade hook MUST run only after the node's upgrades on that
  node have completed; a failed post-upgrade hook MUST be recorded on the node's
  state and MUST NOT automatically roll back a completed upgrade.
- **FR-008**: The system MUST support launching pre/post upgrade jobs in response to
  node annotation changes, replacing the previous secret-object trigger, such that
  setting an annotation for a node creates exactly one job for that trigger value
  (idempotent triggering).
- **FR-009**: The UpgradePlan MUST aggregate per-node states so the operator can see
  per-node outcomes for all nodes, and MUST NOT report the plan as complete while any
  node is pending, in progress, failed, or has a failed hook.
- **FR-010**: The system MUST allow a failed or interrupted plan to be resumed so that
  nodes already at the target version are not upgraded again (idempotent upgrade).
- **FR-011**: The system MUST surface hook job outcomes (succeeded/failed and the
  time they ran) on the node's upgrade state or the plan, so operators can audit hook
  execution for every upgraded node.
- **FR-012**: Node readiness after OS upgrade (node back and healthy) MUST be a
  required condition before the system marks the node's OS upgrade complete, with a
  bounded wait after which the node is considered failed rather than waited on
  indefinitely.

### Key Entities *(include if feature involves data)*

- **Node (tracked)**: A cluster node. Attributes: current RKE2 version, current OS
  version, target RKE2 version, target OS version, RKE2 upgrade state, OS upgrade
  state, overall state, failure reason, hook definitions (pre, post), last hook
  outcomes with timestamps.
- **Upgrade Plan**: An operator-initiated cluster upgrade. Attributes: target
  versions, ordered set of tracked nodes with per-node states, overall state,
  created/updated times. Aggregates node states; owns the ordering of node
  upgrades.
- **Hook Definition**: A per-node specification of work to run before or after the
  upgrade (what to run, e.g., image + command, and applicable scope: that node only).
- **Hook Job**: A concrete execution of a hook definition for a node at a point in
  time. Attributes: node, phase (pre/post), status (running/succeeded/failed),
  start/end time, launch trigger (plan flow or annotation).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: After a plan runs on a cluster, 100% of nodes the operator marked up
  for upgrade show a final per-node outcome (complete-with-reason or
  failed-with-reason) in the plan, with no node left in an unexplained state.
- **SC-002**: An operator can identify a failing node and the failing component
  (RKE2 vs. OS vs. hook) from the plan state within one lookup (i.e., per-node state
  and reason are visible without inspecting raw logs first).
- **SC-003**: A failed plan can be retried and will not re-upgrade nodes already at
  the target version: 0 nodes that were already at target are downgraded or
  re-upgraded during retry.
- **SC-004**: Setting the same hook trigger on a node any number of times (including
  after controller restarts) results in exactly 1 job created; 0 duplicate jobs.
- **SC-005**: A node with a failing pre-hook undergoes 0 upgrade changes; nodes
  without hooks or with passing hooks are not blocked by another node's failing
  hook (isolation: 1 failing node does not fail its neighbors without a reason).
- **SC-006**: Operators report the per-node view as sufficient to diagnose a stuck
  upgrade without contacting the toolkit team (qualitative; measurable via post-release
  support tickets: reduce "which node is stuck?" support inquiries by at least 50%
  after one release cycle).
- **SC-007**: An OS upgrade that requires a reboot completes for a test node without
  operator intervention once the plan is started, and the node is reported ready or
  failed with a reason; no manual "nudge" is needed.

## Assumptions

- The UpgradePlan remains the entry point: operators still describe "upgrade the
  cluster to version X" and the toolkit selects and orders the nodes; per-node
  manual selection (upgrading one node without a plan) is out of scope for this
  feature.
- "Pre/post hooks on the node object" means the hook definition rides on the node
  itself (e.g., annotations/labels on the Node), and "watch node annotations" means
  the trigger for launching a hook job is an annotation change on the Node,
  replacing the previous MachinePlan-Secret trigger.
- A pre-hook is expected to be node-local (its success means it is safe to upgrade
  that node); cluster-wide gating (e.g., "no node may upgrade until Y") is out of
  scope for this feature and can be expressed by the operator across node hooks if
  needed.
- The target is a RKE2-based Harvester cluster; the "RKE2 version" tracked is the
  RKE2 agent version reported by the node, and "OS version" is the Harvester OS
  build the node is running, both as reported by the node itself.
- The system will no longer author the drain-hook annotations it previously set on
  the provisioning cluster object; the toolkit's own pre/post hooks (per Story 2/3)
  cover the drain-hook use case going forward.
- Upgraded nodes return to a Ready condition before the plan proceeds to the next
  node (existing control-plane-then-worker ordering and any cluster quorum
  behavior are preserved).
- The readiness wait for a node to return after reboot has a bounded maximum;
  the default is 30 minutes, adjustable per plan by the operator.
- Compatibility: plans started under the previous (provisioning-object) flow
  continue to completion with that flow; only newly started plans use the node
  tracking flow. (If this assumption is unacceptable, it should be re-scoped.)
