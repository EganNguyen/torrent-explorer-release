# Torrent Explorer - releases

Public download mirror for **Torrent Explorer**. The source repository is
private; only release binaries and their checksums live here.

## Install

### Homebrew (macOS, Apple Silicon)

```bash
brew tap EganNguyen/torrent-explorer
brew trust EganNguyen/torrent-explorer
brew install --cask torrent-explorer
```

Homebrew quarantines downloads, so the cask removes that flag from the
installed app; it opens without a Gatekeeper prompt. `brew trust` is required
by current Homebrew for third-party taps.

### Scoop (Windows)

```powershell
scoop bucket add torrent-explorer https://github.com/EganNguyen/scoop-torrent-explorer
scoop install torrent-explorer
```

Per-user install, no admin prompt. The archive ships the app and its `player\`
folder together.

### macOS (Apple Silicon, DMG)
1. Download `TorrentExplorer-macos-arm64.dmg`.
2. Open it and drag Torrent Explorer into Applications.
3. The build is ad-hoc signed and **not notarized**, so the first launch of a
   downloaded copy is blocked by Gatekeeper. Allow it once:
   - **macOS 15+**: System Settings -> Privacy & Security -> Security ->
     **Open Anyway**, then confirm.
   - **Older macOS**: right-click the app -> **Open** -> **Open**.
   - Terminal alternative: `xattr -dr com.apple.quarantine /Applications/torrentexplorer.app`

If the app was already moved to Trash by the dialog, drag it out of the DMG
again first.

### Windows (64-bit, installer or portable ZIP)
1. Download `TorrentExplorer-amd64-installer.exe` for a per-user install with
   no admin prompt, or
2. Download `TorrentExplorer-Windows-amd64.zip` / `TorrentExplorer-Windows-arm64.zip`
   and unzip the **whole** archive. Keep the `player\` folder next to the
   executable.

## Notes

- Playback uses a bundled mpv (GPLv2 or later). Its license and source
  reference are shipped inside the app under `player/`.
- Verify downloads against `SHA256SUMS.txt`.
- Windows builds are not code-signed yet, so SmartScreen may warn on first
  launch.
- Source code is not published in this repository.
