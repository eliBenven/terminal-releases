# VenTech Terminal — releases

Signed installers and update feeds for **VenTech Terminal**.

This repository holds **binaries only**. The application source is private.

## Downloads

Take the newest entry under [Releases](../../releases).

| Platform | File |
|---|---|
| macOS (Apple silicon) | `VenTech-Terminal-<version>-arm64.dmg` |
| macOS (Intel) | `VenTech-Terminal-<version>-x64.dmg` |
| Windows | `VenTech-Terminal-<version>-setup.exe` |

The macOS builds are signed with a Developer ID certificate and notarised by
Apple, so they open without a security warning. Windows installers are not yet
signed; SmartScreen will warn until that certificate is in place.

## Updates

The app updates itself from this repository. `latest-mac.yml` and
`latest.yml` are the feeds `electron-updater` reads — they are part of each
release and are not meant to be downloaded by hand.

## Support

[terminal.ventechdigital.com](https://terminal.ventechdigital.com) ·
eli@ventechdigital.com

© VenTech, LLC
