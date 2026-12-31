# CreateBills Gold — Official Desktop Releases & Auto-Updater Channel

Official public release repository for **CreateBills Gold** (`https://gold.createbills.com/`).  
This repository hosts the Windows, macOS, and Linux desktop installers as well as `latest.yml` and `version.json` for the built-in `electron-updater` auto-update engine.

## Latest Release: `v1.0.0`

| Platform | Edition | File | Size | Download |
| :--- | :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | Setup Installer (NSIS · Recommended) | `CreateBills-Gold-Setup-1.0.0.exe` | 98.86 MB | [Download .exe](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/download/v1.0.0/CreateBills-Gold-Setup-1.0.0.exe) |
| **Windows 10 / 11 (x64)** | Portable Edition (USB Ready) | `CreateBills-Gold-1.0.0.exe` | 87.55 MB | [Download Portable .exe](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/download/v1.0.0/CreateBills-Gold-1.0.0.exe) |
| **macOS 12+ (Apple Silicon)** | DMG Installer (M1–M4) | `CreateBills-Gold-1.0.0-arm64.dmg` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |
| **macOS 12+ (Intel x64)** | DMG Installer | `CreateBills-Gold-1.0.0-x64.dmg` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |
| **Linux (x64)** | AppImage | `CreateBills-Gold-1.0.0-x64.AppImage` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |

## Multi-Platform Publishing
- Push a `v*` tag (or trigger `.github/workflows/release.yml`) in `CreateBills.Gold` with a `SETUP_REPO_TOKEN` secret to automatically build and publish Windows, macOS (Apple Silicon + Intel), and Linux builds directly to this repository.
