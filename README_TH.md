# Chacha Video Downloader Pro v0.4.0

Windows desktop downloader prototype with Quick Download popup, System Tray, persistent SQLite queue, and Chrome/Edge media URL detector.

## Build
Run `build_windows.bat` on Windows 10/11 with Python 3.11. GitHub Actions workflow `.github/workflows/build-windows.yml` creates a Windows build artifact on push to `main` or manually via Actions > Build Windows EXE and Installer > Run workflow.

## Safety
Only public HTTP(S) URLs are accepted; local/private destinations and credential-bearing URLs are rejected. The app never auto-runs downloaded files and does not send telemetry. These checks reduce risk but cannot guarantee that downloaded media is malware-free; scan files with Microsoft Defender before opening. DRM/paywall/login protections are not bypassed.
