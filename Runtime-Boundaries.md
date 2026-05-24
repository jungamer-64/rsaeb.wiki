# Runtime Boundaries

`rsaeb` is an interpreter core. It deliberately keeps host concerns outside the
library and models interpreter concerns as typed public domains.

## Outside The Core

The library does not own:

- filesystem reads or writes
- process execution
- command-line parsing
- environment access
- stdout or stderr
- lossy display formatting

Load source and input bytes in the host application, then pass those bytes into
`ProgramSource::from_text`, `ProgramSource::from_bytes`, and
`RuntimeInputSource::from_bytes` before `RuntimeInput::validate`. The source
and input boundaries are explicit; callers should not rely on implicit
conversions.

## Byte Domains

Program source and runtime input are separate domains.

- Program source is compact printable ASCII syntax after comments and
  whitespace are handled.
- Runtime input is ASCII data and may contain bytes that executable program
  payloads cannot construct or match directly.
- Running, applied, and stable stepwise executions expose borrowed
  `RuntimeStateView` values for observation.
- Stable output uses `RuntimeStateSnapshot`.
- `(return)` output uses `ReturnOutput`.

This split keeps external input shape from becoming internal program payload
shape.

## Limits

Use `RuntimeInputLimits` to validate raw runtime input before owned
classification starts. Then use `RunSeed::admit` to tie one validated
`RuntimeInput` to `ExecutionLimits`.

`ExecutionLimits` carries:

- `StepLimit`
- `RuntimeStateByteLimit`
- `ReturnByteLimit`

`RuntimeInputLimits` carries `RuntimeInputByteLimit`. Trace snapshot
materialization is bounded separately by `TraceSnapshotByteLimit`.

Step-limit errors occur only when another rule would still apply after the
configured number of completed steps. A run may finish successfully exactly at
the step limit.

Borrowed stepwise execution starts with `Program::start_run` and returns
`StepTransition` values. A failed borrowed step returns
`StepTransition::Failed(FailedRun)`: hosts can inspect the uncommitted state,
then discard the failed run into the runtime error.

Owned stepwise execution starts with `Program::into_run` and returns
`OwnedStepTransition` values. Owned terminal states can return the parsed
program to the host; `OwnedFailedRun` can also split into the runtime error and
the uncommitted owned session when ownership recovery matters.

## Tracing Boundary

Borrowed tracing observes execution without materializing owned event bytes.
Snapshot tracing converts borrowed events into owned event values under explicit
snapshot limits.

Use borrowed tracing when diagnostics can be consumed immediately. Use snapshot
tracing when a host must retain event bytes after the callback returns.
Likewise, `RuntimeStateView`, `PayloadView`, and borrowed trace events expose
borrowed views without allocation; `materialize`, `canonical_source`, and trace
snapshots are explicit allocation boundaries.

## Error Domains

Errors stay split by boundary:

- source parsing: `ParseError`
- runtime input validation: `RuntimeInputError`
- runtime execution: `RunError`
- configured execution budgets: `LimitError`
- explicit allocation boundaries: `AllocationError`, `AllocationContext`, and
  `RequestedCapacity`
- trace snapshot materialization: `TraceSnapshotError`
- fallible trace sinks: `TracedRunError` or `TraceSnapshotRunError`

The split is intentional: hosts can decide whether parse, input, runtime,
allocation, limit, snapshot, and callback failures need different recovery
paths.
