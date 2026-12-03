# Source archive

The repository's **Releases** page carries a complete source snapshot:

`Selaco-Android-0.3.44-source.zip`

It contains:

- the GZDoom / GZSelaco engine source used by this port;
- the Android Java layer (`TouchOverlay`, `ControlLayout`, `GyroAim`, `SelacoActivity`, icon manager and localisation);
- the SDL Java glue (`android/app/src/main/java-sdl`) that is normally excluded by `.gitignore`;
- Gradle project files and dependency build scripts;
- the custom button/UI assets under `android/app/src/main/assets`;
- `README.md`, `LICENSE`, `CHANGELOG.md` and screenshots.

It does **not** contain:

- `Selaco.ipk3`, maps, textures or any other commercial game data;
- private signing keys or passwords;
- build outputs, APKs or local caches.

Verify the archive against the SHA-256 published on the release page.
