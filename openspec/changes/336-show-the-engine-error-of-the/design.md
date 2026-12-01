# Design

## Decisions

- **Skip the live test with the engine stderr when the limit probe fails.**: A host that cannot apply limits is not a product failure. The skip names the cause and keeps the suite green, and no payload runs without its limits.
- **Probe through ContainerSandboxHarness with a policy that copies the limits of demo_policy and raises only timeout_seconds to 30.0.**: The probe applies the same cgroup limits and reuses one command builder. The longer timeout gives a cold container start room.
- **Put the demo run in a helper _run_demo_in_container that takes the engine name.**: A test can replace the probe and run_benchmark_matrix and call the helper offline, with no engine.
- **Extend the fake_engine fixture with environment variables for the status and the stderr text of the run call.**: The fixture exits 0 on run today. A nonzero status and stderr text let a test show the refusal of limits offline.
- **Make the live assertion show the failed payloads with their detail.**: A failure that remains after the probe passes still names the payload and its duration.

## Rejected alternatives

- **Fail the test with the engine stderr.**: The issue run of pytest tests/ examples/ benchmarks/ gave 1 failure, 1598 passes and 3 skips on a development container. A failure turns a host limit into a red suite, and the existing skip path in examples/ephemeral-container-sandbox/test_sandbox.py:def _image_problem treats a host limit as a skip.
- **Run the payloads without limits on such a host.**: The issue text says: The harness must not run a payload without its limits. The limit flags are in examples/ephemeral-container-sandbox/sandbox.py:def build_run_args.
- **Probe with a raw engine command.**: It would repeat the limit flags that examples/ephemeral-container-sandbox/sandbox.py:def build_run_args builds, and it could drift from the harness.
- **Read the engine error from the matrix failure.**: examples/ephemeral-container-sandbox/sandbox.py:def run_benchmark_matrix returns tuples of name, pass flag and duration, with no stderr.
