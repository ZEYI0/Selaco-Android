# Changelog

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
