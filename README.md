# Benny Wallet Downloads

Public Android APK downloads for Benny Wallet.

Release rules:
- Android APKs are published under versioned filenames, for example `releases/android/benny-wallet-v0.0.15.apk`.
- The `releases/android/` directory should contain only the latest APK and its matching `.sha256` file.
- `releases/app-update.json` must stay aligned with the current public app version.

Benny X (separate app, `com.benny.x`):
- The website Full APK lives in `releases/bennyx/android/benny-x-v<version>.apk` with its `.sha256`; keep only the latest one.
- It is outside `releases/android/`, so the Benny Wallet download API and update check never pick it up.
- The Benny X website (`bennyX/web/src/home/downloads.ts`, `androidFullApk`) links to its raw.githubusercontent.com URL.
