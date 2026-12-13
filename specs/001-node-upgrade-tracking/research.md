# Research: Node-Centric Upgrade Tracking & Hooks

Feature: `001-node-upgrade-tracking`
Date: 2026-12-13

Context: The current multi-node flow (1) patches the `fleet-local/local`
`provisioning.cattle.io/v1` Cluster to ask Rancher's provisioner to upgrade
nodes (`phase_node_upgrade.go#ensureClusterPatched`), (2) reacts to
machine-plan Secrets in `fleet-local` to drive pre/post-drain hook Jobs
(`secret_controller.go`), and (3) verifies reboots via `PendingOSImageAnnotation`
on Nodes (`node_controller.go`). State lives in
`UpgradePlan.Status.NodeUpgradeStatuses` (state/reason/message) with an ordered
state machine in `api/v1beta1/upgradeplan_types.go`.

## R1. How to drive per-node RKE2 + OS upgrades without the provisioner

**Decision**: NodeUpgradePhase drives a per-node sequence directly:
pre-upgrade hook → cordon/drain → RKE2 agent upgrade → OS upgrade + reboot →
post-upgrade hook → readiness, with control-plane nodes first and workers after,
concurrency 1 (same semantics as today's `RKEConfig.UpgradeStrategy`). The
node-side execution (RKE2 + OS upgrade + reboot) runs on the node via the
existing node-agent path already proven in-tree: **system-upgrade-controller
(SUC) Plans** (the project already creates SUC Plans for image-preload,
skip-manifests, and image-cleanup via `constructPlan`), whose `Spec.Cordon` +
`Spec.Drain` give us the cordon/drain, and whose node agent continues
after a reboot.

**Rationale**:
- SUC Plans are the only node-side execution primitive already in use,
  tested, and authorized (service account `PlanServiceAccount`); reuse keeps
  the RBAC surface unchanged.
- SUC's node agent lives on the node, so the upgrade leg survives the OS
  reboot; batch Jobs do not (a Job pod dies with the node it runs on —
  see R1-alt).
- Today's drain semantics (force, ignore daemonsets, delete emptyDir data)
  map onto SUC `DrainSpec` + cordon, preserving behavior.

**Alternatives considered**:
1. *Batch Jobs per step (drain Job, RKE2-upgrade Job, OS-upgrade Job)* —
   rejected for the upgrade leg because the node goes offline during the OS
   upgrade; the "completed" signal cannot be delivered and re-drive is
   unreliable. Jobs remain correct for the pre/post **hooks** (the node is
   healthy then), which the spec requires anyway (FR-006/FR-007).
2. *Keep the provisioner for the upgrade leg, only add tracking* — rejected;
   spec FR-003 explicitly stops updating the `cluster.provisioning` object,
   and the feature's value (per-node control, manual tracking) requires the
   toolkit to own the sequence.
3. *Kubernetes API drain from the controller (eviction API) instead of SUC
   drain* — possible for drain only; still needs a node-side, reboot-safe
   executor for the upgrade leg, so SUC remains the anchor. Retained as the
   option if SUC drain proves insufficient for Harvester workloads.

**Verification task**: Confirm the exact SUC task set / commands the node agent
must run for (a) RKE2 agent upgrade (`rke2-up` / `rke2-upgrade` invocation —
confirm with Harvester node-agent maintainers; today the provisioner runs this)
and (b) OS image upgrade + reboot (today node-side agent + ISO/kexec; confirm
entrypoint against the target Harvester release). Blocker: none for design;
recorded as an implementation task in `test/e2e/` to validate end-to-end.

## R2. Source of truth for per-node actual versions

**Decision**: Track `actualRKE2Version` and `actualOSImage` per node by reading
the Node object each reconcile:
- OS: `node.Status.NodeInfo.OSImage` (already used by `node_controller.go`
  reboot verification and `PendingOSImageAnnotation`).
- RKE2 agent: node annotation under the `rke2.io/` namespace (the codebase
  already relies on `rke2.io/internal-ip`), i.e. an `rke2.io`-prefix version
  annotation — **confirm exact key** (see verification below) or fall back to
  parsing the RKE2 version node label if present.

Target versions come from the upgrade metadata already resolved by
`phase_metadata.go` / `Status.ReleaseMetadata` (Harvester + OS) and
`getKubernetesVersion(upgradePlan)` for the RKE2/K8s target.

**Rationale**: both values are already how the toolkit verifies reboot and
image-preload, so this adds a single well-understood read per reconcile.
Re-deriving from the live Node each pass satisfies constitution II
(reconciler safety) and spec FR-002.

**Alternatives considered**:
1. *Ask each node's kubelet/container runtime version fields* — less specific to
   RKE2 (containerRuntimeVersion covers the CRI, not the agent); rejected as
   primary, usable as cross-check.
2. *Track only in `NodeUpgradeStatus` (never re-read)* — loses crash-safety on
   the very transitions this feature exists to make safe; rejected.

**Verification task (implementer)**: pin the exact source of the running RKE2
agent version on a live Harvester node (annotation key or
`containerRuntimeVersion`/label) during `/speckit.tasks`; the data-model marks
the source so only one place changes.

## R3. Pre/post upgrade hook contract on the Node object

**Decision**: Hook definitions + triggers are **Node annotations** under the
existing `management.harvesterhci.io/` prefix (see
`contracts/node-hook-annotations.md`):
- **Definition** (what to run): `.../node-upgrade-pre-hook` and
  `.../node-upgrade-post-hook`; value is the hook payload (script/image spec)
  — shape finalized in contracts.
- **Trigger** (when to run): a per-node trigger annotation
  (e.g. `.../node-upgrade-trigger` = `pre` | `post`), set by the
  NodeUpgradePhase when it reaches a node, and change-detected by the
  re-purposed SecretReconciler (now a Node-hooks reconciler).
- **Completion marker** (dedupe idempotency): the reconciler stamps
  `.../node-upgrade-hook-completed` with the trigger value it satisfied; a
  trigger value equal to the completion marker is a no-op — the exact same
  equality guard that `handlePreDrain`/`handlePostDrain` already use for
  Secrets (`rke2Value == ourValue → skip`), which is precisely the
  idempotency the spec requires (FR-008, SC-004).

**Rationale**: annotations already encode the same three roles today
(pre-drain/post-drain request annotations, completion annotations,
pending-OS-image), so this is a migration of an established pattern from
Secret to Node — not an invention; it also lets operators set the trigger
manually (spec Story 3 "manual triggering").

**Alternatives considered**:
1. *A new CRD (`NodeUpgradeHook`)* — cleaner object model, but a new API to
  RBAC/CRD-install/upgrade, and the spec explicitly asks for node-object
  hooks; rejected for scope, revisit if hook definitions grow structured
  requirements beyond an annotation payload.
2. *Keep Secrets, add a node label* — two sources of truth, more RBAC, and the
   spec directs "stop updating cluster.provisioning / watch node annotations";
   rejected.

**Open detail**: whether the hook payload in the annotation is (a) an inline
script, (b) an image+command, or (c) a reference to an existing Secret —
default to (b) image+command for auditability, document in contracts.

## R4. Backward compatibility with in-flight (old-flow) plans

**Decision**: Introduce a plan-level marker annotation
(`management.harvesterhci.io/upgrade-flow` = `node-centric-v2`), set when the
NodeUpgradePhase enters under the new flow. Plans lacking the marker (started
under the provisioner flow) keep using the legacy Secret/provisioner path for
the remainder of their lifecycle. New plans are always node-centric.

**Rationale**: spec Assumptions state in-flight old-flow plans finish under the
old flow; a plan-scoped marker (rather than a global feature flag) is the
minimal mechanism and avoids a runtime switch mid-plan on a shared code path.

**Alternatives considered**:
1. *Global env/flag in the toolkit to pick flow* — risk of flipping mid-plan
   after a controller restart; rejected.
2. *Break compatibility (force new flow on restart)* — violates spec's
   in-flight assumption and constitution IV (upgrade-safe); rejected.

## R5. Node state machine extension

**Decision**: Extend `NodeUpgradeStatus` with per-component state rather than
inventing new top-level lifecycle states:
- Keep existing states (ImagePreloaded, UpgradePaused, PreDraining/PreDrained,
  PostDraining, WaitingReboot, PostDrained, ...) for the **plan-phase** view
  (so `nodeUpgradeStateGroups` ordering, `IsNodeUpgradeStateAhead`, job
  controller mappings, and single-node path are untouched).
- Add a nested `components` map keyed by `rke2` / `os`, each with
  {state, actualVersion, targetVersion, reason?, message?} — this is where
  "RKE2 done, OS pending" (spec Story 1 #2) is expressed and where per-node
  failure attribution (SC-002) lives.
- Add `preUpgradeHook` / `postUpgradeHook` {state, jobRef, lastRun, reason?}
  for hook observability (FR-011, SC-006).

**Rationale**: additive, backward-serializable (new fields `omitempty`),
preserves the existing ordered `stateGroups` (a breaking change if reordered —
constitution I, MINOR not MAJOR because additive).

**Alternatives considered**:
1. *New top-level states per component* — would require re-mapping every
   consumer (job controller, phase predicates, webhook, UI assumptions) and
   risk violating the additive-only API rule; rejected.
2. *Separate CRD `NodeUpgradeStatus`* — extra watch surface and ownership
   ambiguity vs. the plan's status; rejected as over-scope.

## R6. Ordering & concurrency

**Decision**: Preserve the control-plane-first, workers-after, concurrency-1
ordering already encoded in today's `UpgradeStrategy` (see
`ensureClusterPatched`), now enforced by the NodeUpgradePhase selecting the
next node by (node-role label → name) rather than delegating to Rancher.

**Rationale**: identical observable behavior to today (no regression to node
ordering), trivial to test (pure function), and satisfies "nodes already at
target are not re-upgraded on retry" (FR-010) by skipping nodes whose
`components.rke2.actualVersion == target` and
`components.os.actualVersion == target`.

**Alternatives considered**: parallel workers (concurrency > 1) as a later
option — out of scope for this feature; keep concurrency-1 default.

## R7. Observability & audit

**Decision**:
- Every state transition emits a Kubernetes Event on the UpgradePlan
  (existing `recordEvent`) AND sets the node's `NodeUpgradeStatus.reason`.
- The hook completion marker annotation + the Job's own status give an
  auditable trail (SC-004, SC-006); no new side-channel.
- Logs via `pkg/log` (logr) — never `fmt.Println` on operational paths
  (constitution V).

**Rationale**: reuses two in-tree patterns (phase events, node status writes);
no new machinery.

**Alternatives considered**: a dedicated audit log file object — redundant
with Events + annotations; rejected.

## R8. What to delete

**Decision** (all gated on R4 marker):
- `ensureClusterPatched` (provisioning Cluster patch) from
  `phase_node_upgrade.go`.
- Secret watching in `secret_controller.go` (re-purposed to Node watching per
  R3) and all `RKE2PreDrainAnnotation`/`RKE2PostDrainAnnotation`
  (rke.cattle.io) completion copies to Secrets.
- The `PostRun` wait-for-machine-plan-secret cleanup in
  `phase_node_upgrade.go` (no longer relevant).
- In `cleanup.go`, any machine-plan / drain-hook-Job cleanup that only exists
  for the old flow (confirm exact scope during tasks).

**Rationale**: spec FR-003 + the feature's purpose; keeping the dead path
would violate "stop updating the cluster.provisioning object" and the
constitution's test-first rule (dead code that is never exercised).

**Alternatives considered**: keep the old path behind R4 marker for N releases
— already chosen (R4); no further alternative beyond "delete now", which
violates R4.

## NEEDS CLARIFICATION — resolved

None. All technical unknowns above were resolved by informed defaults grounded
in the in-tree patterns. Two implementation-verification items (R1 node-agent
entrypoints, R2 exact RKE2-version source) are recorded as tasks, not blockers.

## Constitution re-check (post-design)

- I (API-First): additive API + documented annotation contract — PASS.
- II (Reconciler Safety): idempotent trigger/completion equality guard, state
  re-derived from live Node — PASS.
- III (Test-First): R1/R3/R5 each require new unit tests before implementation
  and a `test/e2e/` scenario; PASS (tasks must order tests first).
- IV (Upgrade-Safe): concurrency-1, pre-hook gating, bounded reboot wait, R4
  in-flight plans finish under old flow — PASS.
- V (Observability): events + status reason + completion marker + pkg/log —
  PASS.
