# Design

## Decisions

- **The call is a job of `ci.yml`.** A job can need only a job of its own workflow, so `CI gate` covers the lint only when the call is in `ci.yml`.
- **The pin is the commit of a release tag, with the tag in a comment.** This is the form that the library documents and that Renovate updates. `v0.4.0` is the newest release.
- **The job grants `contents: read` and nothing more.** The called job checks out the repository, and a called workflow cannot raise the permissions of its caller.
- **No `runs-on` input.** The default of `lint.yml` is the GitHub-hosted runner `ubuntu-26.04`.
- **`CI gate` allows no skip.** The call has no condition and runs on each event of `ci.yml`.
- **The `Tool` cell of the gate table holds the path of the called workflow.** `tests/test_gate_manifest.py` takes the file name `lint.yml` from that path and finds it in the `uses` line of the call. No comment of `ci.yml` names the file.
- **No new test.** `actionlint`, `zizmor` and a run on GitHub prove a workflow.

## Rejected alternatives

- **Keep the `curl` step and add the same steps for `zizmor`.** The repository then holds two versions and two checksums that Renovate does not update.
- **`zizmorcore/zizmor-action` beside the `curl` step.** The action covers only `zizmor`.
- **A caller workflow of its own.** `CI gate` cannot need a job of another workflow, so the gate does not cover the lint.
