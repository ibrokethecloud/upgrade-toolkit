# Contract: UpgradePlan per-node Status (new fields)

Feature: `001-node-upgrade-tracking` | Date: 2026-12-13

This contract adds to `UpgradePlan.Status.NodeUpgradeStatuses[node]` the fields
introduced by this feature (see `data-model.md` for the full field/relationship
map). Existing fields are unchanged and continue to be written.

## Additive status fields

| Field | Type | Written when | Observable outcome |
|-------|------|--------------|--------------------|
| `components.rke2` | `ComponentStatus` | On entering NodeUpgrading (target set), on each reconcile (actual + phase), on terminal (reason if failed) | FR-001/002/004 |
| `components.os` | `ComponentStatus` | As above | FR-001/002/004 |
| `preUpgradeHook` | `HookStatus` | On pre-hook dispatch (jobRef), on Job terminal (phase, lastRun, reason) | FR-006/011 |
| `postUpgradeHook` | `HookStatus` | On post-hook dispatch (jobRef), on Job terminal (phase, lastRun, reason) | FR-007/011 |

## ComponentStatus

```
phase: NotStarted | Running | Succeeded | Failed | Skipped
targetVersion: string     (set once when the plan names a target)
actualVersion: string     (re-read each reconcile from the Node — R2)
lastTransition: time
reason?: string           (failure/stall attribution — SC-002)
```

## HookStatus

```
phase: NotStarted | Running | Succeeded | Failed | Skipped
jobRef: {namespace, name}   (the hook Job — FR-011)
lastRun: time               (audit — SC-004)
reason?: string             (FR-006 pre must block; FR-007 post is recorded)
```

## Observability guarantees

- Every transition emits a Kubernetes Event on the UpgradePlan **and** sets the
  node's `reason` (existing `recordEvent` + `NodeUpgradeStatus.reason`); no
  side channel (R7).
- The reconciler's completion marker on the Node is the single authoritative
  dedupe signal for hook-Job creation (SC-004).
- `components.*.phase` never regresses from `Succeeded` to `Running` without a
  plan-level re-drive, and re-drive skips nodes already at target (FR-010).

## Compatibility

- All four additions are `omitempty`; an unset field reads as "not yet" and old
  plans (no per-node components) serialize identically to pre-change (constitution
  I — additive, non-breaking).
- The ordered `stateGroups` (`api/v1beta1/upgradeplan_types.go`) is not re-ordered;
  the new fields are parallel metadata that do not change the existing
  plan-phase lifecycle (R5).
