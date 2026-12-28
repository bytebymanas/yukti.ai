# Download & Installation Guide

Download directly from [**yuktiai.bytebymanas.me**](https://yuktiai.bytebymanas.me) or use the instant GitHub Release links below:

| Platform | Direct Download | Checksum |
| :--- | :--- | :--- |
| **macOS (Apple Silicon `arm64`)** | [**Yukti-AI-1.0.0-mac-arm64.dmg ↓**](https://github.com/bytebymanas/yukti.ai/releases/latest/download/Yukti-AI-1.0.0-mac-arm64.dmg) *(21 MB)* | [`SHA256SUMS.txt`](https://github.com/bytebymanas/yukti.ai/releases/latest/download/SHA256SUMS.txt) |
| **Windows (`x64` Installer)** | *Coming next* (`Yukti-AI-Setup-1.0.0-win64.exe`) | [`SHA256SUMS.txt`](https://github.com/bytebymanas/yukti.ai/releases/latest/download/SHA256SUMS.txt) |

Or browse all releases on [**GitHub Releases**](https://github.com/bytebymanas/yukti.ai/releases/latest).

---

## macOS (Apple Silicon — M1 / M2 / M3 / M4)

**Requirements:** macOS 12.0 (Monterey) or later · Apple Silicon (`arm64`).

### Install steps
1. Download **`Yukti-AI-1.0.0-mac-arm64.dmg`** from the latest release.
2. Double-click the `.dmg` and click **Agree** on the native license dialog.
3. In the Retina installer window, **drag Yukti AI into Applications**.
4. Eject the mounted disk image from Finder.

### First-launch notice ("Apple could not verify Yukti AI")
Yukti AI is an independent free build without a paid Apple Developer notarization certificate, so macOS Gatekeeper asks once before opening it:

1. Try opening **Yukti AI** from Applications once (you'll see a warning dialog — click **Done** or **Cancel**, do not click Move to Trash).
2. Open **System Settings → Privacy & Security**.
3. Scroll down to the **Security** section and click **Open Anyway** next to *Yukti AI*.
4. Confirm with your Mac password / Touch ID and click **Open**.

*(Alternative terminal shortcut — clears the download quarantine flag only for this app):*
```bash
xattr -cr "/Applications/Yukti AI.app"
```

### Verify checksum (optional)
```bash
shasum -a 256 ~/Downloads/Yukti-AI-1.0.0-mac-arm64.dmg
```
Compare the output against `SHA256SUMS.txt` on the release page.

### Data location & uninstall
- **Your local data:** `~/Library/Application Support/Yukti AI/` (`mentor.db` + `.yukti_api.json`)
- **Uninstall:** Drag **Yukti AI** from Applications to the Trash. To remove all saved history and keys too, delete `~/Library/Application Support/Yukti AI/`.

---

## Windows (64-bit — Windows 10 / 11)

**Requirements:** Windows 10 (1903+) or Windows 11 (`x64`) · Microsoft Edge WebView2 Runtime (pre-installed on Windows 11 and updated Windows 10).

> **v1.0.0 Availability Note:** If the Windows installer (`Yukti-AI-Setup-1.0.0-win64.exe`) is not yet attached to `v1.0.0`, check the latest release notes — Windows binaries are compiled separately on Windows x64 and uploaded when ready.

### Install steps
1. Download **`Yukti-AI-Setup-1.0.0-win64.exe`** (or the portable `.zip`) from the latest release.
2. Double-click the installer (or extract the `.zip` and run `Yukti AI.exe`).

### First-launch notice ("Windows protected your PC")
Because this free release isn't signed with a paid EV code-signing certificate, Windows Defender SmartScreen displays a blue warning on first launch:

1. Click **More info** on the SmartScreen dialog.
2. Confirm the publisher/filename is **`Yukti-AI-Setup-1.0.0-win64.exe`**.
3. Click **Run anyway** and follow the setup wizard.

### Verify checksum (optional, PowerShell)
```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Yukti-AI-Setup-1.0.0-win64.exe" -Algorithm SHA256
```

### Data location & uninstall
- **Your local data:** `%APPDATA%\Yukti AI\` (`mentor.db` + `.yukti_api.json`)
- **Uninstall:** Open **Settings → Apps → Installed apps → Yukti AI → Uninstall**. Your study history stays safely in `%APPDATA%\Yukti AI\` unless you delete that folder manually.

---

## Updating Without Losing Your History

Your study database and API configuration are stored **outside** the app binary (in `Application Support` / `%APPDATA%`). Simply replace the old app with the newer version — all your threads, notes, dashboard stats, and saved key stay intact.

*(For extra peace of mind, export a JSON backup anytime via **Settings → Data → Export JSON**.)*
