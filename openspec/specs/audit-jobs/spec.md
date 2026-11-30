# audit-jobs Specification

## Purpose

How the audit workflows `pr-sentinel.yml` and `recursive-hardening.yml` tell the verdict of an audit from a command that failed.

## Requirements

### Requirement: The hardening verdict has its own exit code
`tools/project_tooling.py verify-hardening` SHALL exit 0 for a diff that complies and 3 for a diff that does not comply. A command error SHALL NOT exit 3.

#### Scenario: A diff does not comply
- **WHEN** the command runs with `--is-defect` on a diff that adds no line to `AGENTS.md`
- **THEN** it exits 3

#### Scenario: A diff complies
- **WHEN** the command runs with `--is-defect` on a diff that adds an instruction line to `AGENTS.md`
- **THEN** it exits 0

#### Scenario: The diff cannot be read
- **WHEN** the command runs on a diff file that does not exist, or on a diff that is not UTF-8
- **THEN** it exits 1

### Requirement: The hardening workflow opens an issue only for the verdict
`recursive-hardening.yml` SHALL open the self-hardening issue only when `verify-hardening` exits 3. A failed `git fetch` and each other non-zero exit code of the audit SHALL fail the job.

#### Scenario: The workflow is validated
- **WHEN** a developer runs `actionlint .github/workflows/recursive-hardening.yml`
- **THEN** the command exits 0

#### Scenario: A merged pull request has no guardrail
- **WHEN** a person merges a pull request with the label `needs-guardrail` that adds no line to `AGENTS.md`
- **THEN** the run of the workflow is green, and one new issue names the pull request

### Requirement: A run that does not pass certifies nothing
`pr-sentinel.yml` SHALL run `git diff` as its own command, so that its failure fails the job. For a pull request from this repository, the first step of the job SHALL remove the label `certified-by-sentinel`, and only a passed audit SHALL add it again.

#### Scenario: The workflow is validated
- **WHEN** a developer runs `actionlint .github/workflows/pr-sentinel.yml`
- **THEN** the command exits 0

#### Scenario: A violation follows a certified commit
- **WHEN** a pull request with the label `certified-by-sentinel` gets a commit that holds an invariant violation
- **THEN** the job fails, and the pull request does not have the label

### Requirement: Each added or changed Python file is audited
`pr-sentinel.yml` SHALL give the sentinel each Python file that the pull request adds or changes, as a path, for each file name that Git accepts. A file name SHALL NOT act as an option of the sentinel.

#### Scenario: A file name is not ASCII
- **WHEN** a pull request adds a Python file with a non-ASCII name that holds an invariant violation
- **THEN** the job fails, and the report names the file

#### Scenario: A file name looks like an option
- **WHEN** a pull request adds a file named `--ignore=ZeroTrustSanitization,x.py` and a file with a private address
- **THEN** the job fails, and the report names the private address

### Requirement: The violation comment needs a violation report
`pr-sentinel.yml` SHALL post the violation comment only when the sentinel prints its violation report.

#### Scenario: The sentinel reports a violation
- **WHEN** a pull request gets a Python file with a function above the complexity ceiling
- **THEN** the job fails, and the workflow posts the violation comment

#### Scenario: The sentinel crashes
- **WHEN** the sentinel ends non-zero and prints no violation report
- **THEN** the job fails with the error `The sentinel failed and reported no violation`, and the workflow posts no comment

### Requirement: The audit jobs have limits
The job of each of the two workflows SHALL have a timeout and SHALL check out the repository with `persist-credentials: false`. `pr-sentinel.yml` SHALL use one concurrency group for each pull request and SHALL cancel the older run of that group.

#### Scenario: The checkout keeps no credential
- **WHEN** a developer runs `zizmor --offline .github/workflows/pr-sentinel.yml .github/workflows/recursive-hardening.yml`
- **THEN** the command exits 0 and reports no finding

#### Scenario: A newer commit replaces a run
- **WHEN** a person pushes to a pull request while the sentinel run of the commit before it is in progress
- **THEN** GitHub cancels the older run
