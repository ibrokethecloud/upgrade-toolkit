# Data Model: Node-Centric Upgrade Tracking & Hooks

Feature: `001-node-upgrade-tracking` | Date: 2026-12-13

Additive extension of the existing model; see `research.md` R5 for the
additive-only rationale. All additions use `omitempty` so old plans serialize
unchanged.

## Entity: UpgradePlan (existing, extended)

Source of truth: `api/v1beta1/upgradeplan_types.go`.

**Existing**: `spec` (upgrade version, nodeUpgradeOption, imagePreloadOption,
restoreVM, ...), `status` (currentPhase, conditions, releaseMetadata,
singleNode, provisionGeneration, nodeUpgradeStatuses).

**Extended (this feature)**:

| Field | Type | Notes |
|-------|------|-------|
| `status.provisionGeneration` | `*int64` (existing) | Retained for in-flight old-flow plans (R4). Not written by the new flow. |
| `status.nodeUpgradeStatuses[node]` | `NodeUpgradeStatus` (extended, below) | Per-node record — the feature's core. |

New plan-level annotation (not a typed field, per R4):
`management.harvesterhci.io/upgrade-flow` = `node-centric-v2` (set on entering
NodeUpgrading under the new flow).

## Entity: NodeUpgradeStatus (extended)

| Field | Type | Change | Validation / Notes |
|-------|------|--------|--------------------|
| `state` | `NodeUpgradeState` | unchanged | Must be one of the existing ordered states; forward-only per `IsNodeUpgradeStateAhead`. |
| `reason` | `string` | unchanged | Human-readable why. |
| `message` | `string` | unchanged | Free-form detail. |
| `components` | `map[ComponentKey]ComponentStatus` | **new** | Keys: `rke2`, `os`. See below. |
| `preUpgradeHook` | `HookStatus` | **new** | See below. |
| `postUpgradeHook` | `HookStatus` | **new** | See below. |

`ComponentKey` ∈ {`rke2`, `os`}.

### ComponentStatus (new)

| Field | Type | Notes |
|-------|------|-------|
| `phase` | `Phase` — one of {`NotStarted`, `Running`, `Succeeded`, `Failed`, `Skipped`} | Per-component lifecycle (R5, R2). |
| `targetVersion` | `string` | From `Status.ReleaseMetadata` / `getKubernetesVersion`. |
| `actualVersion` | `string` | Re-read each reconcile from the Node (R2): OS from `node.Status.NodeInfo.OSImage`; RKE2 from the confirmed `rke2.io/` version source (verification task in tasks.md). |
| `lastTransition` | `metav1.Time` | For audit (R7). |
| `reason` | `string` (omitempty) | Failure/stall attribution (SC-002). |

**State transitions (component)**:
`NotStarted → Running → Succeeded | Failed`. `Skipped` set when the node is
already at `targetVersion` (FR-010, R6 retry rule). No transition may move a
component from `Succeeded` back to `Running` without a plan-level re-drive
(resume), and re-drive never downgrades a node already at target.

### HookStatus (new)

| Field | Type | Notes |
|-------|------|-------|
| `phase` | `Phase` as above | |
| `jobRef` | `{namespace, name}` | The batch Job executing the hook (FR-011). |
| `lastRun` | `metav1.Time` | Audit (SC-004 dedupe proof). |
| `reason` | `string` (omitempty) | Failure text; `preUpgradeHook` failure must block the node (FR-006); `postUpgradeHook` failure is recorded but does not roll back (FR-007). |

## Entity: Node (read from cluster, extended with hook annotations)

Source of truth: `corev1.Node`.

- `status.nodeInfo.osImage` — read for R2.
- Hook annotations (defined in `contracts/node-hook-annotations.md`):
  pre/post **definition**, **trigger**, and **completion** markers — the
  reconciler reads/writes exactly these three.

## Entity: batch Job (hook execution)

- Owner: UpgradePlan (existing owner reference convention).
- Labels (convention, extend existing set):
  `management.harvesterhci.io/upgrade-plan=<up>`,
  `management.harvesterhci.io/upgrade-component=node-upgrade`,
  `management.harvesterhci.io/node=<node>`,
  `management.harvesterhci.io/job-type=pre-upgrade-hook | post-upgrade-hook`
  (new job-types; existing `pre-drain`/`post-drain` retained for old-flow
  plans per R4).
- One per (up, node, job-type, trigger-value) — dedupe by the trigger/completion
  annotation equality (R3, FR-008).

## Entity: SUC Plan (node-side upgrade, new usage)

- API: `upgrade.cattle.io/v1 Plan` in `cattle-system` (existing type already in
  `go.mod` — image-preload, skip-manifests, image-cleanup).
- One per (up, node) for the upgrade leg (R1); `Spec.Cordon=true` +
  `Spec.Drain` per node; `Spec.Upgrade` runs the confirmed node-agent
  entrypoints (verification task); concurrency 1 per node; node agent continues
  across OS reboot.
- Completion tracked via `isPlanFinished`/`isAnyPlanJobFailed` (existing
  helpers) → maps to `components.rke2/ os` `phase` + the plan-phase
  `state` (existing lifecycle).

## Entity: machine-plan Secret / provisioning Cluster (OLD flow, retained for R4)

- `fleet-local` `rke.cattle.io/machine-plan` Secrets and the
  `fleet-local/local` `provisioning.cattle.io/v1` Cluster are **not** part of
  the new flow (FR-003); they remain only for plans that carry the old-flow
  marker (R4). No new reads/writes from the new path.

## Relationship summary

- `UpgradePlan 1—N NodeStatus` via `status.nodeUpgradeStatuses` (existing).
- `UpgradePlan 1—N batch Job (hooks)` via owner reference + labels (existing
  pattern, new job-types).
- `UpgradePlan 1—N SUC Plan (node upgrade)` via owner reference + labels
  (new usage, existing entity).
- `Node 1—1 annotation triple (definition/trigger/completion)` per hook
  (definition may exist without trigger; trigger is written by the Phase;
  completion by the reconciler — R3).

## Invariants

1. A node's upgrade leg starts only after its `preUpgradeHook.phase ==
   Succeeded` or `Skipped` (FR-006).
2. A node's `postUpgradeHook` is dispatched only after
   `components.rke2.phase == Succeeded` AND `components.os.phase == Succeeded`
   (FR-007).
3. A node's state may not move to its terminal state while any component or
   hook is `Failed` (SC-001, FR-009).
4. The trigger annotation value, when different from the completion marker,
   MUST result in at most one Job (SC-004, FR-008).
5. Re-reading a Node that is already at target must not re-drive that node
   (FR-010, R6).
6. `provision_generation` is written only by the old-flow path (R4, FR-003).
