# Contributing

Thanks for helping improve Internet Speed Tester.

## Setup

Prerequisites: [Rust](https://rustup.rs/) and the [Tauri prerequisites for Windows](https://tauri.app/start/prerequisites/).

```bash
cargo install tauri-cli --version "^2"   # once

cd src-tauri
cargo tauri dev                      # run the app
cargo test                           # unit tests
cargo test -- --ignored              # live test against Cloudflare (needs internet)
```

## Making a change

1. Open an issue first for non-trivial changes.
2. Branch from the default branch and keep changes focused.
3. Run `cargo test` in `src-tauri/` before opening a PR.
4. Open a PR using the template. The title must start with one of `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, `test:`, `style:`, `perf:` (CI checks this), and **What was done** and **Changes** must be filled in.

## Project layout

See the [README](README.md#project-layout). UI lives in `ui/`, the Rust/Tauri app in `src-tauri/`. Keep `ui/` dependency-free: there is no npm build step.
