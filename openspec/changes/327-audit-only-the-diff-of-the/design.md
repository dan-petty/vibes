# Design

## Decisions

- **Diff `${MERGE_SHA}^1` to `${MERGE_SHA}`.**: The repository permits only squash merges, so the first parent of the squash commit is the base tip before the merge and the range holds only the pull request.
- **Start the run block with `set -euo pipefail` and remove `2>/dev/null` and the `if` around `git merge-base`.**: A non-zero git command then stops the step and fails the job instead of selecting another range.
- **Keep the fetch of `MERGE_SHA` and remove `--depth`.**: The checkout uses `fetch-depth: 0`, so a depth limit is not necessary.
- **Keep the status handling of `verify-hardening`: exit 3 sets `hardening_failed`, each other code fails the job.**: The base requirement already demands it and the change must not break it.
- **Replace the comment about `allow_rebase_merge` with the squash-only policy.**: The repository sets `allow_rebase_merge` to false, so the old comment is false.
- **Make no spec delta.**: Only a workflow under `.github/workflows/` changes, and the base requirement of `audit-jobs` already covers the failure handling.

## Rejected alternatives

- **Diff from `pull_request.base.sha` to the merge commit.**: In pull request #318 `base.sha` is `668ce0b` and the parent of the merge commit is `6c1f5e3`, so the range `668ce0b..1f66cad` holds the change of #316.
- **Diff from `MERGE_SHA~COMMITS`.**: A squash merge adds one commit to main, so walking back `COMMITS` commits includes earlier pull requests. The setting `allow_rebase_merge` is false.
- **Keep `git merge-base --is-ancestor ... 2>/dev/null` in an `if`.**: The hit `.github/workflows/recursive-hardening.yml:72:` holds `2>/dev/null` in an `if`, which reads a command error as not an ancestor.
- **Test `$?` after each git command.**: It adds code for each command, and one missed check repeats the defect; `set -euo pipefail` covers all commands.
