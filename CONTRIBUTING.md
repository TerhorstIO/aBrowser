# Contributing to aBrowser

Anyone can help build aBrowser. Copyright in the repository stays with its
owner, TerhorstIO. Read [docs/COPYRIGHT.md](docs/COPYRIGHT.md) before you open
a pull request.

By submitting a pull request you agree to that copyright assignment and to the
[Code of Conduct](CODE_OF_CONDUCT.md).

The working language of issues, pull requests, and code comments is English.

## What to work on

- Bug fixes, tests, documentation, and engine work described in
  [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) are welcome.
- The browser engine is written in this repository. Do not replace it with
  Chromium, Blink, Gecko, WebKit, Servo, or another browser engine.
- Do not add a public license (MIT, Apache, GPL, or similar). The
  [LICENSE](LICENSE) file stays as it is.

Open an issue before a large change so the work matches the architecture.

## Git workflow

`main` is the stable branch. Do not push directly to `main`.

1. Fork the repository, or create a branch if you have write access.
2. Start from an up-to-date `main`.
3. Use a short branch name with a prefix:
   - `feat/` for new behavior
   - `fix/` for a defect
   - `docs/` for documentation
   - `test/` for tests only
4. Make focused commits. The subject says why the change exists.
5. Open a pull request against `main`.
6. Fill in the pull request template, including the copyright checkboxes.
7. Wait for review from the repository owner ([CODEOWNERS](.github/CODEOWNERS)).

The maintainer merges accepted pull requests. Do not force-push `main`.
Force-pushing your own feature branch is fine while the pull request is open.

### Commit messages

Use a complete sentence in the imperative mood:

```text
Parse decimal color values in the CSS subset.

Named colors alone cannot express the pages the layout tests cover.
```

Keep the subject under 72 characters. Put extra context in the body.

## Local checks

When the Rust crate is present, run these before you ask for review:

```text
cargo fmt --check
cargo test
cargo clippy --all-targets -- -D warnings
```

There is no crate yet. Until then, documentation changes only need a clear
pull request.

## Reporting issues

- Use a bug report for incorrect behavior.
- Use a feature request for new engine behavior.
- Use [SECURITY.md](SECURITY.md) for vulnerabilities. Do not file those as
  public issues.
- Use [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for conduct reports.

## Getting help

See [SUPPORT.md](SUPPORT.md).
