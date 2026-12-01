# CodeCarbon Desktop

The CodeCarbon desktop app is a small tray and menu-bar app for macOS, Windows
and Linux that measures the power use and CO₂ emissions of your computer with
[CodeCarbon](https://github.com/mlco2/codecarbon), for anyone who wants the
numbers without a terminal. We built it so you can see your computer's
footprint with one click from the tray.

> **Unsigned beta.** We don't sign the installers with Apple or Microsoft yet,
> so your system shows a one-time warning the first time you open the app. The
> [install guide](docs/INSTALL.md) shows you how to get past it.

With it you can:

* start and stop a measurement from the tray icon;
* watch live power (W), energy (Wh) and CO₂e (g), and get a summary of each
  session;
* look back in the History tab: totals for today, this week and all time, a
  30-day chart, everyday equivalents (car km, phone charges) and a list of
  past sessions;
* see the tokens and estimated impact of your coding agents (Claude Code,
  Codex, OpenCode, Pi) in the Agents tab, read from [Agentic Footprint (`afoot`)](docs/AFOOT.md);
* if you want, sign in and upload your sessions to the CodeCarbon dashboard.
  Nothing is uploaded unless you switch it on.

The app speaks English and French and follows your system language. You can
change it in Settings → Language. Every session is saved locally to a CSV file
written by CodeCarbon.

<p align="center">
  <img src="docs/screenshots/dashboard.png" width="300" alt="Dashboard while measuring">
  <img src="docs/screenshots/session-summary.png" width="300" alt="Session summary after stopping">
  <img src="docs/screenshots/history.png" width="300" alt="History tab with daily, weekly and all-time totals, a 30-day chart and everyday equivalents">
</p>

## Install the CodeCarbon desktop app

Download the installer for your system from the
[latest release](https://github.com/mlco2/codecarbon-gui/releases/latest).
That's all you need: Python and CodeCarbon come bundled inside the app. For
step-by-step help, including the first-launch warning, see the
**[CodeCarbon desktop app install guide](docs/INSTALL.md)**.

| System | File name |
| --- | --- |
| Windows 10/11 (x64) | `CodeCarbon_<version>_x64-setup.exe` or `CodeCarbon_<version>_x64_en-US.msi` |
| macOS, Apple silicon | `CodeCarbon_<version>_aarch64.dmg` |
| macOS, Intel | `CodeCarbon_<version>_x64.dmg` |
| Linux | `CodeCarbon_<version>_amd64.AppImage`, `CodeCarbon_<version>_amd64.deb` or `CodeCarbon-<version>-1.x86_64.rpm` |

Each release also includes `SHA256SUMS.txt`, so you can check that your
download is intact.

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

We're in public beta. The [changelog](CHANGELOG.md) lists what changed, and
the [roadmap](docs/ROADMAP.md) shows what we're working on next.

## Related

* [Agentic Footprint (`afoot`)](https://mlco2.github.io/agentic-footprint/):
  the command-line tool behind the Agents tab. It measures the energy of AI
  coding agents.
* [CodeCarbon](https://github.com/mlco2/codecarbon) and its
  [documentation](https://docs.codecarbon.io/): the Python library that does
  the measuring inside the app.
* [CodeCarbon blog](https://codecarbon.io/blog/): posts from the CodeCarbon
  team.

## Security

No telemetry, no admin rights, network only when you ask for it. Dependencies
are audited and scanned by CodeQL on every change, and every release ships
checksums and build-provenance attestations. Details in [SECURITY.md](SECURITY.md).

## Licence

MIT. See [LICENSE](LICENSE).
