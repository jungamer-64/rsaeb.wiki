# Use Cases

This page maps common tasks to the public API surface. For exact signatures,
trait bounds, and error variants, use the
[API reference](https://docs.rs/rsaeb).

## Run To Completion

Use `Program::run` when the host wants one final result.

Primary types:

- `ProgramSource`
- `Program`
- `RuntimeInputSource`
- `RuntimeInput`
- `RuntimeInputLimits`
- `RunSeed`
- `ExecutionLimits`
- `RunResult`
- `RunOutcome`

Good fit for batch evaluation, tests, puzzle checking, and small embedded
interpreters that do not need intermediate states.

## Step One Rewrite At A Time

Use `Program::start_run` when the host needs control after each applied rule
while keeping the parsed `Program` reusable. Use `Program::into_run` when the
session itself must own the parsed program, such as when it crosses a `'static`
task boundary.

Primary types:

- `input::RunSeed`
- `execution::RunSession`
- `execution::StepTransition`
- `execution::AppliedStep`
- `execution::StableRun`
- `execution::ReturnedRun`
- `execution::FailedRun`
- `execution::OwnedRunSession`
- `execution::OwnedStepTransition`
- `execution::OwnedAppliedStep`
- `execution::OwnedStableRun`
- `execution::OwnedReturnedRun`
- `execution::OwnedFailedRun`
- `trace::RuntimeStateView`

Good fit for debuggers, visualizers, teaching tools, and hosts that need to
pause or inspect after every committed rewrite.

Failed borrowed step attempts preserve the uncommitted state in `FailedRun`, so
hosts can inspect the state and then drop the failed run into its runtime
error. Failed owned step attempts preserve the same diagnostics in
`OwnedFailedRun`, and can split the runtime error from the uncommitted owned
session when the host needs to recover ownership of the parsed program.

## Trace Without Owning Event Bytes

Use `Program::run_with_borrowed_trace` when the trace sink only needs event
bytes during the callback.

Primary types:

- `trace::BorrowedTraceEvent`
- `trace::BorrowedTraceEffect`
- `trace::RuntimeStateView`
- `error::TracedRunError`

This tracing layer does not materialize owned event snapshots. Copy bytes
explicitly only when the host truly needs to retain them.

## Retain Trace Event Bytes

Use `Program::run_with_trace_snapshots` when the host needs owned trace events.

Primary types:

- `limits::TraceSnapshotByteLimit`
- `trace::TraceSnapshotEvent`
- `trace::TraceSnapshotEffect`
- `error::TraceSnapshotRunError`

Snapshot limits are separate from runtime limits because trace materialization
is outside interpreter execution.

## Inspect Parsed Rules

Use `Program::rules` when the host needs structured rule data without retaining
a second source string.

Primary types:

- `inspect::RuleView`
- `inspect::RuleActionView`
- `inspect::PayloadView`
- `inspect::RuleRepeat`
- `inspect::RuleAnchor`

Use `RuleView::canonical_source` when a host needs a compact source form derived
from the parsed rule structure. That call materializes owned bytes explicitly;
borrowed rule and payload views do not allocate by themselves.

## Handle Errors By Domain

Use `rsaeb::error` when callers need structured error handling.

Common public error domains:

- `ParseError` for source parsing.
- `RuntimeInputError` for input validation.
- `RunError` for runtime execution.
- `LimitError` for configured execution budgets.
- `AllocationError` with `AllocationContext` and `RequestedCapacity` for
  explicit view, canonical-source, output, and snapshot materialization
  allocation failures.
- `TraceSnapshotError` for trace snapshot materialization.

Filesystem and process errors are intentionally outside this library. Handle
them before constructing `ProgramSource::from_text`,
`ProgramSource::from_bytes`, or `RuntimeInputSource::from_bytes`.
