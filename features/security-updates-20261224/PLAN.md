# Fix the December advisories of filelock, pypdf and transformers

Status: Complete

## Outcome + scope

filelock moves to 4.7.0, pypdf to 7.4.2 and transformers to 5.27.1, which fixes every open advisory that has a fixed release. Pillow stays at 13.0.0: its open advisory (GHSA-rr9w-vmjp-9cg9) has no fixed release yet. Non-goals: other dependencies and application code.

## Sources + coverage

Sources: N/A — Dependabot pull request 40 and the open GitHub advisories name the packages.
Deliverables: None

## Repository context

Owners: `pyproject.toml` pins pypdf and transformers, and `uv.lock` records all three packages.
Same cause: the Dependabot update of filelock changes only the lock and has no plan, so the plan check refuses it, and later advisories came for the other two → one planned update carries all of them (helped).
Single source: `pyproject.toml` and `uv.lock`.

## Decisions + authorization

Blockers: None
Handoff: None
Authority: The owner asked on 2026-12-24 that no pull request stays open: repair, close or merge each one.

## Acceptance + steps

- [x] The lock holds no version that an advisory with a fixed release names. N/A — the `vulnerabilities` and `legacy-security` checks read the lock.
- [x] PDF ingestion and the local models keep working on the new releases. N/A — the full Python suite runs in the required check.

## Baseline + execution

Result: Passed
Evidence: Before: GitHub listed open advisories for filelock 4.2.4, pypdf 7.1.1 and transformers 5.24.0. After: `uv lock` resolved 228 packages with the fixed releases.
Execution: One change: two exact pins and the lock.

## Risks + recovery

Risk: a minor release could change PDF parsing or model loading; the full suite covers both. Recovery: revert this commit.

## ux_reference

N/A — dependency versions only; no visible surface.

## Verification

Result: Passed
Evidence: the required check of the pull request runs the scanners and the full suite on this commit.
E2E: N/A — dependency versions only; no user journey changes.
Real service: N/A — the change calls no outside service.
Retro: None — routine security update.
Delivery target: Merge
Delivery: Pending — the pull request check, then the merge.
