# CreateBills Gold — Official Desktop Releases & Auto-Updater Channel

Official public release repository for **CreateBills Gold** (`https://gold.createbills.com/`).  
This repository hosts the Windows, macOS, and Linux desktop installers as well as `latest.yml` and `version.json` for the built-in `electron-updater` auto-update engine.

## Latest Release: `v1.1.1`

| Platform | Edition | File | Size | Download |
| :--- | :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | Setup Installer (NSIS · Recommended) | `CreateBills-Gold-Setup-1.1.1.exe` | 98.86 MB | [Download .exe](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/download/v1.1.1/CreateBills-Gold-Setup-1.1.1.exe) |
| **Windows 10 / 11 (x64)** | Portable Edition (USB Ready) | `CreateBills-Gold-1.1.1.exe` | 87.57 MB | [Download Portable .exe](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/download/v1.1.1/CreateBills-Gold-1.1.1.exe) |
| **macOS 12+ (Apple Silicon)** | DMG Installer (M1–M4) | `CreateBills-Gold-1.1.1-arm64.dmg` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |
| **macOS 12+ (Intel x64)** | DMG Installer | `CreateBills-Gold-1.1.1-x64.dmg` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |
| **Linux (x64)** | AppImage | `CreateBills-Gold-1.1.1-x64.AppImage` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |

## What's New in `v1.1.1`
- **Embedded Golden "C" App Icon Everywhere:** Fixed Windows `rcedit` resource embedding (`signExecutable: false`) + Windows `AppUserModelId` so the golden "C" icon displays natively on `CreateBills Gold.exe`, Desktop & Start Menu shortcuts, the uninstaller, and the taskbar.
- Includes all **v1.1.0** Offline Ed25519 Licensing & Free / Pro / Enterprise enforcement features.
