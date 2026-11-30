# Tasks

## 1. Harden the jobs

Kind: other.

- [x] 1.1 Set `persist-credentials: false` on the checkouts of `ci.yml` and `fuzz.yml`, add a timeout to each job and add the concurrency group of `ci.yml`
  - Verification: `$ zizmor --offline .github/workflows/ci.yml .github/workflows/fuzz.yml` reports no finding

## 2. Lock the Node packages

Kind: other.

- [x] 2.1 Add `package.json` and `package-lock.json`, stop ignoring the lock file and call `npm ci --ignore-scripts` in `ci.yml`
  - Verification: `$ npm ci --ignore-scripts && node tools/verify_mermaid.mjs .` exits 0
- [x] 2.2 Name the manifest and the new command in `AGENTS.md`, `CONTRIBUTING.md`, `README.md` and `tools/verify_mermaid.mjs`
  - Verification: `$ python tools/docs_validator.py --strict` exits 0

## 3. Delete the CodeQL workflow

Kind: other.

- [x] 3.1 Delete `codeql.yml` and its two entries in `README.md`
  - Verification: `$ pytest -q tests/test_workflow_contracts.py` passes

## 4. Add the gate job

Kind: other.

- [x] 4.1 Add the job `CI gate` to `ci.yml`
  - Verification: `$ actionlint` reports no finding
- [x] 4.2 Run `uvx copier@9.19.1 update --vcs-ref=:current: --data required_checks='CI gate' --skip-answered --defaults`
  - Verification: `$ uvx copier@9.19.1 update --vcs-ref=:current: --skip-answered --defaults && git diff --exit-code` exits 0 on a clean tree

## 5. Rebase the Renovate branches

Kind: other.

- [x] 5.1 Set `rebaseWhen` to `behind-base-branch` in `.github/renovate.json`
  - Verification: `$ python -m json.tool .github/renovate.json` parses the file and shows `rebaseWhen`

- Pending a person: run `renovate-config-validator --strict .github/renovate.json`.

## Workflow follow-up

- Pending a person: see the check `CI gate` pass on the pull request and on `main`, then add `CI gate` to the required checks of the ruleset `main`. Keep `strict_required_status_checks_policy: true`.
