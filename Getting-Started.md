# Getting Started

This page is a short path to a first successful run. The full project overview
and complete language reference live in the
[README](https://github.com/jungamer-64/rsaeb#readme). Exact API details live
on [docs.rs](https://docs.rs/rsaeb).

## Add The Crate

```toml
[dependencies]
rsaeb = "0.7"
```

`rsaeb` is a `no_std + alloc` library. A normal `std` binary can use it without
special setup. A `no_std` host must provide an allocator before using APIs that
allocate parsed programs, runtime input, run results, canonical rule source,
explicit view materialization, or trace snapshots. Constructing
`ProgramSource` itself only labels borrowed host bytes or text.

## Run A Program

The normal flow is:

1. Load source bytes in the host application.
2. Construct `ProgramSource` with `from_text` or `from_bytes`.
3. Parse source with `Program::parse`.
4. Label input bytes with `RuntimeInputSource::from_bytes`.
5. Validate those bytes with `RuntimeInput::validate`.
6. Consume the validated input with explicit `RunLimits`.

```rust
use rsaeb::limits::{
    DEFAULT_MAX_INPUT_LEN, DEFAULT_MAX_RETURN_LEN, DEFAULT_MAX_STATE_LEN, DEFAULT_MAX_STEPS,
    DEFAULT_PARSE_LIMITS,
};
use rsaeb::{Program, ProgramSource, RunLimits, RunOutcome, RuntimeInput, RuntimeInputSource};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let program = Program::parse(ProgramSource::from_text("a=b"), DEFAULT_PARSE_LIMITS)?;
    let input = RuntimeInput::validate(RuntimeInputSource::from_bytes(b"a"), DEFAULT_MAX_INPUT_LEN)?;
    let limits = RunLimits::new(DEFAULT_MAX_STEPS, DEFAULT_MAX_STATE_LEN, DEFAULT_MAX_RETURN_LEN);
    let result = program.run(input, limits)?;

    assert!(matches!(
        result.outcome(),
        RunOutcome::Stable(output) if output.as_slice() == b"b"
    ));

    Ok(())
}
```

## Next Reads

- Use [Use Cases](Use-Cases) to pick the right execution, tracing, or inspection
  API.
- Use [Language Notes](Language-Notes) for syntax rules and byte-domain traps.
- Use [Runtime Boundaries](Runtime-Boundaries) before embedding the interpreter
  in a CLI, service, debugger, visualizer, or `no_std` host.
