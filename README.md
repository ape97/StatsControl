<p align="center">
  <img src="docs/images/icon.png" alt="Stats Control icon" width="128">
</p>

<h1 align="center">Stats Control</h1>

<p align="center">A lightweight menu bar monitor for macOS: CPU, GPU and memory at a glance, with a process list you can quit from.</p>

<p align="center">
  <a href="#requirements"><img src="https://img.shields.io/badge/macOS-26%2B-black?logo=apple" alt="macOS 26+"></a>
  <a href="docs/DEVELOPMENT.md"><img src="https://img.shields.io/badge/Swift-SwiftUI-orange?logo=swift" alt="Swift"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="License: MIT"></a>
  <a href="#ai-assisted-development"><img src="https://img.shields.io/badge/built%20with-AI%20assistance-8A2BE2" alt="AI-assisted"></a>
</p>

> [!NOTE]
> This app was developed with AI assistance. See [AI-assisted development](#ai-assisted-development).

## In action

### Switching lists

<p align="center">
  <img src="docs/images/tabs.gif" alt="Clicking the CPU, GPU and memory tiles switches the process list" width="720">
</p>

Click CPU, GPU or Memory and the process list sorts by that metric. Values, history and the list update live while the menu is open.

### Compact mode

<p align="center">
  <img src="docs/images/compact.gif" alt="Compact mode: memory slides into the menu bar when it crosses the threshold, all three values appear on hover" width="720">
</p>

The menu bar shows only the metric you pick. When a value reaches your threshold, the bar switches to it, and every high value stays visible until it drops back. Hover over the item to see all three values.

<sub>The animations are rendered by the app itself from invented demo data; nothing on your Mac is recorded.</sub>

## Features

- **Live menu bar**: CPU, GPU and RAM as three narrow percentage columns in the clock's font.
- **Compact mode**: show just one metric; the others slide in only when they cross a threshold you choose.
- **Process list**: apps sorted by CPU, GPU or memory, helper processes grouped under their app, 2-minute history per metric.
- **Quit from the menu**: click twice to force-quit, or right-click for a normal quit. System processes are protected.
- **Updates with one click** (optional, off by default): once a day the app looks up the latest release on GitHub and
  shows "Version X available" in the menu. **Install** downloads it, checks it, replaces the app and restarts it.
- **Light on resources**: no telemetry, about 13 ms per measurement, refreshes slowly while the menu is closed.

## Screenshots

<p align="center">
  <img src="docs/images/main-dark.png" alt="Stats Control menu (dark)" width="400">
  <img src="docs/images/main-light.png" alt="Stats Control menu (light)" width="400">
</p>

<table>
  <tr>
    <td align="center"><img src="docs/images/gpu-dark.png" width="360"><br>GPU list</td>
    <td align="center"><img src="docs/images/memory-dark.png" width="360"><br>Memory list</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/confirm-dark.png" width="360"><br>Quit confirmation (second click force-quits)</td>
    <td align="center"><img src="docs/images/settings-dark.png" width="360"><br>Settings with compact menu bar</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/update-dark.png" width="360"><br>Update notice in the menu</td>
    <td></td>
  </tr>
</table>

## Requirements

- macOS 26 or later on Apple silicon

## Installation

1. Download `StatsControl-<version>.zip` from the [latest release](../../releases/latest) and unzip it.
2. Move **Stats Control.app** to `/Applications`.
3. Open it. The app is free and ad-hoc signed, not notarized by Apple, so macOS blocks the first launch:
   open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
   Alternatively, in Terminal: `xattr -dr com.apple.quarantine /Applications/StatsControl.app`

The app starts at login by default; switch this off under Settings (gear icon) → **Open at Login**.
To uninstall, quit it from the menu and move it to the Trash.

## Usage

- Click the menu bar item to open the menu. Click a tile (CPU, GPU, Memory) to sort the list by it.
- Hover a row and click the quit button twice to force-quit; right-click a row for **Quit** or **Force Quit**.
- The activity icon in the footer opens Activity Monitor.
- Settings (gear icon): **Compact Menu Bar**, **Check for Updates** and **Open at Login**.
- **Updates**: with **Check for Updates** on, a new version appears in the menu. **Install** downloads it,
  replaces the app and restarts it; **Release Notes** shows what changed, **Skip** hides this version. Your settings stay.

## Build from source

```sh
brew install xcodegen
git clone https://github.com/ape97/StatsControl.git && cd StatsControl
./scripts/check.sh    # build + snapshots + self-test -> RESULT: GREEN
./scripts/deploy.sh   # check, install to /Applications, restart
```

No Apple developer account is needed. Project layout, scripts, signing, screenshots and releases are described in
[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Permissions and privacy

Stats Control needs no special permissions. It reads process statistics of the current user with `proc_pid_rusage` and
other processes through `ps`, and it can only quit processes of the current user. Everything stays on your Mac, no telemetry.
The only network access is the optional update check (off by default): once a day one request to `api.github.com` for the
latest release number of this repository. **Install** downloads that release from GitHub. Nothing about you or your Mac is sent. The only stored data are your settings in the
app's user defaults.

## AI-assisted development

Stats Control was built with the help of an AI coding assistant: code, comments, documentation and the screenshot
pipeline were written in collaboration with AI. Every change is built and checked with `scripts/check.sh`
(warning-free build, snapshots, self-test) and the app is in daily use on the maintainer's Mac.
Issues and pull requests are welcome.

## License

MIT, see [LICENSE](LICENSE).
