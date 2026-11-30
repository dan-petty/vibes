# Tasks

## 1. Call the shared lint

Kind: other.

- [x] 1.1 Add the job `Workflows` to `ci.yml` and add it to the `needs` of `CI gate`
  - Verification: `$ actionlint` reports no finding
- [x] 1.2 Delete the `curl` step that installs `actionlint` from the job `certify`
  - Verification: `$ zizmor --offline .github/` reports no finding

## 2. Name the new tool in the documents

Kind: other.

- [x] 2.1 Name the called workflow in the quality gate table of `CONTRIBUTING.md`
  - Verification: `$ pytest -q tests/test_gate_manifest.py` passes
- [x] 2.2 Correct the sentence of `AGENTS.md` about Renovate and `actionlint`
  - Verification: `$ python tools/docs_validator.py --strict` exits 0

## Workflow follow-up

- Pending a person: add `CI gate` to the required checks of the ruleset `main` (#330). The workflow lint is then required through it.
