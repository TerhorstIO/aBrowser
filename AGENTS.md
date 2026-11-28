# AGENTS.md

Notes for coding agents working in aBrowser.

## Project

aBrowser is a from-scratch visual browser in Rust. Own the HTML parser, the
CSS subset, layout, and the display list. Draw with `wgpu` inside a `winit`
window.

Do not add Chromium, Blink, Gecko, WebKit, Servo, or another browser engine
as the renderer. Crates for the window, the GPU API, TLS, image decoding, and
glyph rasterization are fine. The engine itself stays in this repository.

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
| [.cursor/rules/project.mdc](.cursor/rules/project.mdc) | Engine and license limits |
| [.cursor/rules/rust.mdc](.cursor/rules/rust.mdc) | Rust style, once `.rs` files exist |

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
