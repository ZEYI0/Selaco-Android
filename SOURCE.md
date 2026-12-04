# Source archive

The repository's **Releases** page carries a complete source snapshot:

`Selaco-Android-0.4.2-source.zip`

It contains:

- the GZDoom / GZSelaco engine source used by this port, including the upstream **0.4.0** Android public-mod loading change and the 0.3.1 startup fix;
- the Android Java layer (`TouchOverlay`, `ControlLayout`, `GyroAim`, `SelacoActivity`, icon manager, localisation, the canvas-drawn system sheets and the update centre);
- the SDL Java glue (`android/app/src/main/java-sdl`) that is normally excluded by `.gitignore`;
- Gradle project files and dependency build scripts;
- the custom button/UI assets under `android/app/src/main/assets`;
- the public `update/public.json` manifest;
- `README.md`, `LICENSE`, `CHANGELOG.md` and screenshots.

It does **not** contain:

- `Selaco.ipk3`, maps, textures or any other commercial game data;
- private signing keys or passwords;
- build outputs, APKs or local caches;
- the personal flavour source tree or the personal update manifest.

Verify the archive against the SHA-256 published on the release page.
