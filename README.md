# MilSky update channel

This repository is the update channel for **MilSky**, an Android app that shows military aircraft on a world map. It holds signed APKs and one small JSON file. It holds **no source code**.

The app reads `latest.json` from the `main` branch, compares its `versionCode` with the version on the phone, then downloads the APK, checks its size and SHA-256, and opens the Android installer.

## What is here

- `latest.json` — the newest version: version name, version code, release date, APK link, APK size, APK SHA-256, and short notes in English and Swedish.
- `apk/MilSky-<version>.apk` — the signed APKs, one per version.

Nothing else. No source, no workflows, no keys.

## Latest version

**1.10** — Android 8.0 (API 26) and newer.

- A new app icon: dark background, a plane and radar rings.
- A new "App updates" row in Settings: check for updates, then download and install.

## Install

1. Download `apk/MilSky-1.10.apk` from this repository, or use the update row in the app.
2. Open the file. If Android asks, allow your browser or file manager to install apps from this source.
3. Tap **Install**, then open MilSky and allow location and notification permissions.

A phone that has MilSky 1.8 or 1.9 installed must uninstall it once. Those builds used a temporary key from the build runner. From 1.10 every APK is signed with the same fixed key, so each later update installs over the old version as a normal update and keeps your data.

The APK is signed with the MilSky release key (RSA 2048), not with a debug key.

## Links

- App information and the newest APK: [Tripartitus/milsky-releases](https://github.com/Tripartitus/milsky-releases)
- Developer: Cabelotus

MilSky is free. If it is useful to you, you can buy me a coffee: https://buymeacoffee.com/cabelotus
