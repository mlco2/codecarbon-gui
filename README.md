# CodeCarbon Desktop

A tray and menu-bar app that measures the power use and CO₂ emissions of your
computer with [CodeCarbon](https://github.com/mlco2/codecarbon). No terminal needed.

> **Unsigned beta.** The installers are not signed by Apple or Microsoft, so
> your system shows a one-time warning on first launch. The
> [install guide](docs/INSTALL.md) shows how to get past it.

* **Start and stop** measuring from the tray icon.
* **See** live power (W), energy (Wh) and CO₂e (g), and a summary of each session.
* **History** tab: totals for today, this week and all time, a 30-day chart,
  everyday equivalents (car km, phone charges) and a list of past sessions.
* **Agents** tab: tokens and estimated impact of coding agents (Claude Code,
  Codex, OpenCode, Pi), read from [`afoot`](docs/AFOOT.md).
* **Dashboard** (optional): sign in and upload your sessions to the
  CodeCarbon dashboard. Nothing is uploaded unless you switch it on.
* **English or French**: it follows your system language. Change it in
  Settings → Language.
* **Local data**: every session goes to a CSV file written by CodeCarbon.

<p align="center">
  <img src="docs/screenshots/dashboard.png" width="300" alt="Dashboard while measuring">
  <img src="docs/screenshots/session-summary.png" width="300" alt="Session summary after stopping">
</p>

## Install

Get the files from the
[latest release](https://github.com/mlco2/codecarbon-gui/releases/latest).
Nothing else to install: Python and CodeCarbon are inside the app.
Step-by-step help, including the first-launch warning, is in
**[docs/INSTALL.md](docs/INSTALL.md)**.

| System | Asset name pattern |
| --- | --- |
| Windows 10/11 (x64) | `CodeCarbon_<version>_x64-setup.exe` or `CodeCarbon_<version>_x64_en-US.msi` |
| macOS, Apple silicon | `CodeCarbon_<version>_aarch64.dmg` |
| macOS, Intel | `CodeCarbon_<version>_x64.dmg` |
| Linux | `CodeCarbon_<version>_amd64.AppImage`, `CodeCarbon_<version>_amd64.deb` or `CodeCarbon-<version>-1.x86_64.rpm` |

Each release also lists `SHA256SUMS.txt` so you can check your download.

## How it works

The app is a small [Tauri 2](https://tauri.app) (Rust) shell that bundles a
frozen Python program, `codecarbon-agent`, which drives the real CodeCarbon
library. The numbers you see are exactly the ones the Python package computes.
Read [docs/DESIGN.md](docs/DESIGN.md) for the architecture and the reasoning,
and [docs/PROTOCOL.md](docs/PROTOCOL.md) for the way the two halves talk.
[docs/AFOOT.md](docs/AFOOT.md) describes how the Agents view reads coding-agent
usage from `afoot`.

## Developing

See [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md). In short: `pip install -e "agent[dev]"`,
`npm install`, `python agent/build.py`, `npm run tauri dev`.

## Status

Public beta. See the [changelog](CHANGELOG.md) for what changed and the
[roadmap](docs/ROADMAP.md) for what is next.

## Security

No telemetry, no admin rights, network only when you ask for it. Dependencies
are audited and scanned by CodeQL on every change, and every release ships
checksums and build-provenance attestations. Details in [SECURITY.md](SECURITY.md).

## Licence

MIT. See [LICENSE](LICENSE).
