# Design

## Decisions

- **Exit code 3 is the verdict of the hardening audit.** Python exits 1 on a crash and argparse exits 2 on a usage error, so a verdict with one of these codes cannot be told from a failed command.
- **The violation report of the sentinel decides the comment.** The sentinel exits 1 for a violation and for a crash. It prints the line that holds `architectural invariant violation(s):` on standard output only for violations, and a traceback goes to standard error. If the text of that line changes, the job still fails, and only the comment is absent.
- **One `git diff` command with the pathspec `*.py` selects the files.** It needs no pipe and no guard, so `bash -e` stops the step on its failure.
- **The label step lists the labels before it removes one.** The removal of an absent label is an API error.
- **The label step also runs on a cancelled job.** A job that passes its timeout ends as cancelled. A run that a newer run cancels removes the label, and the newer run adds it again if it passes.

## Rejected alternatives

- **A separate violation exit code in the sentinel.** It changes the command line contract of an exhibit that the pre-commit hook, `ci.yml` and the tests of the exhibit run, and `xargs` replaces each code from 1 to 125 with 123.
- **`git diff` into one file, then `grep` into a second file.** `grep` exits 1 when no line matches, so the step needs a guard again.
- **Remove the label and catch the 404 response.** A handler for one status code is more code than the list call, and it can hide a different error.
- **Tests that read the workflow files for these keys.** `actionlint`, `zizmor` and a run on GitHub prove a workflow.
