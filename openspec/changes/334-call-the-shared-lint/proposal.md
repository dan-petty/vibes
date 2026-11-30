# Proposal: #334

## Why

The workflow lint of `ci.yml` was a `curl` step of this repository (#334). The step held the version and the checksum of `actionlint`, and Renovate did not update them. No workflow ran `zizmor`. The library `dan-petty/github-workflows` has the reusable workflow `lint.yml`, which runs `actionlint`, `shellcheck` and `zizmor` at locked versions.

## What Changes

- `ci.yml`: the new job `Workflows` calls `lint.yml` at the commit of the release `v0.4.0` of the library and grants `contents: read`.
- `ci.yml`: `CI gate` also needs the job `workflows`.
- `ci.yml`: the `curl` step that installs and runs `actionlint` is deleted from the job `certify`.
- `CONTRIBUTING.md` names the called workflow as the tool of the gate `Workflow lint`. `tests/test_gate_manifest.py` then looks for that call in `ci.yml`.
- `AGENTS.md` says where the linter versions come from and that Renovate updates the pin.
- The change alters no behavior that a consumer observes: it changes a CI workflow and documents. It sets `skip_specs: true`.
- The change fits one pull request.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None.

## Impact

- A pull request gets the new check `Workflows / Lint`. `CI gate` needs it, so a ruleset that requires `CI gate` also requires the lint. The ruleset of `main` requires no check (#330).
- The gate now also fails for a finding of `zizmor` in `.github/` and for a finding of `shellcheck` in a `*.sh` file that git tracks. The repository tracks no such file.
- `actionlint` checks the shell of each `run` step with `shellcheck` 0.11.0 of the library, not with the one of the runner image. It also ignores the message that the label `ubuntu-26.04` is unknown.
- A new release of the library can bring new linter versions. Their findings then show on the Renovate pull request that moves the pin.

## Feasibility

The premise holds on `main` at `e840f49`:

- `ci.yml` lines 157 to 167 install `actionlint` 1.7.12 with `curl`. `git grep zizmor -- .github/workflows` finds no line.
- The newest release of the library is `v0.4.0`, the commit `7af43311163a85115014ed2cefa152470f5b1cce`. It holds `.github/workflows/lint.yml`, whose job `Lint` needs `contents: read`.
- `mise install --locked actionlint shellcheck zizmor` at that commit installs `actionlint` 1.7.12, `shellcheck` 0.11.0 and `zizmor` 1.33.1. With these, the three commands of `lint.yml` report no finding on this tree, before and after the change. `zizmor` reports 8 suppressed findings.
- The preset `renovate/base.json` of `dan-petty/infra` stops Renovate from moving a pin of the library only in `pr-title.yml` and `release.yml`. Renovate moved the same call of `lint.yml` in [dan-petty/dotfiles#31](https://github.com/dan-petty/dotfiles/pull/31).

## Existing Tool Considered

The reusable workflow `lint.yml` of `dan-petty/github-workflows` covers the need. The change builds no code. It deletes the `curl` step of `ci.yml` with its version and checksum variables.
