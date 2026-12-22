# adicTTY

<img src="data/adictty.svg" alt="" width="96">

**A fast terminal for people who live in one, with your AI agents in the tabs.**

[Português](README.pt-BR.md) · [A quick tour](#a-quick-tour) · [Features](#features) · [Installation](#installation) · [Build and run](#build-and-run) · [Command line](#command-line) · [Keyboard shortcuts](#keyboard-shortcuts)

adicTTY is a GPU-accelerated terminal written in Rust. It keeps your tabs organized, shows which agent is working and which one is done, and supports the [Kli](https://github.com/pacmanalx/kli) agent out of the box. It runs on **macOS** and **Linux**.

<p align="center">
  <img src="preview/kli.png" alt="Kli answering a question about a source file in an adicTTY tab" width="85%">
</p>

## A quick tour

### Every tab at a glance

Press `F4` to see all open tabs and what each one is doing. Recent AI sessions are listed below them, ready to be resumed.

<p align="center">
  <img src="preview/overview.png" alt="Overview with three open tabs and the recent AI sessions" width="75%">
</p>

### Your agent, your skills

Choose Claude, Copilot, Agy, OpenCode or Kli as the default agent. Then press `Cmd+Shift+S` (`Ctrl+Shift+S` on Linux) to pick a skill: adicTTY opens the agent and leaves the request written, waiting for your Enter.

<p align="center">
  <img src="preview/agents.png" alt="AI and Agents preferences with Kli selected" width="49%">
  <img src="preview/skills.png" alt="Skill launcher listing three skills" width="49%">
</p>

### At home with terminal apps

Editors, monitors and other full-screen programs work as you expect, with true color and mouse support.

<p align="center">
  <img src="preview/vi.png" alt="vi editing a Rust file" width="49%">
  <img src="preview/btop.png" alt="btop showing processor, memory and disk usage" width="49%">
</p>

### Split it, color it

Divide a tab into panes and choose one of the 18 built-in palettes, or add your own.

<p align="center">
  <img src="preview/light-split.png" alt="Three panes in the light Mint palette" width="49%">
  <img src="preview/tokyo-night.png" alt="vi in the Tokyo Night palette" width="49%">
</p>
<p align="center">
  <img src="preview/palettes.png" alt="Palette selection in the preferences" width="75%">
</p>

## Features

**Tabs and windows**

- Give a tab a name, a color and a startup command (`F2`), and reopen saved tabs later (`F3`).
- Split panes vertically or horizontally, drag the dividers, or drop a tab on the edge of the terminal to split it.
- Detach a tab into its own window and reattach it later.
- Tabs change color in SSH and root sessions, and show when a command is running.

**AI agents**

- Status in the tabs, the header and the overview: `Working`, `Waiting`, `Done` and `Error`. Claude Code, GitHub Copilot CLI and Agy can report it through optional hooks; for the others, it is inferred from the terminal output.
- Skill launcher that finds `SKILL.md` files in the project and in `~/.agents/skills`, `~/.claude/skills` and `~/.copilot/skills`.
- Session history to resume, fork (Claude only) or pin past sessions.
- Optional projects sidebar (`Cmd+B` / `Ctrl+Shift+B`) that groups tabs and sessions by project. Turn it on in `Preferences → AI & Agents`.

> **Kli:** skills are always left as a draft, because `kli "prompt"` answers and exits. Kli also has no resume option yet, so **Resume** starts a new session in the same folder.

**Terminal**

- Find with regular expressions, whole words and case matching.
- Clickable links and file paths, including `file.rs:12:5`. Anything that could run a program asks first.
- Pasted text is stripped of hidden control characters, and you are told when a program changes your clipboard.
- Copy on select, copy the last output, and drag files in to paste their quoted paths.
- Fira Code included, with optional ligatures.
- Custom `.palette` files, loaded from the `adictty/palettes/` data folder.
- Interface translated into dozens of languages, following the system language.

## Platforms

| System | Status |
| ------ | ------ |
| **macOS** | Main platform. The screenshots above were taken on it. |
| **Linux** (Wayland and X11) | Supported by the code inherited from Velocitty, with `.deb`, `.rpm` and `.tar.gz` packages. The test suite passes on Ubuntu 24.04 (ARM); nobody has tried the window itself yet. |
| **Windows** | Untested and incomplete. |

## Installation

Download the file for your system from the [releases page](https://github.com/pacmanalx/adictty/releases). `SHA256SUMS`, on the same page, lists the checksum of each file; on a Mac, compare it with:

```bash
shasum -a 256 ~/Downloads/adicTTY-*.dmg
```

- **macOS:** open the `.dmg` and drag adicTTY to Applications. Choose `arm64` for Apple Silicon and `x86_64` for Intel. The app is not notarized by Apple, so macOS blocks it the first time: go to **System Settings → Privacy & Security** and click **Open Anyway**.
- **Linux:** install the `.deb` or `.rpm` with your package manager, or extract the `.tar.gz` and run `./install.sh`.

### Build it yourself

```bash
git clone https://github.com/pacmanalx/adictty.git
cd adictty
./build_mac.sh --no-dmg
ditto adicTTY.app /Applications/adicTTY.app
```

You need the tools listed in [Prerequisites](#prerequisites). For Linux, see [Packaging (Linux)](#packaging-linux).

adicTTY can be installed next to Velocitty, since each app has its own settings folder. On first launch, it copies the settings of an existing Velocitty and leaves the originals untouched.

## Build and run

### Prerequisites

- **Rust toolchain** (`rustup` / `cargo`, Rust edition 2024 — minimum `1.100`)
- **macOS**: Xcode Command Line Tools (`xcode-select --install`)
- **Linux**: `libxkbcommon-dev`, `libxkbcommon-x11-dev`, `libxcb1-dev`, `libwayland-dev` / `libx11-dev`, `libfreetype-dev`, `libfontconfig-dev`, `libssl-dev`, Vulkan/Mesa drivers
- **Windows** *(untested)*: Visual Studio MSVC Build Tools

### Clone

```bash
git clone https://github.com/pacmanalx/adictty.git
cd adictty
```

### Cargo Commands

```bash
# Type-check the project
cargo check

# Run unit and PTY integration tests
cargo test

# Run in debug mode
cargo run

# Run in release mode (recommended for daily use)
cargo run --release

# Build an optimized release binary (target/release/adictty)
cargo build --release

# Install locally into ~/.cargo/bin/adictty
cargo install --path .
```

### Packaging (macOS)

Build a standalone `adicTTY.app` bundle and `.dmg` disk image (with generated `app.icns` from `data/adictty.svg` and ad-hoc `codesign`), plus a `.dmg.sha256` checksum file:

```bash
./build_mac.sh
```

Optional flags:

```bash
./build_mac.sh --no-dmg       # Only build adicTTY.app
./build_mac.sh --universal    # Build universal binary (arm64 + x86_64)
```

### Packaging (Linux)

Build a portable `.tar.gz` bundle (with `install.sh`, `.desktop` entry, and icon), a `.deb` package, and an `.rpm` package (for Fedora / RPM-based distributions) in `dist/`:

```bash
./build_linux.sh
```

Optional flags:

```bash
./build_linux.sh --no-deb     # Skip .deb package creation
./build_linux.sh --no-rpm     # Skip .rpm package creation
./build_linux.sh --no-tar     # Skip .tar.gz archive creation
./build_linux.sh --install    # Install locally into ~/.local
```

## Command line

Pass options directly to the compiled binary or via `cargo run -- ...`:

```bash
cargo run --release -- --working-directory ~/Projects --title "Dev"
cargo run --release -- -e htop
```

```text
adictty [OPTIONS] [-- COMMAND...]
  -d, --working-directory DIR   Start in DIR
  -T, --title TITLE             Give the initial tab a custom title
  -e, --command COMMAND         Run COMMAND instead of the shell
      --new-window              Open a new window
      --tab                     Open in a tab
      --workspace-root DIR      Include DIR as a workspace root for projects
      --context PROJECT         Select/open a matching project on startup
      --agent NAME              Override default AI agent (claude, copilot, agy, opencode, kli)
```

## Keyboard Shortcuts

| Action                   | macOS                                  | Linux / Windows                    |
| ------------------------ | -------------------------------------- | ---------------------------------- |
| New Tab                  | `Cmd+T`                                | `Ctrl+Shift+T`                     |
| New Window               | `Cmd+N`                                | `Ctrl+Shift+N`                     |
| Close Pane / Tab         | `Cmd+W`                                | `Ctrl+Shift+W`                     |
| Split Vertically         | `Cmd+D`                                | `Ctrl+Shift+D`                     |
| Split Horizontally       | `Cmd+Shift+D`                          | `Ctrl+Shift+E`                     |
| Focus Pane (Directional) | `Cmd+Alt+Arrows`                       | `Ctrl+Alt+Arrows`                  |
| Next / Previous Pane     | `Cmd+]` / `Cmd+[`                      | `Ctrl+Alt+]` / `Ctrl+Alt+[`        |
| Customize Tab            | `F2`                                   | `F2`                               |
| View Custom Tabs         | `F3`                                   | `F3`                               |
| View All Tabs (Overview) | `F4`                                   | `F4`                               |
| Projects Sidebar         | `Cmd+B`                                | `Ctrl+Shift+B`                     |
| Search Projects          | `Cmd+K` / `F5`                         | `Ctrl+Shift+K` / `F5`              |
| Skill Launcher           | `Cmd+Shift+S` / `F6`                   | `Ctrl+Shift+S` / `F6`              |
| Main Menu                | `F10`                                  | `F10`                              |
| Full Screen              | `Ctrl+Cmd+F` / `F11`                   | `F11`                              |
| Preferences              | `Cmd+,`                                | `Ctrl+,`                           |
| Keyboard Shortcuts       | `Cmd+/` / `Cmd+Shift+?`                | `Ctrl+Shift+?`                     |
| Quit                     | `Cmd+Q`                                | `Ctrl+Shift+Q`                     |
| Copy / Paste             | `Cmd+C` / `Cmd+V`                      | `Ctrl+Shift+C` / `Ctrl+Shift+V`    |
| Select All               | `Cmd+A`                                | `Ctrl+Shift+A`                     |
| Find                     | `Cmd+F`                                | `Ctrl+Shift+F`                     |
| Zoom In / Out / Reset    | `Cmd++` / `Cmd+=` / `Cmd+-` / `Cmd+0`  | `Ctrl++` / `Ctrl+=` / `Ctrl+-` / `Ctrl+0` |
| Previous Tab             | `Ctrl+Shift+Tab` / `Cmd+Shift+[` / `Ctrl+PageUp`   | `Ctrl+Shift+Tab` / `Ctrl+PageUp`   |
| Next Tab                 | `Ctrl+Tab` / `Cmd+Shift+]` / `Ctrl+PageDown`       | `Ctrl+Tab` / `Ctrl+PageDown`       |
| Last Active Tab          | `Ctrl+End`                             | `Ctrl+End`                         |
| Move Tab Left / Right    | `Ctrl+Shift+PageUp` / `Ctrl+Shift+PageDown`        | `Ctrl+Shift+PageUp` / `Ctrl+Shift+PageDown` |
| Detach / Reattach Tab    | `Cmd+Alt+N` / `Cmd+Alt+R`                          | `Ctrl+Alt+N` / `Ctrl+Alt+R`        |
| Switch to Tab 1–9        | `Cmd+1..9` / `Alt+1..9`                | `Alt+1..9`                         |
| Switch to Tab 10         | `Alt+0`                                | `Alt+0`                            |

## Known Limitations

- **Live Light/Dark Switching with Running TUI Apps**:
  - Among the built-in palettes, `Mint`, `Nord`, `Solarized`, `Tokyo Night`, and `iTerm2` include both `[Light]` and `[Dark]` variants; the remaining built-in palettes are dark-only.
  - adicTTY exports `COLORFGBG` at shell startup, answers `OSC 10` / `OSC 11` color queries, and repaints default foreground/background cells immediately when you switch themes. However, because `alacritty_terminal` (`0.26.0`) does not yet natively support **Mode 2031** (`CSI ? 2031 h` / `CSI ? 996 n` / `CSI ? 997 ; 1/2 n`) color-scheme change notifications, already-running TUI applications—as well as previously printed scrollback lines using explicit TrueColor RGB escapes—retain the colors chosen when they started until the app is restarted (or native Mode 2031 support lands upstream).

## Credits

adicTTY is a fork of [Velocitty](https://github.com/carlosxfelipe/velocitty) by **Carlos Felipe**, who rewrote [Linux Mint's Velocitty](https://github.com/xapp-project/velocitty) in Rust. The terminal is their work and that of the original authors. This fork adds Kli support, which is outside the scope of Carlos's project; if you do not use Kli, take a look at [the original](https://github.com/carlosxfelipe/velocitty).

The AI integration was inspired by [webjoaoneto/velocitty](https://github.com/webjoaoneto/velocitty). The app is built on [GPUI](https://gpui.rs), `alacritty_terminal` and `portable-pty`.

adicTTY has its own version numbers. The About window and the [changelog](CHANGELOG.md) say which Velocitty release each one is based on; 1.0.0 is based on Velocitty 3.1.0.

To report a problem or contribute, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

GPL-3.0-or-later. See [LICENSES/](LICENSES/).
