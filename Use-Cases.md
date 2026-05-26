# Use Cases

This page maps common tasks to the public API area to read next. For exact
signatures, lifetimes, variants, and examples, use the
[API reference](https://docs.rs/rsaeb).

## Run To Completion

Use `Program::run` when the host wants one final result from one admitted input.

Primary API areas:

- `source::ProgramSource`
- `program::Program`
- `input::{RuntimeInputSource, RuntimeInput, RunSeed}`
- `limits::{RuntimeInputLimits, ExecutionLimits}`
- `program::{RunResult, RunOutcome}`

Good fit for batch evaluation, tests, puzzle checking, and embedded
interpreters that do not need intermediate states.

## Step One Rewrite At A Time

Use `Program::start_run` when the host needs control after each committed rule
application while keeping the parsed `Program` reusable. Use `Program::into_run`
when the session itself must own the parsed program, such as when it crosses a
`'static` task boundary.

Primary API areas:

- borrowed stepwise execution: `execution::BorrowedRunSession` and
  `execution::BorrowedStepTransition`
- owned stepwise execution: `execution::OwnedRunSession` and
  `execution::OwnedStepTransition`
- state observation: `trace::RuntimeStateView`

Good fit for debuggers, visualizers, teaching tools, and hosts that need to
pause or inspect after every committed rewrite. Failed transitions are terminal;
they preserve diagnostics and uncommitted state for observation, but they do not
continue the failed execution.

## Observe Rule Attempts

Use `Program::start_rule_attempt_run` or `Program::into_rule_attempt_run` when a
host needs debugger-style visibility into every executable rule line, including
misses.

Primary API areas:

- `execution::RuleAttemptSeed`
- `limits::{RuleAttemptLimit, RuleAttemptCount}`
- `execution::{BorrowedRuleAttemptTransition, OwnedRuleAttemptTransition}`
- `execution::{RuleMiss, RuleMissReason, RuleAttemptStableReason}`

Rule-attempt execution has its own attempt budget. Misses do not consume the
ordinary committed-step budget.

## Trace Without Owning Event Bytes

Use `Program::run_with_borrowed_trace` when the trace sink only needs event
bytes during the callback.

Primary API areas:

- `trace::BorrowedTraceEvent`
- `trace::BorrowedTraceEffect`
- `trace::RuntimeStateView`
- `error::TracedRunError`

This tracing layer does not materialize owned event snapshots. Copy bytes
explicitly only when the host truly needs to retain them.

## Retain Trace Event Bytes

Use `Program::run_with_trace_snapshots` when the host needs owned trace events.

Primary API areas:

- `limits::TraceSnapshotByteLimit`
- `trace::TraceSnapshotEvent`
- `trace::TraceSnapshotEffect`
- `error::TraceSnapshotRunError`

Snapshot limits are separate from runtime limits because trace materialization
is outside interpreter execution.

## Inspect Parsed Rules

Use `Program::rules` when the host needs structured rule data without retaining
a second source string.

Primary API areas:

- `inspect::RuleView`
- `inspect::RuleAction`
- `inspect::PayloadView`
- `inspect::{RuleRepeat, RuleAnchor}`

Use `RuleView::canonical_source` when a host needs compact source derived from
the parsed rule structure. That call materializes owned bytes explicitly;
borrowed rule and payload views do not allocate by themselves.

## Handle Errors By Domain

Use `rsaeb::error` when callers need structured recovery paths.

Common public error domains:

- `ParseError` and `ParseLimitError` for source parsing.
- `RuntimeInputError` for input validation.
- `RunAdmissionError` for admitting validated input under execution limits.
- `RunError` for run-to-completion execution.
- `RuntimeStateLimitError`, `ReturnOutputLimitError`, `StepLimitError`, and
  `RuleAttemptLimitError` for configured runtime budgets.
- `AllocationError` with `AllocationContext` and `RequestedCapacity` for
  explicit allocation boundaries.
- `TraceSnapshotError`, `TracedRunError`, and `TraceSnapshotRunError` for trace
  materialization or fallible trace sinks.

Filesystem and process errors are intentionally outside this library. Handle
them before constructing `ProgramSource` or `RuntimeInputSource`.
