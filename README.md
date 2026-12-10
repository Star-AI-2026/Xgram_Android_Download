# Xgram Android Downloads

This repository hosts signed Xgram Android releases and the public update manifest used by the app.

## Update manifest

- `updates.json` is the canonical machine-readable manifest.
- `channels.stable` points to the latest stable release.
- `channels.beta` points to the latest beta release.
- The APK is attached to a GitHub Release; the manifest stores its direct asset URL, version, size and SHA-256 digest.

The Android app reads the manifest from the Xgram web repository:

`https://raw.githubusercontent.com/Star-AI-2026/Xgram-PMstudio-2026/main/public/updates.json`

This repository also keeps a mirror at `updates.json`; every manual Stable/Beta release updates both copies.

Do not manually edit generated channel entries unless you are repairing a release. The Xgram Android release workflow updates this file after publishing the APK.

Stable releases are regular GitHub Releases. Beta releases are marked as prereleases.


## Publishing credentials

The automated publisher runs from `Star-AI-2026/Xgram_Android`. Configure a fine-grained personal access token as the Actions secret `XGRAM_DOWNLOAD_TOKEN` in that source repository. Give the token access to BOTH `Star-AI-2026/Xgram_Android_Download` and `Star-AI-2026/Xgram-PMstudio-2026`, with **Contents: Read and write** permission on both (Metadata read is required). Never commit the token or place it in the public update manifest.
