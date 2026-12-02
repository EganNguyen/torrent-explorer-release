# Torrent Explorer - releases

Public download mirror for **Torrent Explorer**. The source repository is
private; only release binaries and their checksums live here.

## Install

### macOS (Apple Silicon)
1. Download `TorrentExplorer-macos-arm64.dmg`.
2. Open it and drag Torrent Explorer into Applications.
3. First launch: right-click the app and choose **Open** (the build is ad-hoc
   signed, not notarized).

### Windows (64-bit)
1. Download `TorrentExplorer-amd64-installer.exe` for a per-user install with
   no admin prompt, or
2. Download `TorrentExplorer-Windows-amd64.zip` / `TorrentExplorer-Windows-arm64.zip`
   and unzip the **whole** archive. Keep the `player\` folder next to the
   executable.

## Notes

- Playback uses a bundled mpv (GPLv2 or later). Its license and source
  reference are shipped inside the app under `player/`.
- Verify downloads against `SHA256SUMS.txt`.
- Builds are not code-signed or notarized yet, so SmartScreen and Gatekeeper may
  warn on first launch.
- Source code is not published in this repository.
