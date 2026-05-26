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
`RuntimeInputSource::from_bytes` before validation or parsing. Callers should
not rely on implicit conversions across those boundaries.

## Byte Domains

Program source and runtime input are separate domains.

- Program source is compact printable ASCII syntax after comments and
  whitespace are handled.
- Runtime input is ASCII data and may contain bytes that executable program
  payloads cannot construct or match directly.
- Running, applied, and stable stepwise executions expose borrowed
  `RuntimeStateView` values for observation.
- Stable output uses a runtime-state snapshot.
- `(return)` output uses the separate return-output domain.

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

Rule-attempt execution adds `RuleAttemptSeed` and `RuleAttemptLimit` so
debugger-style rule-line attempts are counted separately from committed steps.
Trace snapshot materialization is bounded separately by
`TraceSnapshotByteLimit`.

Step-limit errors occur only when another rule would still apply after the
configured number of completed steps. A run may finish successfully exactly at
the step limit.

## Stepwise Boundaries

Borrowed stepwise execution starts with `Program::start_run` and returns
`BorrowedStepTransition` values. Owned stepwise execution starts with
`Program::into_run` and returns `OwnedStepTransition` values.

Borrowed transitions keep the parsed `Program` outside the session. Owned
transitions carry the parsed program with the session and expose explicit
ownership recovery at terminal points. Failed transitions are terminal in both
modes; recovering ownership does not recover a retryable execution.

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

- source parsing: `ParseError` and `ParseLimitError`
- runtime input validation: `RuntimeInputError`
- run admission: `RunAdmissionError`
- runtime execution: `RunError`
- runtime budgets: `RuntimeStateLimitError`, `ReturnOutputLimitError`,
  `StepLimitError`, and `RuleAttemptLimitError`
- explicit allocation boundaries: `AllocationError`, `AllocationContext`, and
  `RequestedCapacity`
- trace snapshot materialization: `TraceSnapshotError`
- fallible trace sinks: `TracedRunError` or `TraceSnapshotRunError`

The split is intentional: hosts can decide whether parse, input, admission,
runtime, allocation, snapshot, and callback failures need different recovery
paths.
