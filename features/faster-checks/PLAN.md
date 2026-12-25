# Run each test once in the pull request check

Status: Complete

## Outcome + scope

The pull request check runs each test once instead of two or three times, and the second type check runs beside the tests. The settings name the folder of the shared screen parts, so parts in it no longer count as old findings. Non-goals: fewer tests, a change to the product.

## Sources + coverage

Sources: N/A — the owner's request for faster checks is the only source.
Deliverables: None

## Repository context

Owners: `hard-eng.gates.json` (gates and settings), `hard-eng.debt.json` (record of the old findings).
Same cause: N/A — no bug. The three gates came from the time before the native `tests` gate.
Single source: the gate `tests` is the only one that runs `tests/`.

## Decisions + authorization

Blockers: None
Handoff: Approval
Authority: The owner asked on 25 December 2026 for faster checks in every project and for no tests of low value.

## Acceptance + steps

- [x] The gate `tests` collects every test of the three removed gates → N/A — both collections were compared, 178 test names each.
- [x] A fault in the search still stops the check → N/A — three planted faults, see Verification.

## Baseline + execution

Result: Passed
Evidence: In the run of 25 December, 10:14 UTC, `tests` took 165 s and ran all 178 tests. `legacy-tests` then ran the same 178 in 54 s. `legacy-retrieval-eval` (50 s) and `legacy-graph-eval` (8 s) ran one test each, both a third time. `legacy-types` ran alone for 36 s.
Execution: Single builder.

## Risks + recovery

The removed gates ran the tests one after the other in one process, and `tests` splits them over processes. A fault that shows only in one process is no longer looked for. Recovery: revert the commit. `make eval-t2ragbench-100` and `make eval-graph` stay for a run by hand.

## ux_reference

N/A — check settings with no visual surface.

## Verification

Result: Passed
Evidence: All gates passed in the run of 19:36 UTC in 7 minutes; it stopped only on the status of this plan. With the graph search made to find nothing, `tests` fails on the graph eval. With the whole search made to return nothing, it fails on all three evals. With only the meaning search switched off, the evals pass before and after this change.
E2E: N/A — no product code changes.
Real service: N/A — no changed code calls an outside service.
Retro: No repeated failure.

Delivery target: Merge
Delivery: Pending — PR checks green, merge. A merge publishes nothing.
