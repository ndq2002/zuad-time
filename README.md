<div align="center">

# ZUAD Time

**Enterprise Time & Attendance Platform · Biometric & Edge AI · Cloud SaaS & Air-Gapped Self-Hosted**

[English](README.md) · [简体中文](README.zh-CN.md) · [Deployment & Upgrade Guide](docs/DEPLOYMENT.md)

[![Website](https://img.shields.io/badge/Website-time.uad360.com-0071E3?style=flat-square)](https://time.uad360.com)
[![Cloud Console](https://img.shields.io/badge/Cloud%20SaaS-cloud--time.uad360.com-18A957?style=flat-square)](https://cloud-time.uad360.com)
[![Releases](https://img.shields.io/github/v/release/ndq2002/zuad-time?style=flat-square&color=0071E3&label=Latest%20Release)](https://github.com/ndq2002/zuad-time/releases/latest)
[![Free Tier](https://img.shields.io/badge/Free%20Evaluation-20%20Staff%20%2B%201%20Device-18A957?style=flat-square)](https://github.com/ndq2002/zuad-time/releases/latest)

</div>

---

> **About this repository:** Official **global release hub & documentation** for **ZUAD Time (智勤考勤管理系统)** self-hosted server installers and lightweight offline delta upgrade packages. Every release binary is SHA-256 verified and built from our hardened Rust + PostgreSQL 17 + React release pipeline.  
> **Zero source code is hosted here** — download official packages directly from [GitHub Releases](https://github.com/ndq2002/zuad-time/releases/latest).

---

## Latest Official Downloads (`v2026.12.15`)

All packages include **20 staff + 1 device free evaluation mode** out of the box with no outbound internet required.

| Package | Target Platform | Purpose | Direct Download (Global CDN) |
|---|---|---|---|
| **Linux Docker All-in-One** | Linux `x86_64` (Docker 20.10+) | Fresh air-gapped install (App + PostgreSQL 17 + Nginx) | [`ZUAD-Time-Linux-Docker-AllInOne-x64.tar.gz`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Linux-Docker-AllInOne-x64.tar.gz) ([`.sha256`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Linux-Docker-AllInOne-x64.tar.gz.sha256)) |
| **Linux Docker Delta Upgrade** | Existing Linux Docker install | Lightweight offline upgrade (`~21 MB`) + auto & one-command `--rollback` | [`ZUAD-Time-Linux-Docker-DeltaUpgrade-x64.tar.gz`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Linux-Docker-DeltaUpgrade-x64.tar.gz) ([`.sha256`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Linux-Docker-DeltaUpgrade-x64.tar.gz.sha256)) |
| **Windows One-Click Installer** | Windows 10/11 & Server x64 | Fresh install (No Docker needed · Bundled PG 17 + Native Service) | [`ZUAD-Time-Windows-x64-Setup.exe`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Windows-x64-Setup.exe) ([`.sha256`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Windows-x64-Setup.exe.sha256)) |
| **Windows Offline Delta Upgrade** | Existing Windows install | Lightweight offline upgrade (`~8.5 MB`) + auto & one-command `rollback.cmd` | [`ZUAD-Time-Windows-x64-Upgrade.zip`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Windows-x64-Upgrade.zip) ([`.sha256`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Windows-x64-Upgrade.zip.sha256)) |
| **Combined Checksums** | All platforms | Full SHA-256 manifest | [`SHA256SUMS.txt`](https://github.com/ndq2002/zuad-time/releases/latest/download/SHA256SUMS.txt) |

---

## Why ZUAD Time?

| Capability | Highlights |
|---|---|
| **Native Rust + PostgreSQL 17** | Sub-second payroll & attendance calculation across thousands of employees with minimal RAM footprint |
| **Bilingual Global & Domestic Editions** | Instant `EN / 中文` switch · Integrations for **Microsoft Entra ID, Google Workspace, Slack, BambooHR, Workday** (Global) and **DingTalk, WeCom, Feishu, Hikvision, K230** (Domestic) |
| **Biometric & Edge Vision Terminals** | Dual IR+RGB liveness terminals, K230 RTSP walk-by face recognition, offline edge punch queueing, and 3-way sign-back |
| **Complete Attendance Engine** | Shift templates, flexible/overnight/cross-day rules, shift matrix & holiday calendars, leave/overtime/retroactive approvals, daily & monthly attendance summaries, anomaly tracking, payroll exports, and **Stranger Capture Management** (photo wall/list, opt-in punch backfill, unmatched review queue & 180-day auto-retention) |
| **Safe Air-Gapped Upgrades & Rollback** | Lightweight delta upgrade packages for both Linux Docker (`~21 MB`) and Windows (`~8.5 MB`) with SHA-256 verification, pre-upgrade dual snapshots, homepage & asset health verification, automatic failure rollback, and one-command manual rollback |

---

## Quick Start

### Linux Docker (Fresh Install)
```bash
sha256sum -c ZUAD-Time-Linux-Docker-AllInOne-x64.tar.gz.sha256
docker load -i ZUAD-Time-Linux-Docker-AllInOne-x64.tar.gz
docker run -d --name zuad-time --restart unless-stopped \
  -p 3281:80 \
  -v zuad_time_pgdata:/var/lib/postgresql/data \
  -v zuad_time_data:/var/lib/meeting \
  zuad-time:latest
```
Open `http://<server-ip>:3281` (default admin: `admin` / `admin123`, forced password change on first sign-in).

### Linux Docker (Offline Delta Upgrade & One-Command Rollback)
```bash
mkdir -p zuad-time-upgrade && tar -xzf ZUAD-Time-Linux-Docker-DeltaUpgrade-x64.tar.gz -C zuad-time-upgrade
cd zuad-time-upgrade
sudo ./upgrade.sh --apply       # SHA-256 check + full DB backup + offline overlay + auto-rollback on error
sudo ./upgrade.sh --rollback    # One-command manual rollback to previous container
```

### Windows (Fresh Install & Offline Delta Upgrade)
1. **Fresh Install**: Right-click `ZUAD-Time-Windows-x64-Setup.exe` → **Run as Administrator** → open `http://localhost:3281` (LAN accessible on port `3281`).
2. **Offline Delta Upgrade**: Extract `ZUAD-Time-Windows-x64-Upgrade.zip`, right-click `upgrade.cmd` → **Run as Administrator** (or run `rollback.cmd` to roll back in one click).

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for full production instructions, backup/restore commands (`meeting-db`), and `ZUADTA1` license activation.

---

## Licensing & Support

- Website & Evaluation: [https://time.uad360.com](https://time.uad360.com)
- Perpetual & Enterprise Licensing (`ZUADTA1`): [https://time.uad360.com/quote/](https://time.uad360.com/quote/)
- Email: [andy@uad360.com](mailto:andy@uad360.com)
