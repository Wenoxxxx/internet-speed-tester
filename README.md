# Internet Speed Tester

A desktop internet speed tester for Windows. Version 2 is rewritten in Rust with [Tauri 2](https://tauri.app/): one small native app, no Python, Node.js or local server needed at runtime.

## Download

Get the installer (`Internet Speed Tester_<version>_x64-setup.exe`) or the portable `internet-speed-tester.exe` from the [Releases](../../releases) page.

## Features

- Measures ping, jitter, download and upload against Cloudflare's global speed test network (`speed.cloudflare.com`)
- Live trace of download and upload speed while the test runs
- Recent results saved on your computer, viewable offline
- Works offline: every asset (including the fonts) is bundled, and the app shows an "Offline" state instead of failing silently
- Light and dark theme following your Windows setting
- Styled with the [OJ-branding-preset](https://github.com/Wenoxxxx/OJ-branding-preset): brand colors, Poppins and JetBrains Mono, OJ logo

## How it works

```
ui/ (HTML/CSS/JS, bundled)            src-tauri/ (Rust)
  app.js ── invoke("run_speedtest") ──▶ main.rs ─▶ speedtest.rs
        ◀── Channel<Progress> events ──            │
                                                   ▼
                                     speed.cloudflare.com/__down, /__up
```

- **Ping / jitter**: 10 small requests over a warm connection; median round-trip time and mean change between samples.
- **Download / upload**: 6 parallel streams for 10 seconds each. The first 2 seconds are ignored while connections ramp up, then speed = bytes transferred / time.
- **History**: the last 30 results are kept in the app's local storage.

## Project layout

| Path | Purpose |
|------|---------|
| `src-tauri/src/speedtest.rs` | Speed test engine + unit tests |
| `src-tauri/src/main.rs` | Tauri app and the `run_speedtest` command |
| `src-tauri/tauri.conf.json` | Window, security policy and installer settings |
| `ui/` | Interface (no build step) |
| `ui/brand/` | Files copied from OJ-branding-preset: `theme.css`, fonts, logo |
| `.github/workflows/build.yml` | Builds the Windows exe and installer when a `v*` tag is pushed |
| `.github/workflows/pr-check.yml` | Checks PR title and description on every PR |
| `.github/ISSUE_TEMPLATE/issue.md` | Issue template for bug reports and feature requests |
| `CONTRIBUTING.md` | Setup, test commands and PR rules |

## Development

Prerequisites: [Rust](https://rustup.rs/) and the [Tauri prerequisites for Windows](https://tauri.app/start/prerequisites/): Visual Studio Build Tools with "Desktop development with C++" (WebView2 ships with Windows 10/11).

```bash
cargo install tauri-cli --version "^2"   # once

cd src-tauri
cargo tauri dev                      # run the app
cargo test                           # unit tests
cargo test -- --ignored              # live test against Cloudflare (needs internet)
cargo tauri build                    # installers in src-tauri/target/release/bundle/
```

`cargo run` inside `src-tauri` also works for a quick start without the Tauri CLI.

### Updating the brand

`ui/` has no npm build, so the preset is copied in rather than installed. To refresh it, copy `css/theme.css`, the Poppins and JetBrains Mono `.ttf` files and `assets/logo/oj-icon.png` from the preset into `ui/brand/`. `ui/brand/fonts.css` is kept here because the preset's own `fonts.css` points at `.woff2` files it does not ship.

### Releasing

Bump `version` in `src-tauri/Cargo.toml` and `src-tauri/tauri.conf.json`, then push a tag (`git tag v2.1.0 && git push origin v2.1.0`). GitHub Actions builds the exe and installer and uploads them as a workflow artifact, ready to attach to a release.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Open an issue using the issue template for bugs or feature requests, and open PRs with the PR template filled in.

## Roadmap

- Pick a specific test server / show server location on a map
- Export history as CSV
- Auto-update via the Tauri updater plugin
- macOS and Linux builds

## License

See [LICENSE](LICENSE).
