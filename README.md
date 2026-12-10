<div align="center">

# TimeTaskBar (Duty Time Informer)

**Official Public Releases & Verified Installers**

[![Latest Release](https://img.shields.io/github/v/release/fahadarslandev/TimeTaskBar-Releases?style=for-the-badge&color=0078D4&label=Latest%20Release)](https://github.com/fahadarslandev/TimeTaskBar-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%207%20SP1%20%E2%80%93%2011%20(x86%20%2F%20x64)-107C10?style=for-the-badge&logo=windows)](#system-requirements)
[![Runtime](https://img.shields.io/badge/.NET%20Framework-4.6.1%2B-512BD4?style=for-the-badge&logo=dotnet)](#system-requirements)
[![Verification](https://img.shields.io/badge/Installer-SHA--256%20Verified%20%26%20Signed-2EA44F?style=for-the-badge)](#sha-256-integrity-verification)

<p>
  <a href="https://github.com/fahadarslandev/TimeTaskBar-Releases/releases/latest"><strong>⬇️ Download Latest Installer</strong></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/fahadarslandev/TimeTaskBar-Releases/releases"><strong>📦 All Releases</strong></a>
</p>

</div>

---

## Overview

**TimeTaskBar (Duty Time Informer)** is a lightweight Windows desktop & system tray companion built to give employees real-time clarity over daily attendance, duty milestones, and monthly performance without interrupting their workflow.

> **Note:** This repository hosts **official compiled releases and SHA-256 checksums only**. All source code, internal configurations, and credentials live separately and are never included in public packages.

---

## Key Features

- **Live Stay Timer & Reverse Safe Zone Countdown** — Real-time desktop widget (`Large`, `Medium`, `Small`, and `Extra Small`) showing today's `IN` / `OUT` times, total stay duration, and double-click toggle for live reverse countdowns (`Safe Zone` → `Full Duty` → `Shift End`).
- **Desktop-Pinned Widget** — Stays visible on the desktop even when pressing `Win+D` (*Show Desktop*) when set to *Desktop Only* mode.
- **Interactive Attendance Summary KPIs** — Hover over any metric card (*Early Departures*, *Late Days*, *Half Days*, *Overtime Days*, *Full Duty*, *Missing OUT*, *Corrections*, *Holidays*) to see exact matching dates and times, or click a card to filter the attendance grid immediately.
- **Monthly Live Sync & Exports** — Sync current-month attendance, holidays, and corrections on demand, and export clean **CSV (Excel)** or printable **HTML / PDF** reports.
- **Half Day Late Cutoff Rule** — Configurable threshold after grace period end so extended late arrivals are classified accurately as **Half Day** instead of distorting monthly late-coming metrics.
- **Smart Notifications & Morning Welcome Popup** — Once-per-day non-intrusive welcome popup (deferred safely when the workstation is locked) with daily attendance status and milestone alerts.
- **Quick Employee Lookup** — Search employees by code, name, or natural-language queries with offline local cache support.
- **Built-In Automatic Updates** — Daily background update check supporting public **GitHub Releases** or an organization's local update share, protected by strict **SHA-256 verification** and automatic pre-update backup.

---

## System Requirements

| Requirement | Details |
|---|---|
| **Operating System** | Windows 7 SP1, Windows 8, Windows 8.1, Windows 10, Windows 11 (32-bit & 64-bit) |
| **Runtime** | Microsoft **.NET Framework 4.6.1** or later (4.6.1 – 4.8+) |
| **Install Path** | `C:\Program Files\TimeTaskBar` (includes clean Repair / Uninstall wizard) |

---

## Quick Installation

1. Open the [**Latest Release**](https://github.com/fahadarslandev/TimeTaskBar-Releases/releases/latest) page.
2. Download **`TimeTaskBar-Setup-X.X.X.X.exe`** (and optionally **`TimeTaskBar-Setup-X.X.X.X.exe.sha256`**).
3. Run the installer as Administrator and follow the setup wizard.
   - *Tip for Windows SmartScreen:* Because releases use a self-managed Authenticode signature outside public root CAs, first-time downloads may show Windows SmartScreen — click **More info → Run anyway**, or have your IT administrator pre-trust the organization's public certificate.

---

## SHA-256 Integrity Verification

Every release asset includes a matching `.sha256` checksum file. You can verify your download in PowerShell before running it:

```powershell
Get-FileHash .\TimeTaskBar-Setup-*.exe -Algorithm SHA256
```

Compare the printed hash with the contents of `TimeTaskBar-Setup-X.X.X.X.exe.sha256`.

---

## Release Highlights

| Version | Highlights |
|---|---|
| **v1.7.4** | Fixed Protected Queries Custom loading + added **From Git/URL...** remote sync, **Save & Next** auto-save in Setup Wizard, direct inline Administrator Setup UI, live Quick Lookup name autocomplete, and fixed About dialog Close & GitHub links |
| **v1.7.3** | Borderless **Update Found** modal with release change details, periodic background auto-checks (ETag-cached), and guaranteed post-update app relaunch |
| **v1.7.2** | Clean **Fahad Arslan** publisher branding (`TimeTaskBar-CodeSigning.cer`) and simple user-friendly update notifications |
| **v1.7.1** | Clean generic Oracle configuration (zero hardcoded connection presets or organization names) with automated verified GitHub Releases + LAN distribution |
| **v1.7.0** | Interactive Attendance Summary KPI cards with **hover date/detail tooltips** and **click-to-filter** drill-down (`Show All Days` bar, themed holiday modal), plus default LAN update integration |
| **v1.6.9** | Clean installer naming (`TimeTaskBar-Setup-X.X.X.X.exe`), `version.json` manifest, and **Dual-Source Auto-Update** (GitHub Releases + Office LAN Share with SHA-256 verification & backup) |
| **v1.6.8** | Universal **AnyCPU** build + **.NET Framework 4.6.1+** + **Windows 7 SP1 – Windows 11 (x86/x64)** support + SHA-256 Authenticode code signing |
| **v1.6.7** | Configurable **Half Day Late Cutoff** (`02:00` after grace end) across Dashboard, Attendance Summary, Exports, Quick Check, Welcome Popup, and Notifications |

---

<div align="center">

Crafted with care by **Fahad Arslan**

</div>
