# Xgram Android Downloads

This repository is used only for signed Xgram Android APK releases.

## What is stored here

- Stable and Beta GitHub Releases.
- Signed APK assets attached to each release.
- SHA-256 checksum files attached beside the APKs.

## Update manifest location

The update manifest is maintained only in the Xgram web repository:

`https://github.com/Star-AI-2026/Xgram-PMstudio-2026/blob/main/public/updates.json`

Raw URL used by the Android app:

`https://raw.githubusercontent.com/Star-AI-2026/Xgram-PMstudio-2026/main/public/updates.json`

**This download repository must not contain an `updates.json` file.** The Android release workflow updates the web repository manifest and publishes APK/checksum assets here.
