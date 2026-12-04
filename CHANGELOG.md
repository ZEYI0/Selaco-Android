# Changelog

## 0.4.0 — Mod Support

### Added

- **Android mod loading.** Merged upstream **0.4.0** (`a9998db` / `07cc7cdd`): `.pk3`, `.pk7` and `.wad` files in `/sdcard/Selaco/Mods/` are detected alongside the app-private `Mods` folder and are loaded when mods are enabled.
- The first-run enable-mods gate now sees public-folder mods, so a clean install prompts before mods are disabled by the Chapter 2 gate.
- Steam Workshop `.pk3` files work without conversion; put them in the same public `Mods/` folder.

### Changed

- `versionName 0.4.0`; personal `versionCode 3472`, public `versionCode 3473`.
- GitHub README is now English by default; the complete Chinese notes are inside a collapsed **中文说明** section, visible only after clicking.
- In-game changelog now starts at 0.4.0.
- Bundled Chinese font/translation and Waypoint GPS mods still load independently from `Mods/Bundled`; user mods in the public folder can override them.

### Fixed

- Upstream Android 17 startup fix remains carried (`0.3.1`).
- No regression to the 0.3.46 canvas-drawn system sheets, update flow or touch controls.

## 0.3.46 — Interface Pass

### Changed

- Replaced every in-game system sheet with a compact canvas-drawn panel:
  - author-link confirmation;
  - update available / download progress / download error;
  - install-unknown-apps permission prompt.
- Replaced the grey Android `Toast` with a small top-centre telemetry strip using the HUD's graphite glass, cyan hairline and status pip.
- Author confirmation is now 330 dp wide, centred and short; no full-width white dialog.
- Update progress is a thin cyan bar with a live percentage; no `ProgressDialog`.
- `CHANGELOG` screen now derives its current release from the live table instead of a stale hard-coded 0.3.44 label.

### Build

- `versionName 0.3.46`, personal `versionCode 3470`, public `versionCode 3471`.
- Both flavours share the new UI; the public build still contains no external video-platform link or author alias.

### Fixed

- The in-game changelog's “CURRENT” strip was still showing 0.3.44 after the 0.3.45 release; it now follows the release table.

## 0.3.45 — Update Centre

### Added

- **In-app Update Centre** for both channels.
  - Manual check from `HUD CONTROLS`.
  - Silent check once per 24 hours after the first frame.
  - Download progress, SHA-256 verification and Android package-installer handoff.
  - Public build: `update/public.json` → GitHub Release APK.
  - Personal build: `update/personal.json` → author mirror.
- `update/public.json` and `update/personal.json` manifests.
- `UpdateFileProvider` for the installer's content:// URI without adding AndroidX.
- `INTERNET` and `REQUEST_INSTALL_PACKAGES` permissions.
- Bilingual README: English first, complete Chinese section.
- Sci-fi hero and feature cards for touch HUD, weapon wheel, tactical map, icon system, button editor and Update Centre.

### Changed

- HUD panel version string is now read from `BuildConfig.VERSION_NAME`.
- Version `0.3.45`; personal `versionCode 3469`, public `versionCode 3470`.
- Public build remains **English by default**; Chinese is a built-in language switch.
- The public page and public APK contain no external video-platform links or author aliases.

### Fixed

- Merged upstream **0.3.1** (`5a1cf81` / `e6ad1ad`): the `.globals` migration now uses `std::error_code` and no longer aborts startup when Android 17 / SELinux denies directory enumeration.
- Removed a duplicated `android.net.Uri` import in `SelacoActivity`.

### Build

- `arm64-v8a`, Android 12+ (`minSdk 30`, `targetSdk 34`).
- `versionName 0.3.45`, personal `versionCode 3469`, public `versionCode 3470`.
- GPL-3.0. Game data is not included.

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
