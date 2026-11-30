# Design

## Decisions

- **One gate job reports for `ci.yml`.** `CI gate` runs with `if: always()` and needs `code-scanning` and `certify`. Each of the two runs on each event, so the gate allows no skip. A failed or cancelled leg of the `certify` matrix fails the gate. The job holds no permission.
- **A run that is not for a pull request gets a concurrency group of its own.** The group holds the pull request number, and `github.run_id` for a push or a manual run. GitHub also cancels a pending run of a shared group, so a shared group for `main` loses the run of a commit.
- **`package.json` stays at the repository root.** `tools/verify_mermaid.mjs` and the exclusion of `node_modules` in the instruments need no change.
- **The majors stay `mermaid` 11 and `jsdom` 30.** The change locks the packages that the gate installs today.
- **`npm ci --ignore-scripts`.** No locked package has an install script, and a later one does not run without a decision.
- **`rebaseWhen` is set in `.github/renovate.json`.** The strict policy is a fact of this repository, and the shared preset serves more repositories. The repository value replaces the preset value.
- **The timeouts are far above the measured times.** They stop a job that hangs. They do not gate speed. The limit of `fuzz.yml` also covers a manual run with more cases.

## Rejected alternatives

- **Pin the two versions on the `npm install` line.** The transitive packages stay free to change, and `zizmor` still reports `adhoc-packages`.
- **Move to `mermaid` 12 in this change.** `npm audit` shows that the fix of GHSA-238p-pmpm-9mq7 needs it. A new major changes the parser of the render gate, so it gets its own pull request.
- **Add `actions/setup-node`.** The Node.js 24.22.3 of the runner image meets the range of `jsdom` 30, and the old step used the same runtime.
- **A concurrency group for each branch with a conditional cancel.** A third push to `main` cancels the pending run of the second push.
- **Require the job `certify` in the ruleset.** Its check name changes with the Python matrix, and the Copier validator of `required_checks` refuses the `&` in that name.
- **Keep or enable `codeql.yml`.** Default setup is configured, and GitHub does not process the CodeQL results of an advanced workflow while default setup is configured.
- **Edit `github/repository.yaml` by hand.** The template owns the file. `copier update --data` writes it from the answer.
