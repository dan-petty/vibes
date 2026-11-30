# Design

## Decisions

- **Exit code 3 is the verdict of the hardening audit.** Python exits 1 on a crash and argparse exits 2 on a usage error, so a verdict with one of these codes cannot be told from a failed command.
- **The violation report of the sentinel decides the comment.** The sentinel exits 1 for a violation and for a crash. It prints the line that holds `architectural invariant violation(s):` on standard output only for violations, and a traceback goes to standard error. If the text of that line changes, the job still fails, and only the comment is absent.
- **One `git diff` command selects the files.** It needs no pipe and no guard, so `bash -e` stops the step on its failure. The pathspec `*.py` selects the Python files and `--diff-filter=d` leaves out the deleted files.
- **A file name is data.** `-z` and `xargs -0` keep each name as it is, and `--` ends the options of the sentinel. Without them Git quotes a non-ASCII name, which no file has, and a name that starts with `-` can disable a rule.
- **The first step removes the label.** The last step adds it only after a passed audit. Thus no condition must list the ways in which a job does not pass: after this step, a failure, a cancellation, a timeout and a lost runner all leave no label. The label is also absent while the audit runs. A job that ends before this step is complete can keep the label. If a newer run ends it, the newer run removes the label.
- **The label step lists the labels before it removes one.** The removal of an absent label is an API error.

## Rejected alternatives

- **A separate violation exit code in the sentinel.** It changes the command line contract of an exhibit that the pre-commit hook, `ci.yml` and the tests of the exhibit run, and `xargs` replaces each code from 1 to 125 with 123.
- **`git diff` into one file, then `grep` into a second file.** `grep` exits 1 when no line matches, so the step needs a guard again.
- **Remove the label in a step with `if: failure() || cancelled()`.** The label then certifies the new commit until the audit ends, and a run whose runner is lost keeps it.
- **Remove the label and catch the 404 response.** A handler for one status code is more code than the list call, and it can hide a different error.
- **Tests that read the workflow files for these keys.** `actionlint`, `zizmor` and a run on GitHub prove a workflow.
