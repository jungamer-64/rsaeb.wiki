# rsaeb Wiki

`rsaeb` is a Rust 2024 `no_std + alloc`, byte-oriented interpreter for A=B
ordered rewrite programs.

This wiki is a navigation layer. It helps readers choose the right canonical
document or API area without copying the full README or rustdoc reference.

## Unofficial Project Notice

`rsaeb` is unofficial and independently developed. It is not affiliated with,
endorsed by, or maintained by Artless Games or the original A=B author.

A=B: <https://store.steampowered.com/app/1720850/AB/>

## Canonical Documentation

- Repository and README: <https://github.com/jungamer-64/rsaeb>
- API reference: <https://docs.rs/rsaeb>
- Crate page: <https://crates.io/crates/rsaeb>

Use the README for the complete project overview and language reference. Use
docs.rs when exact types, methods, error variants, and doctested API examples
matter.

## Where To Go Next

| Need | Page |
| --- | --- |
| Install the crate and run the first program | [Getting Started](Getting-Started) |
| Pick the right public API for a task | [Use Cases](Use-Cases) |
| Review accepted A=B syntax and byte-domain gotchas | [Language Notes](Language-Notes) |
| Understand runtime boundaries, limits, tracing, and errors | [Runtime Boundaries](Runtime-Boundaries) |

## Project Shape

`rsaeb` keeps program source, runtime input, execution limits, tracing, and
errors as separate public domains. The library core does not perform filesystem,
process, argument, environment, stdout, stderr, or lossy display work; those
belong in the host application.

The crate is `no_std + alloc`: borrowed source labels, borrowed runtime-state
views, borrowed payload views, and borrowed trace events avoid allocation, while
parsed programs, validated runtime input, final outputs, canonical rule source,
explicit view materialization, and trace snapshots allocate explicitly and
report allocation failures structurally.
