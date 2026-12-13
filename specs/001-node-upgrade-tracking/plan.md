# Implementation Plan: Node-Centric Upgrade Tracking & Hooks

**Branch**: `001-node-upgrade-tracking` | **Date**: 2026-12-13 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/001-node-upgrade-tracking/spec.md`

## Summary

Replace the multi-node upgrade flow that delegates node upgrades to
Rancher V2 Provisioning (patching the `fleet-local/local`
`provisioning.cattle.io/v1` Cluster and reacting to machine-plan Secrets) with
a toolkit-owned, node-centric flow: the NodeUpgradePhase drives each node itself
(pre-upgrade hook → drain → RKE2 agent upgrade → OS upgrade + reboot →
post-upgrade hook), tracks RKE2 and OS upgrade state per node in
`UpgradePlan.Status.NodeUpgradeStatuses` (with per-node target/actual versions),
and launches pre/post upgrade hook Jobs in response to node annotation changes
via a re-purposed SecretReconciler (now a Node-hooks reconciler). The single-node
path, pause semantics, restore-vm, and reboot verification behaviors are
preserved.

## Technical Context

**Language/Version**: Go 1.26 (pinned in `go.mod`)

**Primary Dependencies**:
- controller-runtime (reconcilers: Secret/Job/Node/UpgradePlan)
- `github.com/rancher/system-upgrade-controller` API types (SUC Plans already used
  for image-preload, skip-manifests, image-cleanup)
- `github.com/rancher/rancher/pkg/apis` (provisioning + rke types — provisioner
  usage to be removed from the node-upgrade path)
- `github.com/harvester/harvester/pkg/apis` (Version, VirtualMachineImage, Addon)
- kubebuilder v4 project layout

**Storage**: Kubernetes etcd via CRDs and built-in objects (UpgradePlan status,
Nodes, Jobs, SUC Plans). No external database.

**Testing**: `go test` with controller-runtime envtest (`make test`), Ginkgo e2e on
Kind (`make test-e2e`, tag `e2e`), unit tests co-located per package.

**Target Platform**: Linux (container image `rancher/harvester-upgrade-toolkit`),
deployed into `harvester-system` on RKE2 Harvester clusters.

**Project Type**: Kubernetes operator/controller (Go)

**Performance Goals**: Reconcile loop sub-second per event (existing
`RequeueAfterDuration` = 1s); no hot loops; per-node work is one Job/Plan dispatch
per action. Correctness and observability over throughput.

**Constraints**:
- Cluster quorum: control-plane nodes upgraded one at a time, workers one at a
  time (existing concurrency-1 semantics retained).
- Node upgrades must survive controller restarts mid-flight (all state re-derivable
  from cluster objects; constitution II "Reconciler Safety").
- Node-side steps must survive node reboot (OS upgrade) — hence node-side
  execution via the existing node agent (SUC) rather than Jobs for the upgrade
  leg itself.
- No writes to `fleet-local/local` `provisioning.cattle.io/v1` Cluster from the
  new flow (spec FR-003).
- Keep RBAC additions minimal and kubebuilder-marker documented.

**Scale/Scope**: Harvester clusters up to dozens of nodes (typical: 3–10); one
active upgrade plan at a time (existing conflict guard `FindConflictingUpgrade`).

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Constitution v1.0.0 (`.specify/memory/constitution.md`) applied:

| Principle | Assessment |
|-----------|------------|
| I. API-First | PASS — new per-node version fields and hook contract are additive API additions to `api/v1beta1` + documented node-annotation contract; no breaking removal of existing fields (existing `NodeState*` values retained for compat). `ProvisionGeneration` field retained for existing plans. |
| II. Reconciler Safety | PASS — design keeps idempotent `GetOrCreate`/annotation-comparison patterns from `secret_controller.go`; all progress re-derived from cluster state; hooks deduplicated by trigger-value comparison (same mechanism as today's `handlePreDrain`). |
| III. Test-First (NON-NEGOTIABLE) | PASS — existing co-located tests (`*_test.go`) cover every phase touched; new behavior requires new unit tests before implementation and e2e coverage under `test/e2e/` (Ginkgo on Kind). |
| IV. Upgrade-Safe Operations | PASS — staged per-node progression with pre-hook gating (FR-006), bounded reboot-wait (existing `WaitingReboot` + `PendingOSImageAnnotation`), and retryable resume (FR-010). Destructive action (drain) only via explicit node-in-plan membership. |
| V. Observability | PASS — state/message fields on `NodeUpgradeStatus` + events emitted by pipeline (`recordEvent`) + structured logs via `pkg/log`. |

Result: GATE PASSES. Post-design re-check (Phase 1) recorded below: still PASS —
no new violations introduced by the SUC-plan or annotation-trigger mechanism
(both reuse patterns already in-tree).

## Project Structure

### Documentation (this feature)

```text
specs/001-node-upgrade-tracking/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
│   ├── upgradeplan-status.md
│   └── node-hook-annotations.md
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
api/
└── v1beta1/
    ├── upgradeplan_types.go        # Extend NodeUpgradeStatus with per-component
    │                               # rke2/os state, target/actual versions, hook states
    └── zz_generated.deepcopy.go    # Regenerate via make generate

internal/
├── controller/
    ├── secret_controller.go        # RE-PURPOSE: watch Node annotations (rename to
    │                               # node_hooks_controller.go) → pre/post hook Jobs
    ├── node_controller.go          # Extend: transition new component states on
    │                               # reboot verification
    ├── job_controller.go           # Extend: map new job types (pre/post-upgrade
    │                               # hook, rke2-upgrade) to NodeUpgradeStatus
    ├── upgradeplan_controller.go   # Wire new phase logic; retain existing pipeline
    └── suite_test.go               # envtest harness (existing)

pkg/
└── upgradeplan/
    ├── phase_node_upgrade.go       # REPLACE ensureClusterPatched path with
    │                               # per-node driver (hooks → drain → rke2 → os)
    ├── constant.go                 # New annotation constants for node hook
    │                               # definitions + trigger + completion markers
    ├── util.go                     # constructPerNodeUpgradePlan, ConstructNodeHookJob,
    │                               # helpers to read per-node target/actual versions
    ├── pipeline.go                 # (unchanged) phase dispatch
    └── cleanup.go                  # Remove drain-hook Jobs / machine-plan cleanup;
                                    # retain pending-OS-annotation cleanup

cmd/
└── (binary entrypoint)             # Wire new/renamed reconciler

test/
└── e2e/                            # Ginkgo e2e for new node-centric flow (Kind)
```

**Structure Decision**: Retain the existing kubebuilder v4 layout
(`api/`, `internal/`, `pkg/`). No new top-level packages; the change is a
re-purposing of `secret_controller.go` + new per-node logic inside the existing
`pkg/upgradeplan` package. This aligns with the "Project structure follows the
kubebuilder v4 layout" constraint and avoids organizational-only packages
(constitution I).

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

No constitution violations; no complexity justification required.
