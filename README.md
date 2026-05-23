# Z-Med Releases

Installer assets for the **Z-Med Medical LMS** (a private cross-platform Flutter
app for medical students). The product source lives in a closed repository; this
public repo holds only the build outputs that the app's in-app updater fetches.

## What's here

Each tagged release attaches the Windows installer (`ZMedSetup-<version>.exe`)
produced by Inno Setup. The running app polls `releases/latest` on this repo at
launch (and on demand via the drawer's **Check for updates** button), compares
the tag to its embedded `package_info.version`, and prompts to download the
newer installer when one is available.

- **Channel:** Stable. No nightly / beta channel.
- **Platforms:** Windows today; Android APK assets will land alongside the
  installer in a future release.
- **Cadence:** Tagged manually when a new build is cut.

## Verifying the auto-update path

```bash
curl -sS https://api.github.com/repos/mohammed-2-5/z-med-releases/releases/latest \
  | jq '{tag_name, name, assets: [.assets[].name]}'
```

A 200 response with a non-null `tag_name` confirms unauthenticated clients
(the running installer) can see the latest release.

## Issues / source

This repo intentionally holds **no source code, no issues, no discussions** —
everything lives upstream. If you're a tester reporting a bug, message Mohammed
directly.
