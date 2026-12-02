# Installing CodeCarbon Desktop

You don't need a terminal or anything else: Python and CodeCarbon come bundled
inside the app. Download the file for your system from the
[latest release](https://github.com/mlco2/codecarbon-gui/releases/latest)
(or, for development builds, from the *Artifacts* of a run on the
[Actions page](https://github.com/mlco2/codecarbon-gui/actions)).

> **Unsigned beta.** The app has no Apple notarization and no Windows
> Authenticode signature yet, so your system shows a one-time warning the
> first time you open it. That's expected, and the steps below show you how to
> get past it. Signing is on the [roadmap](ROADMAP.md).

Each section has an optional checksum step. It compares your download with
`SHA256SUMS.txt` from the same release page, so you know the file arrived
intact. Save `SHA256SUMS.txt` in the same folder as your download. The
commands below use the 0.1.9 file names; swap in the name of the file you
downloaded.

## Windows

1. Download `CodeCarbon_<version>_x64-setup.exe` (or `CodeCarbon_<version>_x64_en-US.msi`).
2. Optional: check the file. In PowerShell, run
   `Get-FileHash .\CodeCarbon_0.1.9_x64-setup.exe -Algorithm SHA256`
   and compare the hash with the matching line in `SHA256SUMS.txt`.
3. Double-click the file. If Windows SmartScreen says *"Windows protected your
   PC"*, click **More info**, then **Run anyway**.
4. Follow the installer. CodeCarbon starts and shows the small CodeCarbon icon (the molecule logo) in the
   notification area (bottom right, next to the clock). Click the `^` arrow if
   the icon is hidden.
5. Click the icon to open the panel.

To uninstall: *Settings → Apps → CodeCarbon → Uninstall*.

## macOS

1. Download the `.dmg` for your Mac: `CodeCarbon_<version>_aarch64.dmg` for
   Apple silicon (M1 and newer), `CodeCarbon_<version>_x64.dmg` for Intel.
   Not sure? Apple menu → *About This Mac*. "Chip: Apple M…" means Apple silicon.
2. Optional: check the file. In Terminal, run
   `shasum -a 256 ~/Downloads/CodeCarbon_0.1.9_aarch64.dmg`
   and compare the hash with the matching line in `SHA256SUMS.txt`.
3. Open the `.dmg` and drag **CodeCarbon** into **Applications**.
4. Open CodeCarbon from Applications. The first time, macOS says the app
   *"cannot be opened because Apple cannot check it for malicious software"*
   or *"is from an unidentified developer"*. To open it anyway:
   * macOS 15 (Sequoia) and newer: open **System Settings → Privacy &
     Security**, scroll down to the message about CodeCarbon, click
     **Open Anyway**, then confirm.
   * macOS 14 and older: in Finder, right-click (or Control-click) the app,
     choose **Open**, then **Open** again.
5. CodeCarbon has no Dock icon, so look for the CodeCarbon icon in the **menu bar** (top
   right) and click it to open the panel. While you measure, the power draw
   shows next to the icon.

To uninstall: drag the app from *Applications* to the Trash.

## Linux

Pick the format your distribution supports. All files are for x86-64.

1. Download one file: `CodeCarbon_<version>_amd64.AppImage`,
   `CodeCarbon_<version>_amd64.deb` or `CodeCarbon-<version>-1.x86_64.rpm`.
2. Optional: check the file with
   `sha256sum CodeCarbon_0.1.9_amd64.AppImage`
   and compare the hash with the matching line in `SHA256SUMS.txt`.
   Or check every file you downloaded at once:
   `sha256sum -c SHA256SUMS.txt --ignore-missing`.
3. Install it:
   * **AppImage** (works on most distributions):
     `chmod +x CodeCarbon_0.1.9_amd64.AppImage`, then
     `./CodeCarbon_0.1.9_amd64.AppImage`. In a file manager you can instead
     tick *Allow executing file as program* in the file's permissions.
   * **Debian, Ubuntu, Mint**: `sudo apt install ./CodeCarbon_0.1.9_amd64.deb`
   * **Fedora, openSUSE**: `sudo dnf install ./CodeCarbon-0.1.9-1.x86_64.rpm`
     (openSUSE: `sudo zypper install ./CodeCarbon-0.1.9-1.x86_64.rpm`)
4. Start *CodeCarbon* from your application menu (or run the AppImage).
5. The app lives in the system tray. **GNOME** hides the tray by default, so
   install the *AppIndicator and KStatusNotifierItem Support*
   extension (from your *Extensions* app or
   [extensions.gnome.org](https://extensions.gnome.org/extension/615/appindicator-support/)).
   KDE, XFCE, Cinnamon and MATE show tray icons without it.

## First run

1. Click the tray or menu-bar icon to open the panel.
2. Press **Start measuring**. Power, energy and CO₂e update live.
3. Press **Stop measuring** when you are done. A summary of the session appears, and
   the session is added to the *History* tab.

## Track coding agents

The *Agents* tab shows the tokens and estimated impact of your coding agents
(Claude Code, Codex, OpenCode, Pi). It relies on a separate tool, `afoot`;
[AFOOT.md](AFOOT.md) has the details.

1. Open the **Agents** tab.
2. If it says `afoot` is missing, click **Install afoot**. The app downloads a
   pinned release and checks its SHA-256 before it installs it.
3. Use the buttons the tab offers when it shows them:
   **Install the service** (a per-user background service that records usage),
   **Configure agents** (edits the agents' own settings files) and
   **Set up estimates** (builds `afoot`'s own Python environment and downloads
   packages).
4. Use your agents as usual. Their usage shows up in the tab.

## Updates

Newer versions announce themselves: a banner on the panel's first tab
("CodeCarbon 0.2.0 is available: **Install**") and an *Update to…* item
in the tray menu. Installing stops a running measurement first (it is
saved), then the app restarts in the new version. Updates are only
installed if they are signed by the CodeCarbon Desktop project. You can
turn off the daily check in *Settings → Updates*, and check by hand in
*About*. Versions released before automatic updates were switched on
cannot update themselves: download the new version once from the Releases
page. On Linux, `.deb` / `.rpm` updates ask for your password; the
AppImage updates in place.

## Checking that your download is genuine (optional)

Each release publishes `SHA256SUMS.txt` (see the checksum step for your
system above). It also has a build-provenance attestation, which GitHub made
when it built the files from the tagged source. To verify the attestation:

```bash
gh attestation verify CodeCarbon_0.1.9_aarch64.dmg -R mlco2/codecarbon-gui
```

See [SECURITY.md](../SECURITY.md) for what the app does and does not do on
your computer.

## Connecting to the CodeCarbon dashboard (optional)

*Settings → CodeCarbon dashboard → Sign in or create an account* opens your
browser on the free CodeCarbon dashboard. Once signed in, pick (or create)
an organisation, a project and an experiment, and switch on *Upload my
sessions*. Every session you stop from then on appears on
<https://dashboard.codecarbon.io>. You can sign out at any time; nothing
is uploaded unless this is switched on.

## History

The *History* tab shows your totals for today, this week and all time, a
30-day chart, everyday equivalents (kilometres by car, smartphone charges…)
and the list of past sessions. It reads the same `emissions.csv` file
CodeCarbon writes.

## Language

The app follows your system language (English or French). Change it in
*Settings → Language*.

## What do the numbers mean?

* **Power (W)**: how much electricity your machine is drawing right now,
  split into CPU, GPU and memory.
* **Energy (Wh)**: power accumulated since you pressed Start.
* **CO₂e (g)**: the energy multiplied by the carbon intensity of your
  country's electricity (CodeCarbon's data; the country is detected from your
  IP address unless you set it in *Settings*).

Open **"How is this measured?"** in the panel to see which method CodeCarbon
is using on your machine. On most laptops the CPU figure is an *estimate*
derived from CPU load and the processor's rated power (TDP); real
measurements (Intel RAPL on Linux, Windows Energy Meter) are used when the
system exposes them. See the
[CodeCarbon methodology](https://mlco2.github.io/codecarbon/methodology.html).

## Where is my data?

Every session is appended to `emissions.csv` in the `measurements` folder
inside the app's data directory. Open it with **Open data folder** in the menu. It is the same CSV format the CodeCarbon
Python package writes.
