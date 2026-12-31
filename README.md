# CreateBills Gold — Official Desktop Releases & Auto-Updater Channel

Official public release repository for **CreateBills Gold** (`https://gold.createbills.com/`).  
This repository hosts the Windows, macOS, and Linux desktop installers as well as `latest.yml` and `version.json` for the built-in `electron-updater` auto-update engine.

## Latest Release: `v1.1.0`

| Platform | Edition | File | Size | Download |
| :--- | :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | Setup Installer (NSIS · Recommended) | `CreateBills-Gold-Setup-1.1.0.exe` | 98.86 MB | [Download .exe](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/download/v1.1.0/CreateBills-Gold-Setup-1.1.0.exe) |
| **Windows 10 / 11 (x64)** | Portable Edition (USB Ready) | `CreateBills-Gold-1.1.0.exe` | 87.56 MB | [Download Portable .exe](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/download/v1.1.0/CreateBills-Gold-1.1.0.exe) |
| **macOS 12+ (Apple Silicon)** | DMG Installer (M1–M4) | `CreateBills-Gold-1.1.0-arm64.dmg` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |
| **macOS 12+ (Intel x64)** | DMG Installer | `CreateBills-Gold-1.1.0-x64.dmg` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |
| **Linux (x64)** | AppImage | `CreateBills-Gold-1.1.0-x64.AppImage` | CI Runner | [View Releases](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest) |

## What's New in `v1.1.0`
- **100% Offline Ed25519 Licensing:** Hardware-bound Machine ID, constant-time HMAC local seals, dual-storage anti-clock-rollback guard, and monotonic 50/month Free invoice quota.
- **Free / Pro / Enterprise Tier Enforcement:** Full backend IPC guards, production DevTools hardening, sidebar quota pill, and offline activation in Settings (`CBG1.*`).
