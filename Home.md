# rsaeb Wiki

`rsaeb` is a Rust 2024 `no_std + alloc`, byte-oriented interpreter for A=B
ordered rewrite programs.

This wiki is a navigation layer. It points readers to the right task guide,
README section, or rustdoc area without copying the full package documentation.

## Canonical Documentation

- Repository and README: <https://github.com/jungamer-64/rsaeb>
- API reference: <https://docs.rs/rsaeb>
- Crate page: <https://crates.io/crates/rsaeb>

Use the README for the project overview, language reference, byte-domain model,
and development checks. Use docs.rs for exact type names, method signatures,
transition variants, error variants, and doctested Rust examples.

## Where To Go Next

| Need | Page |
| --- | --- |
| Install the crate and run the first program | [Getting Started](Getting-Started) |
| Pick an execution, tracing, or inspection surface | [Use Cases](Use-Cases) |
| Review accepted A=B syntax and byte-domain traps | [Language Notes](Language-Notes) |
| Understand host boundaries, limits, tracing, and errors | [Runtime Boundaries](Runtime-Boundaries) |

## Project Shape

`rsaeb` keeps program source, runtime input, execution admission, execution
limits, trace materialization, and errors as separate public domains. The
library core does not perform filesystem, process, argument, environment,
stdout, stderr, or lossy display work; those belong in the host application.

The crate is `no_std + alloc`: borrowed labels and views avoid allocation,
while parsed programs, validated runtime input, final outputs, canonical rule
source, explicit view materialization, and trace snapshots allocate explicitly
and report allocation failures structurally.
