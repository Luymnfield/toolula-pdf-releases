# Toolula PDF — releases

Installers for the Toolula PDF desktop app and the update manifest
(`latest.json`) the app reads to offer updates. No source code lives here.

Download the newest version from [Releases](https://github.com/Luymnfield/toolula-pdf-releases/releases/latest).
Toolula PDF processes files only on your computer; see https://toolula.com/apps/pdf.

## Install

Toolula PDF is not notarized by Apple and its Windows installer is not code-signed yet, so the first time you open it your system asks you to allow it. You only do this once. Each file's SHA-256 checksum is listed on [toolula.com/apps/pdf](https://toolula.com/apps/pdf#first-launch) if you want to check your download first.

### Mac

1. Double-click the DMG file you downloaded.
2. In the window that opens, drag Toolula PDF onto the Applications folder.
3. Double-click Toolula PDF in your Applications folder.
4. The first time, macOS won't open the app, because it is not notarized by Apple yet. Click **Done**, not **Move to Bin**.
5. Open **System Settings › Privacy & Security**, scroll down to Security and click **Open Anyway** next to Toolula PDF. (macOS 12: System Preferences › Security & Privacy › General.)
6. macOS asks once more: click **Open Anyway**.
7. Confirm with Touch ID or your Mac password.
8. Toolula PDF opens. From now on a normal double-click is enough, and you can eject and delete the DMG.

If macOS says the app is "damaged and can't be opened", run this line in Terminal once, then open it again:

```
xattr -dr com.apple.quarantine "/Applications/Toolula PDF.app"
```

Screenshots of each step: [docs/install](docs/install/README.md).

### Windows

1. Double-click the installer you downloaded.
2. Windows SmartScreen stops it the first time, because the installer isn't signed yet. Click **More info**.
3. Click **Run anyway**.
4. Toolula PDF installs for your user account; no administrator rights needed.
5. Toolula PDF opens. From now on it updates itself.
