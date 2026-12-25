# meanwhile-releases

Public release feed for the **Meanwhile** Android app.

The app checks [`latest.json`](./latest.json) on launch (silently, non-blocking) to show an optional in-place update card on the Library screen.

## How to publish a new release

1. Bump **both** `version` / `versionCode` in the main Meanwhile repo:
   - `app.json` (`expo.version`, `expo.android.versionCode`)
   - `android/app/build.gradle` (`versionName`, `versionCode`)
   - Keep `applicationId` (`com.anonymous.meanwhile`) and `android/app/debug.keystore` unchanged so Android installs the update in place and keeps all user books, recordings, notes, progress, and settings.
2. Build the release APK (`android/app/build/outputs/apk/release/app-release.apk`).
3. Compute its SHA-256 checksum:
   ```bash
   sha256sum android/app/build/outputs/apk/release/app-release.apk
   ```
4. Create a new GitHub Release tagged `v<version>` (e.g. `v1.0.1`) and upload the APK renamed to `meanwhile-<version>.apk` as a **Release asset** (do not commit APKs to git).
5. Update `latest.json` with the new `version`, `versionCode`, `apkUrl`, `sha256`, and `notes`, then commit and push to `main`.
