# Tasks

## 1. Diff the squash commit against its first parent

Kind: other. Reads: `.github/workflows/recursive-hardening.yml`, `github/repository.yaml`, `tests/test_workflow_contracts.py`. Changes: `.github/workflows/recursive-hardening.yml`.

- [ ] 1.1 In `.github/workflows/recursive-hardening.yml`, edit the step `Audit Self-Hardening in Diff`. Remove the `BASE_SHA` and `COMMITS` env entries. Start the run block with `set -euo pipefail`. Replace the comment block with the squash-only policy of `github/repository.yaml` and the first-parent reason. Run `git fetch --quiet origin "${MERGE_SHA}"` with no depth limit. Remove the `git merge-base --is-ancestor` call and its `if`. Write `git diff "${MERGE_SHA}^1" "${MERGE_SHA}" > /tmp/pr_diff.patch`. Keep the empty-diff check and the exit code 3 handling, so that the emptiness test in `tests/test_workflow_contracts.py` still passes
  - Verification: `$ uv run devops ci --check --only actionlint,zizmor` passes

## Criteria

- Group 1: The diff of the audit holds only the changes of the merged pull request, also for a pull request with more than one commit.
- Group 1: A failed `git` command fails the job.
- Group 1: `actionlint` and `zizmor` report no finding on the workflow.
