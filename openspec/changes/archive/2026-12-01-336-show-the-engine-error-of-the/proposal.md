# Proposal

## Why

Issue #336: the test test_the_demo_payloads_pass_in_a_container fails on a host whose container engine cannot set resource limits, and the assertion shows no engine error, so the cause stays hidden.

## What Changes

- Add a limit probe to examples/ephemeral-container-sandbox/test_sandbox.py: _limit_probe_policy copies the limits of demo_policy and raises only the timeout to 30 seconds, and _limit_problem returns the engine stderr when a minimal limited container does not start.
- Add _run_demo_in_container: it skips with the engine stderr when the probe fails and runs no payload, and otherwise runs run_benchmark_matrix with a ContainerSandboxHarness that uses demo_policy.
- Extend the fake_engine fixture so a test can set a nonzero status and stderr text for the run call, and add offline tests for the probe, the skip and the live path.
- Make the live test assertion show the engine result of each failed payload, not only its name and duration.
- The change has no spec delta: it edits one test module and alters no behavior that a consumer observes.
- The change fits one pull request.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None.

## Impact

- Code: `examples/ephemeral-container-sandbox/test_sandbox.py`

## Feasibility

- Premise confirmed by probes: `test_the_demo_payloads_pass_in_a_container` is defined at examples/ephemeral-container-sandbox/test_sandbox.py:410:def test_the_demo_payloads_pass_in_a_container() -> None:
- Premise confirmed by read_file of the test module: examples/ephemeral-container-sandbox/test_sandbox.py:def _image_problem is the only probe before the matrix runs, and the test asserts only the pair of name and pass flag of each payload, so no engine stderr reaches the report.
- search_code `def _execute_subprocess` and read_file of examples/ephemeral-container-sandbox/sandbox.py:def _execute_subprocess show that a failed start puts the engine stderr in `SandboxExecutionResult.stderr`, so the probe can read it through `ContainerSandboxHarness.run_python_code`. The function examples/ephemeral-container-sandbox/sandbox.py:def demo_policy gives the demo limits to copy.
- run_benchmark_matrix (examples/ephemeral-container-sandbox/sandbox.py:def run_benchmark_matrix) returns tuples of name, pass flag and duration with no stderr, so the matrix cannot carry the engine error. The probe must run before it.
- read_issue #189 shows it closed (completed), and find_issues for `ephemeral-container-sandbox test_sandbox` found no open item or pull request on the same file. No overlap.
- The Podman 5.8.10 error text of the issue is not checked in this run: no tool here runs a container engine. The tests use a fake `docker` on PATH, which the fixture examples/ephemeral-container-sandbox/test_sandbox.py:def fake_engine already provides.
- Runner capability: the test run needs `uv` and `pytest` (in the runner image). `docker` is NOT_IN_RUNNER: the pod has no capability and a read-only root, so the live test skips there with the new reason, and the fake-engine tests run offline. The group needs no new failure class.
- The first check of the implementation is `uv run devops ci test examples/ephemeral-container-sandbox/test_sandbox.py`. It needs a checkout of the repository and no network. The pull of the image in `_image_problem` needs a network and a client of a container engine, and runs only on a host that has an engine.
- The group edits one existing test file under examples/, not a Python file under src/, so its kind is `other`.

## Existing Tool Considered

The alternatives check found no tool. The change uses the skip mechanism of pytest and the existing ContainerSandboxHarness, and adds about 40 lines to the test module. Cost: about 1k tokens to build it, about 300 tokens for each later fix, and under 30 minutes elapsed. It deletes no internal code.

## Dependencies

None.
