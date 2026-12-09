# Rebar Studio · Setup Files & Releases

Official releases, setup files, and update packages for **Rebar Studio** (Local-first Windows 64-bit PDF review & structural detailing workstation).

---

## 📥 Latest Setup Download

| Version | Architecture | Installer Executable | Size | Release Date |
| :--- | :--- | :--- | :--- | :--- |
| **v0.01 (Latest)** | Windows 64-bit | [**RebarStudio-Setup-v0.01.exe**](https://github.com/TheRajaperumal/SIDMax-Releases/releases/download/v0.01/RebarStudio-Setup-v0.01.exe) | 120.6 MB | 2026-12-09 |

---

## 🛠️ Key Capabilities

- **High-DPI PDF Rendering**: Fast, crisp MuPDF rendering tailored for large structural and engineering drawings.
- **Standards-Compliant Annotations**: ISO 32000 PDF annotation export and import compatible with Foxit and Adobe Acrobat.
- **Precision Measurement & CAD Tools**: Linear (`DLI`) and Angular (`DAN`) dimensions, Object Snap (`F3`), and Scale Calibration.
- **Multi-View Workspace**: Split View across Vertical, Horizontal, and Grid modes, plus PDF bookmarks and Bar Schedules.
- **AI Assistance**: Integrated local and cloud AI assistant for structural drawing review workflows.

---

## ⚡ Automated In-App Updates

Rebar Studio includes built-in background auto-updating via GitHub Releases (`TheRajaperumal/SIDMax-Releases`):
- Checks GitHub Releases (`TheRajaperumal/SIDMax-Releases`) automatically or manually via **File → Preferences → Updates → Check for update**.
- Silently downloads `RebarStudio-Setup-v*.exe` in the background.
- Prompts to save/close any open PDFs on quit and silently applies the Inno Setup update (`/VERYSILENT /SUPPRESSMSGBOXES /NORESTART`) so the updated version reflects on next launch.

### Auto-Updater Files
- `latest.yml`: Update manifest containing the latest version, SHA-512 checksum, and package size.
- `RebarStudio-Setup-v0.01.exe`: Windows 64-bit Inno Setup installer executable downloaded and applied by the in-app updater.

---

## 💻 System Requirements
- **Operating System**: Windows 10 / Windows 11 (64-bit)
- **Architecture**: x64
- **Runtime**: Self-contained (No external Node.js or Python required)
