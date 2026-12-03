<p align="center">
  <img src="docs/media/hero.jpg" alt="SELACO // Android" width="100%">
</p>

<h1 align="center">SELACO // ANDROID</h1>

<p align="center">
  Native Android port of <strong>SELACO</strong> — built on GZDoom / GZSelaco, with a purpose-built touch interface.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/ZEYI0/Selaco-Android?label=release&color=38d8ff"></a>
  <img alt="Android 12+" src="https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=white">
  <img alt="arm64-v8a" src="https://img.shields.io/badge/ABI-arm64--v8a-38d8ff">
  <img alt="License GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-blue">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-8b949e">
</p>

<p align="center">
  <a href="../../releases/latest"><strong>Download the latest APK</strong></a>
  ·
  <a href="../../releases/latest">Source archive</a>
  ·
  <a href="../../issues">Report an issue</a>
</p>

---

## What this is

A native **arm64-v8a** Android build of SELACO for phones and handhelds. It is not a streaming wrapper and it does not ship the commercial game. The engine, Android launcher, native input transport, HUD, touch controller, minimap and build tooling are all in this project.

The public build is **English by default**. Chinese can be enabled from the in-game HUD settings; the game text switches after a restart.

> **You must own SELACO.** No game data, maps, sounds, textures or `Selaco.ipk3` are included in this repository or in the APK.

<p align="center">
  <img src="docs/media/weapon-wheel.jpg" alt="Weapon wheel on Android" width="49%">
  <img src="docs/media/gameplay-2.jpg" alt="SELACO running on Android" width="49%">
</p>

## Highlights

- **Native engine** — GZDoom / GZSelaco cross-compiled for Android, with SDL2, OpenAL, ZMusic and Vulkan support.
- **Touch-first controls** — left half moves, right half looks, tap fires; every action is bindable and every button can be moved, resized, recoloured and faded.
- **Custom button art** — built-in icon packs, per-key icon import, and a full icon manager for a consistent HUD.
- **Gyro aim** — calibrated per session, with sensitivity, Y/X inversion and a quick toggle.
- **SELACO HUD language** — native minimap, full-screen map, waypoints, PDA scrolling, weapon wheel and quick weapon switching.
- **Four-edge back gesture** — swipe inward from any screen edge to go back, without covering the game with a permanent button.
- **Performance preset** — 0.65 render scale, SSAO / shadow / bloom / motion blur disabled, tuned for Snapdragon 8 Gen 2-class devices.
- **No telemetry** — the app does not phone home.

## Install

1. Download `Selaco-Android-0.3.44.apk` from [Releases](../../releases/latest).
2. Copy your own `Selaco.ipk3` to `Internal storage/Selaco/` (the folder must be named `Selaco`).
3. Install the APK and open it.
4. Grant **All files access** when prompted. This is how the engine finds `Selaco.ipk3` on Android 12+.
5. If the engine reports a missing IWAD, confirm the file is at `/sdcard/Selaco/Selaco.ipk3`.

The public APK uses the package id `com.selaco.game.zeyi.github`. It can be installed alongside the official SELACO app and does not touch its data.

## Language

The public APK starts in **English**, including the game text.

To switch to Chinese:

1. Open the in-game **HUD CONTROLS** panel.
2. Tap **Language: English** once. It changes to **语言：中文**.
3. Restart SELACO. The HUD switches immediately; the game text and bundled translation load on the next launch.

Switching back to English removes the Chinese companion files on the next launch. The base game remains English if no translation pack is present.

## Controls

| Input | Action |
|---|---|
| Left half drag | Move / strafe |
| Right half drag | Look |
| Right half tap | Fire |
| On-screen buttons | Fire, ADS, reload, jump, crouch, sprint, dash jump, use, flashlight, medkit, throw, marker, map, objectives, PDA, weapon slots |
| Swipe inward from any edge | Back / close menu |
| HUD CONTROLS | Gyro, sensitivity, layout editor, icon manager, changelog, language |

Every button is editable: **HUD CONTROLS → Edit button layout**. Drag to move, pinch the size controls, long-press for colour, alpha and delete.

## Build from source

The complete source snapshot is attached to every release as `Selaco-Android-0.3.44-source.zip`. It includes the engine source, Android Java layer, SDL Java glue, Gradle project and the custom UI assets that are normally git-ignored.

Requirements:

- Linux or macOS build host
- JDK 17
- Android SDK 35
- Android NDK `28.2.13676358`
- CMake and Ninja
- A Linux/arm64 cross-toolchain if you are not on macOS

```bash
# 1. Build the Android dependency prefix (SDL2, OpenAL, ZMusic, ...)
./android/deps/build-deps.sh

# 2. Cross-compile the engine and stage libSelaco.so
./android/build-android.sh

# 3. Stage native libs, engine pk3s and SDL Java glue
./android/package-apk.sh --stage

# 4. Package the APK
cd android
./gradlew :app:assembleRelease
```

Release signing is optional. Set `SELACO_KEYSTORE`, `SELACO_STORE_PASSWORD`, `SELACO_KEY_ALIAS` and `SELACO_KEY_PASSWORD` if you have your own keystore; otherwise Gradle produces an unsigned APK. For a quick installable test build, use `./gradlew :app:assembleDebug`.

The game data is **not** part of the build. Put your own `Selaco.ipk3` in `Internal storage/Selaco/` before launching.

## Project layout

```text
android/
  app/src/main/java/      Android launcher, touch HUD, gyro, icon manager
  app/src/main/java-sdl/  SDLActivity glue (normally ignored by git)
  app/src/main/assets/    launcher config, UI icons, optional language packs
  app/src/main/res/       launcher icon and Android resources
  deps/                   dependency build scripts
  build-android.sh        engine cross-compile
src/                      GZDoom / GZSelaco engine source
docs/                     screenshots, licences and notes
```

## Release 0.3.44

- Restored **four-edge inward swipe** for system back.
- **PDA content** now scrolls vertically without dragging the whole page.
- **Map tap-to-mark** works on the full-screen map.
- Objectives use the game's native **M** binding; the wheel uses the game's native **/** binding.
- Public build: **English by default**, Chinese switch in HUD settings.
- Public attribution card is **GitHub only** and deliberately compact.
- Fixed the weapon wheel releasing the held key while the wheel menu was open.
- Added the 0.65 render-scale performance preset and HUD icon manager polish.

## Credits

- **SELACO** — Altered Orbit Studios.
- **GZDoom** — the GZDoom contributors.
- **GZSelaco / Android base** — [danillogical/GZSelaco-android](https://github.com/danillogical/GZSelaco-android).
- **Android port, touch HUD and build tooling** — [ZEYI0](https://github.com/ZEYI0).

SELACO is a commercial game. This project is not affiliated with or endorsed by Altered Orbit Studios. No game assets are redistributed. Engine and port code are licensed under **GPL-3.0**; see [LICENSE](LICENSE).
