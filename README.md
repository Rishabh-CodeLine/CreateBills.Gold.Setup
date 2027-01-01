# CreateBills Gold — Official Desktop Releases & Auto-Updater Channel

Official public release repository for **CreateBills Gold** (`https://gold.createbills.com/`).  
This repository hosts the Windows, macOS, and Linux desktop installers as well as `latest.yml` and `version.json` for the built-in `electron-updater` auto-update engine.

## Latest Release: `v1.3.0` *(Mandatory / Force Update)*

| Platform | Edition | File | Size | Download |
| :--- | :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | Setup Installer (NSIS · Recommended) | `CreateBills-Gold-Setup-1.3.0.exe` | 98.86 MB | [Download .exe](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/download/v1.3.0/CreateBills-Gold-Setup-1.3.0.exe) |
| **Windows 10 / 11 (x64)** | Portable Edition (USB Ready) | `CreateBills-Gold-1.3.0.exe` | 87.59 MB | [Download Portable .exe](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/download/v1.3.0/CreateBills-Gold-1.3.0.exe) |
| **macOS 12+ (Apple Silicon)** | DMG Installer (M1–M4) | `CreateBills-Gold-1.3.0-arm64.dmg` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |
| **macOS 12+ (Intel x64)** | DMG Installer | `CreateBills-Gold-1.3.0-x64.dmg` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |
| **Linux (x64)** | AppImage | `CreateBills-Gold-1.3.0-x64.AppImage` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |

## Active Update Policy (`version.json`)
- **`mandatory: true`** / **`minSupportedVersion: "1.3.0"`** — Desktop installs running `< 1.3.0` will automatically download `v1.3.0` and present the mandatory restart modal.
