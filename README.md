# SK Payroll System — Desktop Starter (Tauri v2)

This starter wraps **SK_Payroll_System_NoAttendance.html** (attendance-free edition with Device ID locking, embedded expiry keys, locked Settings, and Remove License) into a native Windows and macOS desktop app.

## Easiest Way to Build Installers (No Coding Required)
1. Create a new GitHub repository and upload all files from this ZIP (keeping the `dist/`, `src-tauri/`, and `.github/` folders).
2. Go to the **Actions** tab in GitHub and click **Build SK Payroll Desktop** -> **Run workflow**.
3. Once the build finishes, download the **Artifacts** ZIP for Windows (`.exe`/`.msi`) or macOS (`.dmg`).

## Local Build (If Node.js + Rust Are Installed)
```bash
npm install
npx tauri build
```
