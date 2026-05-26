# Getting Started

This page is the shortest path to a first successful run. The README explains
the interpreter and language model; docs.rs is the exact API reference.

## Add The Crate

```toml
[dependencies]
rsaeb = "0.9"
```

`rsaeb` is a `no_std + alloc` library. A normal `std` binary can use it without
special setup. A `no_std` host must provide an allocator before using APIs that
allocate parsed programs, runtime input, run results, canonical rule source,
explicit view materialization, or trace snapshots.

## Run A Program

The normal host flow is:

1. Load source bytes or text outside the interpreter.
2. Construct `ProgramSource`.
3. Parse source with `Program::parse`.
4. Label input bytes with `RuntimeInputSource::from_bytes`.
5. Validate those bytes with `RuntimeInput::validate`.
6. Admit the validated input with `RunSeed::admit` and `ExecutionLimits`.
7. Execute with the run-to-completion API or one of the stepwise APIs.

```rust
use rsaeb::input::{RunSeed, RuntimeInput, RuntimeInputSource};
use rsaeb::limits::{
    DEFAULT_MAX_INPUT_LEN, DEFAULT_MAX_RETURN_LEN, DEFAULT_MAX_STATE_LEN,
    DEFAULT_MAX_STEPS, DEFAULT_PARSE_LIMITS, ExecutionLimits, RuntimeInputLimits,
};
use rsaeb::program::{Program, RunOutcome};
use rsaeb::source::ProgramSource;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let program = Program::parse(ProgramSource::from_text("a=b"), DEFAULT_PARSE_LIMITS)?;
    let input_limits = RuntimeInputLimits::new(DEFAULT_MAX_INPUT_LEN);
    let execution_limits = ExecutionLimits::new(
        DEFAULT_MAX_STEPS,
        DEFAULT_MAX_STATE_LEN,
        DEFAULT_MAX_RETURN_LEN,
    );
    let input = RuntimeInput::validate(RuntimeInputSource::from_bytes(b"a"), input_limits)?;
    let seed = RunSeed::admit(input, execution_limits)?;
    let result = program.run(seed)?;

    if !matches!(
        result.outcome(),
        RunOutcome::Stable(output) if output.as_slice() == b"b"
    ) {
        return Err("unexpected stable output".into());
    }

    Ok(())
}
```

## Next Reads

- Use [Use Cases](Use-Cases) to choose the right execution, tracing, or
  inspection surface.
- Use [Language Notes](Language-Notes) for syntax rules and byte-domain traps.
- Use [Runtime Boundaries](Runtime-Boundaries) before embedding the interpreter
  in a CLI, service, debugger, visualizer, or `no_std` host.
