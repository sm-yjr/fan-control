# Contributing to Fan Control

Thank you for your interest in contributing to **Fan Control**! Contributions of all kinds are welcome — from bug reports and Apple Silicon hardware test reports to Rust code improvements, translations, and documentation updates.

## Hardware Test Reports (High Impact!)

Because Fan Control interacts directly with Apple Silicon SMC keys and hardware fan controllers, real-world test reports across different Mac models (**M1 / M2 / M3 / M4 / M5** — Base, Pro, Max, Ultra — on MacBook Pro, Mac Studio, Mac mini, and MacBook Air) are especially valuable.

If you test Fan Control on your Mac, please open a **[Hardware Compatibility Report](https://github.com/sm-yjr/fan-control/issues/new?template=hardware_report.yml)** (or use the issue template on GitHub) with:
- Mac model, Apple Silicon chip, and macOS version
- Whether sensor readings, fan RPM range, and mode switching work as expected
- Sleep/wake handback and recovery behavior

> **Privacy reminder**: Before sharing exported diagnostics or logs, always scrub your username, home directory paths, and any personal identifiers.

## Development Environment

Fan Control builds on Apple Silicon Macs running **macOS 14+** with **Command Line Tools** and **Rust 1.98+** (no full Xcode installation required):

```bash
xcode-select --install
rustup component add rustfmt clippy
```

### Workspace Layout

- `crates/fan-core`: Hardware-independent thermal models, fan curves, configuration compatibility, and safety policies
- `crates/fan-platform`: Rust IOKit/SMC access, Unix socket IPC (protocol v9), privileged helper, and bounded control leases
- `crates/fan-app`: GPUI + GPUI Kit UI, native Liquid Glass (`NSGlassEffectView` / `NSVisualEffectView`), status bar, Sparkle runtime loader, and desktop widget snapshot writer
- `crates/fan-licenses`: Vendored SPDX license auditing and bundle manifest generation
- `Widget/`: Native macOS WidgetKit extension (read-only)

## Running Checks Locally

Always run the workspace validation suite before opening a pull request:

```bash
MACOSX_DEPLOYMENT_TARGET=14.0 cargo build --locked
./script/test_rust.sh
./script/test_widget.sh
```

To verify app packaging and Sparkle runtime loading without touching real fan controls:

```bash
./script/package_app.sh
./script/test_update_runtime.sh
```

To preview the UI safely without connecting to hardware or modifying `~/.config/fan-control/config.json`:

```bash
./dist/FanControl.app/Contents/MacOS/FanControl --demo
```

## Engineering & Safety Rules

Fan control writes directly to hardware state. Pull requests must preserve these core invariants:

1. **Automated tests use simulated hardware by default.** Never commit tests that write unbounded RPM values to real SMC hardware.
2. **Preserve all hardware safety paths:** hardware min/max RPM bounds, emergency thermal protection across all custom modes, sample freshness checks, bounded helper control leases, and bounded system handback before sleep.
3. **Read real SMC state before writing:** Never trust in-process mode caches after sleep/wake or external changes.
4. **Honest UX & sensor boundaries:** Never display requested targets as confirmed live RPM, never present internal sensors as measured keyboard surface temperatures, and never claim Intel compatibility.
5. **Helper isolation:** The privileged root helper (`FanControl --helper`) must remain a standalone binary with zero linkage to `Sparkle.framework` or other `.app`-internal dynamic libraries (verified via `otool -L`).
6. **Protocol versioning:** Increment the helper IPC protocol version whenever request formats, command semantics, or required helper behavior change.
7. **Style & lints:** Code must pass `cargo fmt --all -- --check` and `cargo clippy --locked --workspace --all-targets -- -D warnings`.

See [AGENTS.md](AGENTS.md) and [docs/rust-product-acceptance.md](docs/rust-product-acceptance.md) for full engineering boundaries and acceptance criteria.

## Pull Request Process

1. Fork the repository and create a branch from `main`.
2. Keep changes focused and well-tested; add unit tests in `fan-core` or `fan-app` for behavioral changes.
3. Run `./script/test_rust.sh` and ensure all checks pass cleanly.
4. Fill out the pull request template clearly, noting what was verified in automated tests versus real hardware.

## Security Issues

If you discover a security vulnerability (especially involving the privileged root helper, socket permissions, or Sparkle updates), please follow [SECURITY.md](SECURITY.md) instead of opening a public issue.
