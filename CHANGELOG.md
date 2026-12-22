# Changelog

adicTTY has its own version numbers, described in [CONTRIBUTING.md](CONTRIBUTING.md#versions-and-releases).

## 1.0.0

First adicTTY release, based on [Velocitty 3.1.0](https://github.com/carlosxfelipe/velocitty/releases/tag/v3.1.0) by Carlos Felipe.

### Added

- [Kli](https://github.com/pacmanalx/kli) as an AI agent, next to Claude, Copilot, Agy and OpenCode: default agent, skill launcher, tab status and session history.
- Own name, icon, settings folder and AI hooks, so adicTTY and Velocitty can be installed side by side.
- On first launch, the settings and session history of an existing Velocitty are copied. The originals are not changed.

### Fixed

- The app no longer closes when you open the tab overview (`F4`) with session history on.
- The "AI & Agents" preferences page fits the window with five agents.
- The macOS app icon has transparent corners.

### Known limits

- With Kli, a skill is always left as a draft for you to send, and resuming a session starts a new conversation in the same folder.
- The macOS app is not notarized by Apple. The README explains how to open it the first time.
