# AGENTS.md

Notes for coding agents working in aBrowser.

## Project

aBrowser is a from-scratch visual browser in Rust. Own the HTML parser, the
CSS subset, layout, and the display list. Draw with `wgpu` inside a `winit`
window.

Do not add Chromium, Blink, Gecko, WebKit, Servo, or another browser engine
as the renderer. `winit` may create the window, `wgpu` may draw the display
list, and `rustls` may provide TLS. Crates for image decoding and glyph
rasterization are fine. Parsing, style, layout, and the display list stay in
this repository.

```toml
# Rejected: another browser engine.
servo = "0.1"
```

```toml
# Accepted: window and GPU only.
winit = "0.30"
wgpu = "24"
```

## Copyright

Do not add MIT, Apache, GPL, or any other public license. Do not delete or
rewrite [LICENSE](LICENSE) or [docs/COPYRIGHT.md](docs/COPYRIGHT.md).

Copyright is held by the owner of
<https://github.com/TerhorstIO/aBrowser>. Contributor pull requests assign
copyright to that owner. Mention that checkbox when you draft a pull request.

## Read before editing

| File | Why |
| --- | --- |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Pipeline, modules, and the first version |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Branches, commits, and review |
| [docs/COPYRIGHT.md](docs/COPYRIGHT.md) | What contributors agree to |

## Rust

- Edition 2021. Keep `unsafe` out of parser, style, and layout code.
- Own DOM data with `String` and `Vec`. Pass `NodeId` indexes through the tree instead of parent pointers.
- Return `Result` with context for network and file IO. Parser and style code skip a construct they do not understand and continue.
- Put tests in the same module as the parser, URL resolver, cascade, and layout.
- Run `cargo fmt`, `cargo test`, and `cargo clippy --all-targets -- -D warnings` before a pull request.

```rust
// Rejected: a page the parser does not understand aborts the document.
let tag = token.tag().unwrap();

// Preferred: skip the construct and keep the rest of the document.
let Some(tag) = token.tag() else {
    return;
};
```

## How to change the code

- Branch from `main`. Do not commit straight to `main`.
- One concern per change. Name the branch `feat/`, `fix/`, `docs/`, or `test/`.
- Follow the architecture modules instead of inventing a second pipeline.
- Add tests for parser, style, and layout behavior.
- Do not commit secrets, `.env` files, or generated `target/` output.
- Leave [CHANGELOG.md](CHANGELOG.md) updated under `Unreleased` when behavior
  or contributor-facing docs change.

## Current state

Governance files are in place. `Cargo.toml` and `src/` are not. The first
implementation target is the version described in
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
