# Tasks

## 1. A separate exit code for the hardening verdict

Kind: behavior. Reads: `tools/project_tooling.py`, `tests/test_project_tooling.py`. Changes: both files.

- [x] 1.1 Add tests that expect exit code 3 for a diff that does not comply, and exit code 1 for a diff file that does not exist and for a diff that is not UTF-8
  - Verification: `$ pytest -q tests/test_project_tooling.py`
- [x] 1.2 Return `EXIT_NON_COMPLIANT` (3) from `main` for a diff that does not comply
  - Verification: `$ pytest -q tests/test_project_tooling.py`

## 2. The audit workflows

Kind: other. Reads and changes: `.github/workflows/recursive-hardening.yml`, `.github/workflows/pr-sentinel.yml`, `CONTRIBUTING.md`.

- [x] 2.1 In `recursive-hardening.yml`, set `hardening_failed` only for exit code 3, fail on each other non-zero code, remove the guard and the error redirect of `git fetch`, and set `persist-credentials: false` and a job timeout
  - Verification: `$ actionlint .github/workflows/recursive-hardening.yml`
- [x] 2.2 In `pr-sentinel.yml`, run `git diff` as its own command, audit each added or changed Python file by its name, post the violation comment only for a violation report, remove the label before the audit, and set `persist-credentials: false`, a job timeout and a concurrency group
  - Verification: `$ actionlint .github/workflows/pr-sentinel.yml`
- [x] 2.3 Say in `CONTRIBUTING.md` that each run removes the label first
  - Verification: `$ python tools/docs_validator.py --strict`
- [x] 2.4 Check the two workflows and the workflow contracts
  - Verification: `$ zizmor --offline .github/workflows/pr-sentinel.yml .github/workflows/recursive-hardening.yml` and `$ pytest -q tests/test_workflow_contracts.py`

## Criteria

- Group 1: a diff that does not comply exits 3, and a command error does not.
- Group 2: `actionlint` and `zizmor` report no finding on the two workflows.

## Workflow follow-up

- Pending a person: after the merge, merge one pull request with the label `needs-guardrail` and confirm that the run of the hardening workflow is correct.
