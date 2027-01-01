# CreateBills Gold — Official Desktop Releases & Auto-Updater Channel

Official public release repository for **CreateBills Gold** (`https://gold.createbills.com/`).  
This repository hosts the Windows, macOS, and Linux desktop installers as well as `latest.yml` and `version.json` for the built-in `electron-updater` auto-update engine.

## Latest Release: `v1.2.0`

| Platform | Edition | File | Size | Download |
| :--- | :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | Setup Installer (NSIS · Recommended) | `CreateBills-Gold-Setup-1.2.0.exe` | 98.86 MB | [Download .exe](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/download/v1.2.0/CreateBills-Gold-Setup-1.2.0.exe) |
| **Windows 10 / 11 (x64)** | Portable Edition (USB Ready) | `CreateBills-Gold-1.2.0.exe` | 87.58 MB | [Download Portable .exe](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/download/v1.2.0/CreateBills-Gold-1.2.0.exe) |
| **macOS 12+ (Apple Silicon)** | DMG Installer (M1–M4) | `CreateBills-Gold-1.2.0-arm64.dmg` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |
| **macOS 12+ (Intel x64)** | DMG Installer | `CreateBills-Gold-1.2.0-x64.dmg` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |
| **Linux (x64)** | AppImage | `CreateBills-Gold-1.2.0-x64.AppImage` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |

## Optional vs. Mandatory (Force) Auto-Updates
Control update behavior remotely via `updatePolicy` in `version.json`:
- **Optional Update (`"mandatory": false`):** Users see a dismissible update banner and choose when to click **Download & Install**.
- **Mandatory / Force Update (`"mandatory": true` or `"minSupportedVersion": "1.2.0"`):** Desktop clients automatically download the update and display an un-dismissible modal until the user restarts to install.
