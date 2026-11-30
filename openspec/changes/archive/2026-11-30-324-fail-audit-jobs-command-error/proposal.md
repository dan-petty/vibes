# Proposal: #324

## Why

Two audit workflows give a wrong result when a command fails (#324). `recursive-hardening.yml` reads each non-zero exit code of `tools/project_tooling.py` as a missing guardrail, so a crash opens an issue that is not correct and the job stays green. `pr-sentinel.yml` ignores a failed `git diff`, so it audits an empty file list and adds the label `certified-by-sentinel`. It also posts the violation comment for each failure, and a failed run keeps the label of an earlier run.

## What Changes

- `tools/project_tooling.py verify-hardening` exits 3, not 1, for a diff that does not comply.
- `recursive-hardening.yml` opens the issue only for exit code 3, fails on each other non-zero code, and does not ignore a failed `git fetch`.
- `pr-sentinel.yml` runs `git diff` as its own command with the pathspec `*.py`, posts the violation comment only when the sentinel prints its violation report, and removes the label `certified-by-sentinel` when the job fails or is cancelled.
- Both workflows set `persist-credentials: false` and a job timeout of 10 minutes. `pr-sentinel.yml` runs one concurrency group for each pull request.
- `CONTRIBUTING.md` says that a failed run removes the label.
- The change fits one pull request.

## Capabilities

- New: `audit-jobs`.

## Impact

A command error makes an audit job red. The names of the workflows and of the checks stay. A caller of `verify-hardening` that tests for exit code 1 must test for 3; `recursive-hardening.yml` is the only caller in the repository.

## Feasibility

Confirmed with commands on `main` at `fefbacb`, with Python 3.15.2 and bash:

- `verify-hardening` exits 1 for a diff that does not comply, for a diff file that does not exist and for a diff that is not UTF-8.
- The `run:` block of the changed-files step ends with status 0 and an empty list for a base ref that does not exist.
- The sentinel exits 1 on a `RecursionError` and prints no violation report. `xargs` ends with 123 for that crash and for a violation.
- The repository is public, and an anonymous `git fetch` of a merge commit succeeds, so the checkout needs no stored token.

Not confirmed with a command: a job that passes `timeout-minutes` ends as cancelled, so a step with `if: failure()` does not run and a step with `if: cancelled()` runs. The source is a public report (PicnicSupermarket/error-prone-support#2419). The condition `failure() || cancelled()` is correct for each result.

## Existing Tool Considered

The change uses the exit status of the shell, the pathspec of Git and the `concurrency` and `timeout-minutes` keys of GitHub Actions. actions/github-script, which the workflows already pin, removes the label. The change adds no dependency. It deletes the `grep` filter, the two `|| true` guards of these commands and the step output `total_violations`.
