# Quickstart: Validate Node-Centric Upgrade Tracking & Hooks

Feature: `001-node-upgrade-tracking` | Date: 2026-12-13

This is a **run/validation** guide, not implementation. It describes how to
exercise the feature end-to-end once implemented. Full code lives in
`tasks.md` / the implementation phase.

## Prerequisites

- `make envtest` / `make setup-envtest` (unit tests run under
  controller-runtime envtest).
- For e2e: a Kind cluster with a minimal Harvester-shaped workload (see
  `test/e2e/`). No external Harvester service required for unit tests.
- A toolkit image to deploy (or `docker build` locally).
- `kubectl` 1.33+ and `helm`.

## 1. Unit / envtest (fast, CI gate)

```bash
make test
```

Expected: all existing `pkg/upgradeplan/*_test.go` and
`internal/controller/*_test.go` suites pass, plus the new suites added under
the same packages covering:
- per-node `components.rke2/ os` state transitions from `NotStarted` through
  `Succeeded`/`Failed` (data-model invariants 1–6).
- hook Job creation on trigger-annotation change; **no** Job when trigger ==
  completion (SC-004, FR-008).
- `runMultiNode` no longer calling `ensureClusterPatched` and not patching the
  `fleet-local/local` provisioning Cluster (FR-003).
- pre-hook failure blocking the node upgrade leg (FR-006); post-hook failure
  recorded without rollback (FR-007).
- re-drive skipping nodes already at target (FR-010).

## 2. E2E on Kind (behavioral)

```bash
make test-e2e
```

Expected: the new Ginkgo scenarios under `test/e2e/` cover at least:
- a multi-node upgrade reaches `Succeeded` with every node showing a final
  `components.rke2 / os.phase` (SC-001).
- a node with a failing pre-hook does not begin its upgrade leg (SC-005, FR-006).
- the same trigger set twice yields exactly one hook Job (SC-004).
- a retry after a failure does not re-upgrade any node already at target
  (FR-010 / SC-003).

## 3. Manual happy path (if a real cluster is available)

```bash
# 001 deploy toolkit + a target version CR per Harvester docs (existing flow)
kubectl -n harvester-system get version

# 002 create an UpgradePlan
cat <<EOF | kubectl apply -f -
apiVersion: management.harvesterhci.io/v1beta1
kind: UpgradePlan
metadata:
  generateName: hvst-upgrade-
spec:
  version: master-head
EOF

# 003 watch per-node detail (the new contract)
kubectl get upgradeplan -o yaml | yq '.items[0].status.nodeUpgradeStatuses'

# 004 set a pre-upgrade hook on one node and re-trigger
kubectl annotate node <node> \
  management.harvesterhci.io/node-upgrade-pre-hook="<image>:" \
  management.harvesterhci.io/node-upgrade-trigger=pre --overwrite
kubectl get jobs -n harvester-system -l management.harvesterhci.io/component=node-upgrade
```

Expected outcomes (see `contracts/*` for exact key/value forms):
- Each target node shows pre-upgrade-hook ran, then `components.rke2.phase` and
  `components.os.phase` progress to `Succeeded`, then post-upgrade-hook, then
  the plan advances (SC-001, SC-002).
- The failing pre-hook node is marked failed with a `reason` naming the hook,
  and the other nodes continue (SC-005 isolation; FR-009 plan not "succeeded"
  while any node is non-terminal).
- No writes to `fleet-local/local` `provisioning.cattle.io/v1` Cluster during
  the node-upgrade phase (FR-003 — verify via audit log or by confirming the
  object's `spec.provisionGeneration` is unchanged).

## 4. Failure & recovery

- **Kill the toolkit controller mid-plan**, then restart: expect no re-driven
  node that was already at target (FR-010) and the phase to resume where it
  left off (constitution II).
- **Fail the post-upgrade hook**: node's `postUpgradeHook.reason` is set, the
  node is not re-upgraded, and the plan can proceed (FR-007).

## Reference

- Per-node status contract: [contracts/upgradeplan-status.md](./contracts/upgradeplan-status.md)
- Hook annotation contract: [contracts/node-hook-annotations.md](./contracts/node-hook-annotations.md)
- Data model & invariants: [data-model.md](./data-model.md)
- Rationale for mechanism choices: [research.md](./research.md)
