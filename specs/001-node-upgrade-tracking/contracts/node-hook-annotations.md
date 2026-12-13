# Contract: Node Hook Annotations

Feature: `001-node-upgrade-tracking` | Date: 2026-12-13

The hook contract for a node's pre- and post-upgrade work is expressed as
annotations on the `corev1.Node`. This is a migration (not an invention) of the
annotation triple the codebase already uses for machine-plan Secrets — see
`research.md` R3.

## Annotation keys

All keys live under the existing `management.harvesterhci.io/` prefix
(`AnnotationPrefix` in `pkg/upgradeplan/constant.go`).

| Role | Key (name) | Written by | Read by | Value |
|------|-----------|-----------|---------|-------|
| Pre definition | `node-upgrade-pre-hook` | Operator or toolkit | Reconciler | Hook payload (see Format). |
| Post definition | `node-upgrade-post-hook` | Operator or toolkit | Reconciler | Hook payload. |
| Trigger | `node-upgrade-trigger` | NodeUpgradePhase (or operator) | Reconciler | `pre` \| `post` |
| Completion marker | `node-upgrade-hook-completed` | Reconciler | Reconciler (dedupe) | Last-satisfied trigger value, e.g. `pre@<up>` |

Exact final key strings are confirmed in `pkg/upgradeplan/constant.go` additions; this document defines the roles and the equality
semantics.

## Trigger/completion equality semantics (idempotency)

The reconciler creates a hook Job for a node **iff**:

```
trigger = node.annotations["node-upgrade-trigger"]
def     = node.annotations["node-upgrade-pre-hook" | "node-upgrade-post-hook"]
done    = node.annotations["node-upgrade-hook-completed"]

trigger != "" &&
trigger != done &&
def != ""
```

Then it writes `done = trigger` (atomic patch, same equality-guard pattern as
`handlePreDrain`/`handlePostDrain` in `secret_controller.go`). Because
`trigger == done` is a no-op, setting the trigger any number of times (including
across controller restarts, SC-004/FR-008) yields exactly one Job per distinct
trigger value. A changed trigger value (new hook payload) is a distinct value
and therefore launches exactly one new Job (spec Story 3 #2).

## Format (value)

Default (R3): **image + command**, for auditability and to avoid inline-script
persistence:

```text
<image>:::arg1:::arg2  →  image: <image>, command: [arg1, arg2, ...]
```

- No `:::` → value is treated as a single command argument and a default image
  (the toolkit image) is used.
- The value is opaque to the operator; the reconciler never parses beyond the
  `:::` split.
- Inline-script (base64) alternative is out of scope (see R3 alternatives);
  revisit if a structured payload is required.

## Scope

- Node-scoped only: applies to that Node (FR-005).
- Pre hook failure blocks that node's upgrade leg (FR-006).
- Post hook failure is recorded, does not roll back (FR-007).
- Nodes without a definition run the upgrade leg with no hook Jobs (spec Story 2 #4).

## Compatibility

- Old-flow plans (no `upgrade-flow` marker, R4) are unaffected; their
  pre/post-drain hooks remain on the machine-plan Secret annotations
  (`rke.cattle.io/pre-drain` / `rke.cattle.io/post-drain`), and the
  completion-copy behavior in `secret_controller.go` is retained for those
  plans only.
- New annotation keys are additive; existing keys are unchanged, so the
  contract does not break any current consumer (constitution I).
