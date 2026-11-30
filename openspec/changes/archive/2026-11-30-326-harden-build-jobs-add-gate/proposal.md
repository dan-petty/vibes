# Proposal: #326

## Why

The build workflows of this repository have gaps (#326). The checkouts of `ci.yml` and `fuzz.yml` keep the job token, their jobs have no time limit, and a new push leaves the older run of `ci.yml` in operation. The Mermaid render gate installs packages that no file locks. The disabled workflow `codeql.yml` stays in the tree and in `README.md`. No job gives one stable result that a ruleset can require. The shared Renovate preset rebases a pull request only after a conflict, and the ruleset of `main` has the strict required status checks policy.

## What Changes

- `ci.yml`: `persist-credentials: false` on both checkouts, a timeout on each job, and a concurrency group that cancels an older run only for a pull request.
- `ci.yml`: the render gate runs `npm ci --ignore-scripts` in place of `npm install --no-save mermaid@11 jsdom@30`.
- `ci.yml`: the new job `CI gate` needs `code-scanning` and `certify` and runs `re-actors/alls-green`. Each other job keeps its name.
- `fuzz.yml`: `persist-credentials: false` on the checkout and a timeout on the job.
- `package.json` and `package-lock.json` declare and lock `mermaid` 11 and `jsdom` 30. `.gitignore` stops ignoring `package-lock.json`.
- `codeql.yml` and its two entries in `README.md` are deleted. CodeQL default setup gives the CodeQL results.
- `.github/renovate.json` sets `rebaseWhen` to `behind-base-branch`.
- The Copier answer `required_checks` is `CI gate`. Copier writes `.copier-answers.yml` and `github/repository.yaml`.
- `AGENTS.md`, `CONTRIBUTING.md`, `README.md` and the header of `tools/verify_mermaid.mjs` agree with these files.
- The change alters no behavior that a consumer observes: it changes CI workflows, package manifests, settings files and documents. It sets `skip_specs: true`.
- The change fits one pull request.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None.

## Impact

- The live ruleset requires no check, so the new check blocks no pull request. A person adds `CI gate` to the ruleset.
- `github/repository.yaml` has `strict_required_status_checks_policy: false`, and the live ruleset has `true`. An apply of the ruleset from that file turns the strict policy off.
- Renovate reads `package.json`. It proposes updates of `mermaid` and `jsdom`, and the shared preset adds lock file maintenance each Monday.
- A Renovate pull request that is behind `main` gets a rebase and a new CI run.
- `npm audit` reports 2 findings of low severity for the lock file: `katex` before 0.18.2 (GHSA-238p-pmpm-9mq7), which `mermaid` 11 installs. The render gate only parses the diagrams of this repository. The fix needs a new major version of `mermaid`.

## Feasibility

The premise holds on `main` at `fefbacb`:

- `grep` shows three calls of `actions/checkout` with no `persist-credentials` in `ci.yml` and `fuzz.yml`, and no `timeout-minutes` or `concurrency` in those files.
- `zizmor` 1.33.1 reports `artipacked` on each of the three checkouts and `adhoc-packages` on the `npm install` step.
- The Actions API reports `disabled_manually` for `codeql.yml`. The default setup API reports `configured`, and the code scanning API lists analyses of `dynamic/github-code-scanning/codeql` for the head of pull request #325.
- The ruleset API reports `strict_required_status_checks_policy: true` and no required check for the ruleset `main`.
- `renovate/base.json` of `dan-petty/infra` sets `rebaseWhen` to `conflicted`. The JSON schema of Renovate lists `behind-base-branch` as a value of `rebaseWhen`.
- The tag `v1.3.0` of `re-actors/alls-green` is the commit `b5b5b37504aa4183270bd3d855c52a67f212be35`.
- The runner image of `ubuntu-latest` (ubuntu-26.04, 20261122.9) has Node.js 24.22.3. `jsdom` 30.1.3 needs `^22.22.2 || ^24.15.0 || >=26.0.0`.
- With npm 11.19.1 and Node.js 24.22.3, `npm ci --ignore-scripts` and then `node tools/verify_mermaid.mjs .` parse 227 diagrams with 0 failures, the count of CI run 46173401813 on `main`. No package of the lock file has an install script.
- The longest successful job in the last 40 runs took 44 seconds for `code-scanning` and 185 seconds for `certify`. The last 7 runs of `fuzz.yml` took 167 seconds at most.
- `tests/test_workflow_contracts.py` needs five workflow files, and five stay.
- `copier` 9.19.1 with `--vcs-ref=:current:` changes only `.copier-answers.yml` and `github/repository.yaml`.

## Existing Tool Considered

npm locks the packages, `re-actors/alls-green` (BSD-3-Clause) decides the result of the gate, Renovate rebases its branches, Copier writes the declaration and CodeQL default setup scans the code. The change builds no code. It deletes `.github/workflows/codeql.yml`.
