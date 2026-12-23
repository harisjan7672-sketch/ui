# Runtime server files

The APK does not package `libmedia_utils.so`, `libsysutil` or any static
`assets/` files (no `assets/dexshield/*.bin`, no `assets/libsysutil`, no
`assets/logo.png`, no `assets/main.jar`). Everything is downloaded at runtime
and verified:

- `libmedia_utils.so` → `NativeLib.java`
- `libsysutil` daemon → `Initialize.java`
- encrypted DEX payload → `BootstrapApp.java`

All runtime URLs are obfuscated in code: native `Security/Guard.cpp`
(`OBFUSCATE(...)`) for the lib, daemon and update URLs; XOR-obfuscated byte
arrays in `BootstrapApp.java` for the DEX-shield bootstrap URLs (native lib is
not loaded yet at Application startup). All string literals in `BootstrapApp`,
`BootstrapActivity`, `ApkProvider` and the string helper `Obf` are XOR+Base64
encoded (no plaintext UI/error strings in the stub dex).

## Upload these files

Upload all six files to the **root** of the `main` branch of:

https://github.com/harisjan7672-sketch/ui

- `lib.json`
- `libmedia_utils.so`
- `daemon.json`
- `libsysutil`
- `dexshield.json`
- `dexshield.zip`

The app fetches:

```
https://raw.githubusercontent.com/harisjan7672-sketch/ui/main/lib.json
https://raw.githubusercontent.com/harisjan7672-sketch/ui/main/libmedia_utils.so
https://raw.githubusercontent.com/harisjan7672-sketch/ui/main/daemon.json
https://raw.githubusercontent.com/harisjan7672-sketch/ui/main/libsysutil
https://raw.githubusercontent.com/harisjan7672-sketch/ui/main/dexshield.json
https://raw.githubusercontent.com/harisjan7672-sketch/ui/main/dexshield.zip
```

Do not upload binaries through Git LFS (raw.githubusercontent.com would return
an LFS pointer instead of the real file). A normal binary upload or a GitHub
Release asset works (if you use a Release asset, update the `url` fields in the
JSON files accordingly).

## App startup flow

1. `BootstrapActivity` / `BootstrapApp` reads APK `versionCode` (currently `6`).
2. If `files/dexshield_<versionCode>.zip` is cached, it decrypts/loads dex from
   that zip (works offline after first successful launch).
3. Otherwise it downloads `dexshield.json` + `dexshield.zip`, verifies
   matching `version`, `size`, `sha256`, decrypts dex files, injects them into
   the app classloader, and caches the zip.
4. `MainActivity` then runs `NativeLib.ensureReady()` for `libmedia_utils.so`.
5. On injection, `Initialize` downloads/updates `libsysutil` via `daemon.json`.

## Publishing new versions

Native library:
1. Bump `runtimeLibVersion` in `gradle.properties` (for example `1` -> `2`).
2. Build and export: `./gradlew assembleDebug exportRuntimeLib`
3. Upload the new `server/lib.json` + `server/libmedia_utils.so`.

Daemon binary:
1. Bump `daemonVersion` in `gradle.properties` (for example `1` -> `2`).
2. Build and export: `./gradlew assembleDebug exportRuntimeLib`
3. Upload the new `server/daemon.json` + `server/libsysutil`.

App dex / DEX shield payload:
1. Bump `versionCode` in `app/build.gradle` for every new APK release
   (`versionCode` is used as the payload version; the bootstrap requires the
   server `dexshield.json` version to match the APK versionCode).
2. Build and export: `./gradlew assembleDebug exportRuntimeLib`
3. Upload the new `server/dexshield.json` + `server/dexshield.zip`.

On next launch/injection the app compares installed versions with the server
versions, downloads newer files, verifies `size` + `sha256` + ELF/zip/dex
headers, and replaces the local copies in the app's private files directory.
If the server is unreachable, already-installed valid local files are reused.
