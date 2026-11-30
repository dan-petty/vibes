# Proposal

## Why

Issue #327: the audit step of the hardening workflow can diff a range that holds earlier pull requests, so an AGENTS.md line of another pull request can pass the audit, and a hidden git error can select the wrong range.

## What Changes

- Edit `.github/workflows/recursive-hardening.yml`: compute the diff with `git diff "${MERGE_SHA}^1" "${MERGE_SHA}"` and remove `BASE_SHA`, `COMMITS`, the `git merge-base --is-ancestor` call and `--depth` from the step.
- Start the run block of the audit step with `set -euo pipefail` so that a failed git command fails the job.
- Replace the comment that says `allow_rebase_merge` is enabled with the squash-only merge policy and the first-parent reason.
- The change has no spec delta: the only changed path is a workflow under `.github/workflows/`, and `skip_specs` is true. The base requirement of `audit-jobs` for the hardening workflow already demands that a failed git command fails the job. The proof is `uv run devops ci --check --only actionlint,zizmor`.
- The change fits one pull request.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None.

## Impact

- Code: `.github/workflows/recursive-hardening.yml`

## Feasibility

- Premise confirmed with the probes: "The path `.github/workflows/recursive-hardening.yml` is a file of the staging commit." and "The path `github/repository.yaml` is a file of the staging commit."
- `search_code` for `merge-base --is-ancestor` in `.github/workflows` returned one hit: `.github/workflows/recursive-hardening.yml:72:` with the text `if git merge-base --is-ancestor "${BASE_SHA}" "${MERGE_SHA}" 2>/dev/null; then`. It confirms the defect of point 3 of the issue.
- The workflow in the context shows that the step uses `BASE_SHA`, `COMMITS`, `git fetch --quiet --depth=$((COMMITS + 2))` and a comment that says `allow_rebase_merge` is enabled. The callers answer of the context lists `github/repository.yaml` as a holder of `allow_rebase_merge`, so the repository setting file exists.
- The context shows `tests/test_workflow_contracts.py` as the test of `MERGE_SHA`. The new step keeps the check `[ ! -s /tmp/pr_diff.patch ]`, so the emptiness contract keeps passing. This was not run in this plan.
- The base requirement `The hardening workflow opens an issue only for the verdict` of `audit-jobs` already says that a failed `git fetch` and each other non-zero exit code of the audit fail the job. The change touches only a workflow, so it has no spec delta.
- No constant is relied on. The step calls no function that needs a checkout, a client or a network at plan time. At run time the workflow needs a checkout of the repository with `fetch-depth: 0` and a network to fetch `MERGE_SHA` from origin.
- First check at implementation: `uv run devops ci --check --only actionlint,zizmor`. Programs `actionlint` and `zizmor` are in the runner image, and the failure class is `lint`. No new program is introduced. The live behavior needs GitHub and a network, and a person checks it with `gh run view <run-id> --log`; `gh` is in the runner image.
- Not checked: whether `git fetch` with `--depth` makes a full clone shallow. The plan removes the depth limit, so the question does not arise.

## Existing Tool Considered

No open, maintained tool covers this need. The alternatives check in the issue body found only linters and a changed-files action, and none computes a first-parent diff. The change edits one workflow step and deletes the BASE_SHA and COMMITS logic of that step. Cost: about 15k tokens and 1 hour.

## Dependencies

None.
