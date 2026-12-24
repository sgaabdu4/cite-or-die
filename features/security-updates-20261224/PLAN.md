# Fix the December advisories and update the outdated packages

Status: Complete

## Outcome + scope

filelock moves to 4.7.0, pypdf to 7.4.2 and transformers to 5.27.1, which fixes every open advisory that has a fixed release. Pillow 13.0.0 has an advisory (GHSA-rr9w-vmjp-9cg9) with no fixed release, so it leaves the lock: only `reportlab` needed it, and `reportlab` only wrote five small test PDFs. `pypdf`, already a dependency, writes them now. Every other outdated direct Python package moves to its newest release, and so do `playwright` and `@types/bun` of the demo recorder. `cryptography` stays at 50.0.2 with a hold that ends on 2027-01-07, because the newest `presidio-anonymizer` needs a version below 51. Non-goal: application code.

## Sources + coverage

Sources: N/A — Dependabot pull request 40 and the open GitHub advisories name the first three packages; the `freshness` and `legacy-security` checks of pull request 41 name the rest.
Deliverables: None

## Repository context

Owners: `pyproject.toml` pins pypdf and transformers, and `uv.lock` records every package. `tests/adversarial/gen_adversarial_pdfs.py` was the only user of `reportlab`. `hard-eng.gates.json` holds the freshness settings. `scripts/record_demo/package.json` owns the two demo packages.
Same cause: the Dependabot update of filelock changes only the lock and has no plan, so the plan check refuses it, and later advisories came for the other two → one planned update carries all of them (helped).
Single source: `pyproject.toml` and `uv.lock`.

## Decisions + authorization

Blockers: None
Handoff: None
Authority: The owner asked on 2026-12-24 that no pull request stays open: repair, close or merge each one.

## Acceptance + steps

- [x] The lock holds no version that an advisory with a fixed release names. N/A — the `vulnerabilities` and `legacy-security` checks read the lock.
- [x] No installed package has a known advisory. N/A — the `legacy-security` check audits the installed packages.
- [x] The five adversarial PDFs carry the exact payload characters and are still blocked. N/A — `tests/adversarial/test_phase5_adversarial.py` covers each file.
- [x] PDF ingestion and the local models keep working on the new releases. N/A — the full Python suite covers PDF ingestion. It replaces the model libraries with fakes, so the guard, rerank and embedding classes were run once by hand on the new releases with tiny random models.

## Baseline + execution

Result: Passed
Evidence: Before: GitHub listed open advisories for filelock 4.2.4, pypdf 7.1.1 and transformers 5.24.0. `pip-audit` named Pillow 13.0.0, and `freshness` named 25 Python and 2 demo packages. After: `pip-audit` finds no known vulnerability, `freshness` finds nothing outdated beside the held package, and the full suite, the type checks and the demo recorder tests pass. The old PDFs held a black square in place of each Cyrillic, zero-width and right-to-left character; the new ones hold the real characters.
Execution: One change: the version pins, both locks, the test PDF generator with its five files, and one dated hold.

## Risks + recovery

Risk: a minor release could change PDF parsing or model loading; the suite covers the first, and a run by hand with tiny models covered the second. The hold ends by itself on 2027-01-07 and the check asks again. Recovery: revert this commit.

## ux_reference

N/A — dependency versions and test files only; no visible surface.

## Verification

Result: Passed
Evidence: the required check of the pull request runs the scanners and the full suite on this commit.
E2E: N/A — dependency versions and test files only; no user journey changes.
Real service: N/A — the change calls no outside service.
Retro: None — routine security update.
Delivery target: Merge
Delivery: Pending — the pull request check, then the merge.
