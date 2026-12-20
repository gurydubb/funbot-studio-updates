# studio/

FunBot's release job writes the files in this folder. Don't edit them by hand.

- `latest.json`: the newest FunBot Studio version, its notes, its download, its SHA-256 and its signature. funbot.app reads this file, checks it, and tells Studio when there's an update.
- `FunBot_<version>_x64-setup.exe.sha256`: the SHA-256 of each installer.

This folder stays empty until the first signed release.
