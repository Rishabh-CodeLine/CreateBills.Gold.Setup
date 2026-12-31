# CreateBills Gold — Releases & Auto-Update Distribution (`v1.0.0`)

Public distribution repository powering automatic updates (`electron-updater`) and official Windows / macOS installers for **CreateBills Gold** (`gold.createbills.com`).

## Latest Release
- **Version:** `v1.0.0`
- **Download Page:** [GitHub Releases (Latest)](https://github.com/Rishabh-CodeLine/CreateBills.Gold.Setup/releases/latest)

## How Auto-Updates Work
`CreateBills Gold` Desktop is configured with `electron-updater` pointing directly to this repository (`Rishabh-CodeLine/CreateBills.Gold.Setup`).

To publish a new version (`v1.0.0` or future updates):
1. Create a Release tag (e.g. `v1.0.0`) on this repository, or run:
   ```cmd
   set GH_TOKEN=YOUR_GITHUB_PAT
   npm run dist:win --workspace=@createbills-gold/desktop -- --publish always
   ```
2. Attach these generated files from `apps/desktop/release/`:
   - `CreateBills Gold Setup 1.0.0.exe`
   - `CreateBills Gold Setup 1.0.0.exe.blockmap`
   - `latest.yml`
3. For macOS builds (`npm run dist:mac` on a Mac), attach the `.dmg`, `.zip`, `.blockmap`, and `latest-mac.yml` to the same release.
