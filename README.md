<div align="center">

<img src="Assets/AppIcon/FanControlLogo.png" width="112" height="112" alt="Fan Control App Icon" />

# Fan Control

**Smart, native, open-source fan control for Apple Silicon Macs.**<br/>
Built in **Rust & GPUI** with native **macOS Liquid Glass**, predictive thermal control, custom curves, and desktop widgets.

[![Latest Release](https://img.shields.io/github/v/release/sm-yjr/fan-control?style=flat-square&logo=github&label=Release&color=2563EB)](https://github.com/sm-yjr/fan-control/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/sm-yjr/fan-control/total?style=flat-square&color=6366F1&label=Downloads)](https://github.com/sm-yjr/fan-control/releases)
[![CI](https://github.com/sm-yjr/fan-control/actions/workflows/ci.yml/badge.svg)](https://github.com/sm-yjr/fan-control/actions/workflows/ci.yml)
[![Platform](https://img.shields.io/badge/macOS-14%2B%20Apple%20Silicon-0F172A?style=flat-square&logo=apple)](https://github.com/sm-yjr/fan-control/releases/latest)
[![Rust](https://img.shields.io/badge/Rust-1.98%2B%20%26%20GPUI-EA580C?style=flat-square&logo=rust)](Cargo.toml)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-10B981?style=flat-square)](LICENSE)

<p>
  <a href="https://github.com/sm-yjr/fan-control/releases/latest"><strong>⬇ Download Signed & Notarized DMG</strong></a>
  &nbsp;·&nbsp;
  <a href="README.zh-CN.md"><strong>简体中文</strong></a>
  &nbsp;·&nbsp;
  <a href="#why-fan-control">Features</a>
  &nbsp;·&nbsp;
  <a href="#how-it-compares">Compare</a>
  &nbsp;·&nbsp;
  <a href="#safety-architecture--sleep-recovery">Safety Architecture</a>
  &nbsp;·&nbsp;
  <a href="#build-from-source">Build from Source</a>
</p>

<br/>

<img src="docs/images/social-preview.png" alt="Fan Control — Smart, native fan control for Apple Silicon built in Rust and GPUI with Liquid Glass" width="100%" />

</div>

---

> [!WARNING]
> **Hardware safety notice:** Fan control modifies hardware state directly. Aggressive or misconfigured curves can cause overheating, throttling, data loss, or hardware damage. Start in **System Auto** and keep thermal headroom in custom modes. Provided without warranty under [GPL-3.0-only](LICENSE).

## Why Fan Control?

Most macOS fan utilities either lock custom curves and smart modes behind paid licenses, rely on legacy Intel-era heuristics, or run heavy background UI loops. **Fan Control** is engineered from the ground up in Rust for modern **Apple Silicon (M1–M5)** Macs — completely free, open-source, auditable, and designed around hardware fail-safes.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🦀 Rust + GPUI + Native Liquid Glass</h3>
      GPU-accelerated Metal rendering via <strong>GPUI</strong> with native <code>NSGlassEffectView</code> Liquid Glass on macOS 26+ (graceful <code>NSVisualEffectView</code> fallback on macOS 14–15). Event-driven wakeups and zero hidden-window redraws keep idle CPU overhead near zero.
    </td>
    <td width="50%" valign="top">
      <h3>🌡️ Predictive Smart Cooling</h3>
      Responds to sustained heat instead of noisy 1-second CPU spikes: combines 30s SoC filtering, 90s chassis thermal soak, independent hotspot floors (<code>TCMb</code> / <code>TCMz</code>), 20s temperature-trend lookahead, and a 21-step <strong>Cooling Preference</strong> bias slider.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ Fail-Safe Lease Architecture</h3>
      A standalone signed root helper (Protocol v9) enforces hardware RPM bounds, console-user peer checks, and <strong>bounded control leases</strong>. If the GUI crashes, hangs, or your Mac goes to sleep, fans hand back safely to macOS firmware automatically.
    </td>
    <td width="50%" valign="top">
      <h3>🍎 Apple Silicon M1–M5 Native</h3>
      Generation-aware SMC temperature mapping across <strong>M1, M2, M3, M4, and M5</strong> (Base, Pro, Max, Ultra). Supports multi-fan MacBook Pro, Mac Studio, and Mac mini; automatically switches to read-only monitoring on fanless MacBook Air.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📈 Interactive Curves & Widgets</h3>
      Drag-and-edit custom temperature curves with hysteresis and fan-stop support, live 180° Metal RPM gauges, 10-minute temperature trend charts, searchable SMC sensor inspector, and read-only native <strong>WidgetKit</strong> desktop widgets.
    </td>
    <td width="50%" valign="top">
      <h3>✨ Notarized, Bilingual & Accessible</h3>
      Developer ID signed and Apple notarized DMG releases with Ed25519-verified <strong>Sparkle</strong> auto-updates, full English / Simplified Chinese localization, Light & Dark modes, Reduce Motion support, keyboard navigation, and VoiceOver via AccessKit.
    </td>
  </tr>
</table>

---

## How It Compares

| Feature | Fan Control | Macs Fan Control (Free) | Macs Fan Control Pro / TG Pro | macOS Default |
| :--- | :---: | :---: | :---: | :---: |
| **100% Free & Open Source (GPLv3)** | ✅ | ❌ Closed source | ❌ Paid | ❌ Closed source |
| **Apple Silicon M1–M5 Generation SMC Mapping** | ✅ | ⚠️ Basic | ✅ | ✅ Firmware |
| **Predictive Smart Cooling + 21-Step Preference** | ✅ | ❌ | ⚠️ Threshold-based | ⚠️ Late acoustic ramp |
| **Interactive Custom Curves & Hysteresis** | ✅ | ⚠️ Single sensor only | ✅ | ❌ |
| **Native Liquid Glass + Rust / GPUI UI** | ✅ | ❌ | ❌ | — |
| **Native WidgetKit Desktop Widgets** | ✅ | ❌ | ⚠️ Paid / Limited | ❌ |
| **Auditable Bounded-Lease Helper & Sleep Handback** | ✅ | ❌ Closed daemon | ❌ Closed daemon | ✅ Firmware |
| **Apple Notarized DMG + Sparkle Auto-Updates** | ✅ | ✅ | ✅ | ✅ |

---

## Installation & Permissions

1. Download the latest signed and Apple-notarized DMG from **[GitHub Releases](https://github.com/sm-yjr/fan-control/releases/latest)**.
2. Open the DMG and drag **`FanControl.app`** into **`/Applications`**.
3. Launch **Fan Control** from Applications (appears in your menu bar).

**Zero-privilege monitoring by default:** Reading sensors, viewing charts, and keeping **System Auto** do **not** require installing the privileged helper. Administrator authorization is only requested when you opt into active fan control (Smart Cooling, Fixed RPM, or Custom Curve).

- **Helper paths:** `/Library/PrivilegedHelperTools/com.local.fan-control.helper` and `/Library/LaunchDaemons/com.local.fan-control.helper.plist`
- **Runtime socket:** `/Library/PrivilegedHelperTools/com.local.fan-control.runtime/helper.sock` (root-owned, non-world-writable)
- **User configuration:** `~/.config/fan-control/config.json` (backward-compatible with earlier Swift configs, custom curves, and UUIDs)
- **Auto-update feed (Sparkle 2.9.2, Ed25519 signed):** `https://github.com/sm-yjr/fan-control/releases/latest/download/appcast.xml`

---

## Safety Architecture & Sleep Recovery

Fan Control uses a **single-binary dual-role design** (`FanControl` for the GUI, `FanControl --helper` for the isolated root daemon). The helper is signed independently and links zero `.app`-bundled dynamic libraries (verified via `otool -L` in CI).

```mermaid
flowchart LR
    GUI["FanControl GUI<br/>(Rust · GPUI · Liquid Glass)"]
    SOCK["Root-Owned Unix Socket<br/>(Protocol v9 · Bounded Lease)"]
    HELPER["Privileged Root Helper<br/>(Standalone Binary · Peer Check)"]
    SMC["Apple Silicon SMC<br/>(IOKit · Hardware RPM Bounds)"]
    AUTO["macOS System Auto<br/>(Firmware Control)"]

    GUI -- "Heartbeat + Target Request" --> SOCK
    SOCK --> HELPER
    HELPER -- "Read Real Mode & Write Clamped RPM" --> SMC
    HELPER -. "Lease Expiry / GUI Crash /<br/>Console User Change / Pre-Sleep" .-> AUTO
```

### Key Fail-Safes

- **Bounded Control Leases (Protocol v9):** Every active control session carries a finite lease refreshed by the GUI. If the GUI crashes, hangs, disconnects, or the active macOS console user changes, the helper automatically hands fans back to macOS without relying on GUI exit hooks.
- **Firmware-Preserving Handback:** Upon handing control back to the system, Protocol v9 preserves firmware target registers instead of zeroing `F*Tg`.
- **Pre-Sleep Handback & Multi-Point Wake Recovery:** Before system sleep, Fan Control completes a bounded handback before acknowledging the power event. After wake, it re-checks hardware across multiple intervals and reads the **real SMC mode** directly rather than trusting in-process cache.
- **Unbypassable Emergency Protection:** Custom curves and fixed RPM modes never bypass hardware min/max RPM bounds, sample-freshness expiration checks, severe/critical thermal pressure overrides, or extreme die temperature (>= 96°C) emergency spin-up.
- **Honest State Feedback:** Requested targets are never shown as confirmed live RPM, and "System Auto" is only confirmed after SMC readback succeeds.

<details>
<summary><strong>Deep Dive: Smart Cooling Thermal Model & Two-Point Surface Calibration</strong></summary>

- **Sustained Heat Filtering:** Smart Cooling filters SoC temperature over 30s and chassis sensors over 90s, combined with sustained CPU load and CPU/GPU temperature rise trends (4s confirmation, 20s trend lookahead), smoothed through a 20s rise / 90s fall inertia model.
- **Independent Hotspot Floor:** Sustained chip hotspots (filtered over 30s) map `65–95°C` to a `0–80%` cooling floor so cool chassis readings cannot mask a hot die.
- **Smooth Ramp & Cooldown Dwell:** Normal transitions ramp at most `+100 RPM/s` and `-35 RPM/s`, start at 12% demand, release at 5% demand, and observe a 180s cooldown dwell plus 60s continuous low demand near minimum RPM before handing back to firmware.
- **Cooling Preference Slider (21 Steps):** Default `0` preserves the base policy. Cooler steps add `+2` percentage points per step (`+10` adds `+20pp`, capped at 100%); quieter steps reduce normal demand by up to `8pp` and smoothly taper off between `80–90°C` peak die temperature.
- **Keyboard Comfort Target (Default 38°C, Range 30–45°C):** Optional surface temperature estimation is enabled **only** after a same-device two-point external thermometer calibration (at least `3°C` internal delta). The UI strictly labels this as **Surface Estimate** and never claims internal sensors measure keyboard temperature directly. Above the calibrated range, estimation pauses while retaining a conservative upper-bound cooling floor.
- **Evidence Boundary:** Automated tests confirm earlier intervention under sustained load, whereas real-world sustained performance and surface temperature improvements over macOS default require controlled same-machine comparisons. See [docs/rust-product-acceptance.md](docs/rust-product-acceptance.md) and [docs/sensor-semantics.md](docs/sensor-semantics.md).

</details>

---

## Apple Silicon Compatibility & Verification Scope

Fan Control targets **Apple Silicon Macs running macOS 14+ (`arm64` only)**. Intel Macs are not supported.

| Mac Family | Behavior |
| :--- | :--- |
| **MacBook Pro** | Per-fan control across hardware RPM bounds with pre-sleep handback & wake recovery |
| **Mac Studio** | Independent multi-fan control, including Max and Ultra die mappings |
| **Mac mini** | Fan control matched to detected fan count and hardware RPM limits |
| **MacBook Air** | Read-only temperature & sensor monitoring (fan control disabled when no fan is present) |

> **Honest verification status:** The table above reflects code-level generation support (`M1`–`M5`, including Pro/Max/Ultra). Passing CI and automated unit/UI-smoke tests does not mean every chip × model × macOS combination has completed physical hardware sign-off. See the live verification matrix in **[docs/rust-product-acceptance.md](docs/rust-product-acceptance.md)** — and if you test Fan Control on your Mac, please submit a **[Hardware Test Report](https://github.com/sm-yjr/fan-control/issues/new?template=hardware_report.yml)**!

### Desktop Widgets

Fan Control includes read-only native **WidgetKit** small and medium widgets displaying CPU temperature, measured RPM, and a 10-minute history sparkline (tapping opens the main app). Widgets read snapshots written by the running app via an App Group container and never access SMC or the root helper directly. See [docs/widget-acceptance.md](docs/widget-acceptance.md).

---

## Build from Source

Requires an **Apple Silicon Mac**, **macOS 14+**, **Xcode Command Line Tools**, and **Rust 1.98+** (no full Xcode installation required):

```bash
xcode-select --install
rustup component add rustfmt clippy

# Build workspace (arm64, macOS 14.0 deployment target)
MACOSX_DEPLOYMENT_TARGET=14.0 cargo build --locked

# Run rustfmt, clippy (-D warnings), and workspace unit tests
./script/test_rust.sh

# Verify WidgetKit snapshot contract
./script/test_widget.sh

# Package local FanControl.app bundle and verify Sparkle runtime loading
./script/package_app.sh
./script/test_update_runtime.sh
```

To inspect the UI safely in isolated demo mode (no SMC writes, no helper required, does not modify user config):

```bash
./dist/FanControl.app/Contents/MacOS/FanControl --demo
```

### Architecture & Migration Status

Fan Control has migrated its production stack to Rust across four workspace crates:

| Crate | Responsibility |
| :--- | :--- |
| `fan-core` | Hardware-independent thermal models, curves, safety policies, and config compatibility |
| `fan-platform` | Rust IOKit/SMC access, Unix socket IPC (protocol v9), root helper, and control leases |
| `fan-app` | GPUI + GPUI Kit interface, native Liquid Glass, `NSStatusItem` bridge, Sparkle loader, and widget bridge |
| `fan-licenses` | Vendored SPDX license auditing and bundled notice generation |

Legacy Swift sources under `Sources/` remain temporarily as a behavioral and config-migration reference and are not compiled into the Rust app bundle.

<details>
<summary><strong>Developer Commands & Prebuilt Release Workflow</strong></summary>

#### Local Run & Diagnostics

```bash
./script/build_and_run.sh            # Build and launch GUI (safely signals only the matching GUI binary)
./script/build_and_run.sh --verify   # Launch and check GUI process presence
./script/build_and_run.sh --logs     # View helper & app logs
./script/build_and_run.sh --telemetry
./script/build_and_run.sh --debug
```

#### Local Release Bundle & DMG Packaging Check

```bash
APP_VERSION=0.7.3 \
BUILD_NUMBER=703 \
BUILD_CONFIGURATION=release \
ARCHITECTURES=arm64 \
./script/package_app.sh

./script/package_dmg.sh \
  dist/FanControl.app \
  dist/FanControl-local-check.dmg \
  "Fan Control Local Check"
hdiutil verify dist/FanControl-local-check.dmg
```

#### Official Prebuilt Release Pipeline

Official releases are built and Developer ID–signed locally on arm64 (using `script/sign_app.sh` inside-out signing order: Installer → Downloader → Autoupdate → Updater → Framework → Helper → App), zipped as `FanControl-VERSION-prebuilt.zip` into a draft GitHub Release targeting the exact CI-verified commit SHA, and finalized via `workflow_dispatch` on `.github/workflows/release.yml` (`release_tag`, `source_sha`, `ci_run_id`, `candidate_sha256`). GitHub Actions verifies the CI run, Git tree match, ZIP SHA-256, signatures, and standalone helper linkage, then notarizes the App and DMG, signs the Sparkle Ed25519 appcast using GitHub Secrets, and publishes the release without recompiling.

</details>

---

## Contributing, Security & License

- **Contribute & Hardware Reports:** Read [CONTRIBUTING.md](CONTRIBUTING.md) or submit a [Hardware Compatibility Report](https://github.com/sm-yjr/fan-control/issues/new?template=hardware_report.yml).
- **Security Policy:** Report vulnerabilities involving the privileged helper, Unix socket, or updater via [SECURITY.md](SECURITY.md).
- **License:** Licensed under **[GNU General Public License v3.0 only](LICENSE)**. Third-party notices for Sparkle and Rust crates are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

<div align="center">
  <br/>
  <sub>If Fan Control keeps your Apple Silicon Mac cooler and quieter, consider giving the repo a ⭐!</sub>
</div>
