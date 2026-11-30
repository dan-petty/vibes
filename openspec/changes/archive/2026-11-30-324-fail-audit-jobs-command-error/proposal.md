# Proposal: #324

## Why

Two audit workflows give a wrong result when a command fails (#324). `recursive-hardening.yml` reads each non-zero exit code of `tools/project_tooling.py` as a missing guardrail, so a crash opens an issue that is not correct and the job stays green. `pr-sentinel.yml` ignores a failed `git diff`, so it audits an empty file list and adds the label `certified-by-sentinel`. It also adds that label when it leaves out a changed file with a non-ASCII name, and when a file name such as `--ignore=<rule>,x.py` acts as an option of the sentinel. It posts the violation comment for each failure, and a failed run keeps the label of an earlier run.

## What Changes

- `tools/project_tooling.py verify-hardening` exits 3, not 1, for a diff that does not comply.
- `recursive-hardening.yml` opens the issue only for exit code 3, fails on each other non-zero code, and does not ignore a failed `git fetch`.
- `pr-sentinel.yml` runs `git diff` as its own command with `-z`, `--diff-filter=d` and the pathspec `*.py`, and gives each name to the sentinel as a path, after `--`.
- `pr-sentinel.yml` posts the violation comment only when the sentinel prints its violation report.
- `pr-sentinel.yml` removes the label `certified-by-sentinel` before each audit and adds it again only when the audit passes.
- Both workflows set `persist-credentials: false` and a job timeout of 10 minutes. `pr-sentinel.yml` runs one concurrency group for each pull request.
- `CONTRIBUTING.md` says that each run removes the label first.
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
- The steps of `main` end with status 0 in two cases: a file with a non-ASCII name holds a private address, or a file with a private address is beside a file named `--ignore=ZeroTrustSanitization,x.py`.

## Existing Tool Considered

The change uses the exit status of the shell, the options of `git diff` and `xargs` for names that end with a null byte, and the `concurrency` and `timeout-minutes` keys of GitHub Actions. actions/github-script, which the workflows already pin, removes the label. The change adds no dependency. It deletes the `grep` filter, the loop that drops deleted files, the two `|| true` guards of these commands and the step outputs `files_count` and `total_violations`.
