# Changelog

## 0.3.44 — Public release

### Added

- Public build language switch: **English by default**, Chinese available from the HUD settings.
- Compact GitHub attribution card in the HUD panel.
- Full-screen map tap-to-mark and a smaller, simpler author entry.

### Changed

- Objectives use the game's native **M** binding.
- Weapon wheel uses the game's native **/** binding and no longer releases the held key while its menu is open.
- Public APK uses `com.selaco.game.zeyi.github`, so it can be installed beside the official app.
- Public source archive includes the normally ignored SDL Java glue and custom UI assets.

### Fixed

- Four-edge inward swipe for system back.
- PDA content scrolls vertically without dragging the whole page.
- Map markers no longer disappear when the `AMMNUM` texture is unavailable.
- HUD language covers dialogs, map settings, icon manager and changelog.

### Build

- `versionName 0.3.44`, `versionCode 3468`.
- `arm64-v8a`, Android 12+ (`minSdk 30`, `targetSdk 34`).
- GPL-3.0. Game data is not included.
