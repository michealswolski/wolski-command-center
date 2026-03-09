# Wolski Command Center
> Raspberry Pi Management Dashboard — React + Node.js

## Overview
Full-stack Raspberry Pi dashboard application built with React and Node.js featuring six management tabs: Overview, Hardware, Health, AI Agent, Domain Hub, and File Manager. Includes a real SSH bridge backend with 26 API routes and one-click deployment scripts for both Windows and macOS.

## Features
- **System Overview** — Real-time CPU, memory, disk, and network monitoring
- **Hardware Tab** — Detailed hardware information and sensor readings
- **Health Diagnostics** — System health scoring with actionable recommendations
- **AI Agent** — Integrated AI automation for common Pi management tasks
- **Domain Hub** — DNS and network domain management
- **File Manager** — Browse, upload, download, and manage files on the Pi
- **One-Click Deploy** — PowerShell (Windows) and Bash (macOS) launcher scripts

## Tech Stack
| Technology | Purpose |
|------------|---------|
| React | Frontend dashboard UI |
| Node.js / Express | Backend SSH bridge server |
| SSH2 | Secure Shell connection to Raspberry Pi |
| PowerShell / Bash | One-click deployment scripts |
| Raspberry Pi OS | Target platform |

## Architecture
```
wolski-command-center/
├── frontend/           — React single-page application
│   └── App.jsx         — All 6 tabs in a single-file component
├── backend/
│   └── server.js       — Express server with 26 SSH bridge API routes
├── deploy-windows.ps1  — One-click Windows launcher
├── deploy-macos.sh     — One-click macOS launcher
└── README.md
```

## Quick Start
**Windows:**
```powershell
.\deploy-windows.ps1
```
**macOS:**
```bash
chmod +x deploy-macos.sh && ./deploy-macos.sh
```

---
*Personal project — Home lab infrastructure*
