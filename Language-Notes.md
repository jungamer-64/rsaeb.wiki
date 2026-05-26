# Language Notes

This page is a compact reminder of the A=B surface accepted by `rsaeb`. The
README remains the package-level language reference.

## Program Lines

A program source is a byte sequence containing one rewrite rule per non-empty
code line:

```text
lhs=rhs
```

Line parsing is byte-oriented:

1. `#` starts a comment.
2. Non-ASCII bytes are rejected outside comments.
3. ASCII whitespace outside comments is removed.
4. Empty compact code is ignored.
5. Non-empty compact code must contain exactly one `=`.
6. Left and right sides are parsed as compact rule syntax.

Comments may contain arbitrary non-ASCII or non-UTF-8 bytes when source is
explicitly created with `ProgramSource::from_bytes`.

## Reserved Program Syntax

These bytes are reserved in executable program code:

```text
= # ( )
```

Program payloads cannot contain whitespace, reserved syntax bytes, non-ASCII
bytes, or ASCII control bytes.

Runtime input is different: input must be ASCII, but it may contain whitespace,
control bytes, and reserved syntax bytes. Runtime input crosses its boundary
through `RuntimeInputSource::from_bytes` and `RuntimeInput::validate`.
Ordinary rewrite rules preserve those runtime-only bytes but cannot match,
create, or delete them directly.

## Left Side

The left side may start with one repeat modifier and one anchor modifier:

- `(once)` allows the rule to be used at most once per execution.
- `(start)` matches only at the start of the current state.
- `(end)` matches only at the end of the current state.

Supported order is `(once)` first, then an optional anchor:

```text
(once)(start)a=b
```

Whitespace is ignored in program code, so this is equivalent:

```text
( once ) ( start ) a = b
```

## Right Side

The right side chooses the action:

- `text` replaces the matched left side with `text`.
- `(start)text` moves `text` to the start of the state.
- `(end)text` moves `text` to the end of the state.
- `(return)text` stops execution and returns `text` as final output.

`(return)` discards the current runtime state, including runtime-only bytes
that ordinary rewrites would otherwise preserve.

## Execution Order

Execution is ordered and single-step. The runtime scans rules from top to
bottom, applies the first matching rule, then restarts scanning from the first
rule. For an unanchored non-empty left side, the leftmost match is used.

Empty sides are valid. An empty right side deletes. An empty left side can
insert at the start or end depending on anchoring; without `(once)`, `(return)`,
or a later stopping rule, it can rewrite until the step limit is reached.
