# Xgram Android Downloads

This repository hosts signed Xgram Android releases and the public update manifest used by the app.

## Update manifest

- `updates.json` is the canonical machine-readable manifest.
- `channels.stable` points to the latest stable release.
- `channels.beta` points to the latest beta release.
- The APK is attached to a GitHub Release; the manifest stores its direct asset URL, version, size and SHA-256 digest.

The Android app reads:

`https://raw.githubusercontent.com/Star-AI-2026/Xgram_Android_Download/main/updates.json`

Do not manually edit generated channel entries unless you are repairing a release. The Xgram Android release workflow updates this file after publishing the APK.

Stable releases are regular GitHub Releases. Beta releases are marked as prereleases.
