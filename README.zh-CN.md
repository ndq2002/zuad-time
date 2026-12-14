<div align="center">

# ZUAD Time · 智勤考勤管理系统

**企业级智能考勤与排班管理平台 · 生物识别与边缘视觉 · 云端 SaaS 与离线私有化一体机**

[English](README.md) · [简体中文](README.zh-CN.md) · [部署与离线升级手册](docs/DEPLOYMENT.md)

[![官网](https://img.shields.io/badge/官网-time.uad360.com-0071E3?style=flat-square)](https://time.uad360.com)
[![云控制台](https://img.shields.io/badge/Cloud%20SaaS-cloud--time.uad360.com-18A957?style=flat-square)](https://cloud-time.uad360.com)
[![最新版本](https://img.shields.io/github/v/release/ndq2002/zuad-time?style=flat-square&color=0071E3&label=最新版本)](https://github.com/ndq2002/zuad-time/releases/latest)
[![免费试用](https://img.shields.io/badge/免费评估-20人%20%2B%201台设备-18A957?style=flat-square)](https://github.com/ndq2002/zuad-time/releases/latest)

</div>

---

> **仓库说明：** 本仓库为 **ZUAD Time（智勤考勤管理系统）** 官方海外发行中心与运维文档仓库，仅托管经 SHA-256 校验与端到端实测通过的正式安装包与离线增量更新包（托管于 [GitHub Releases](https://github.com/ndq2002/zuad-time/releases/latest)），**不含任何业务源代码**。

---

## 最新正式版下载（`v2026.12.15`）

本版本已内置全新的 **陌生人抓拍记录管理**（图片墙/列表双视图、本地持久化原图放大、人工核对与二次确认补记考勤、老终端识别异常待核对队列、默认 180 天独立保留与自动清理）。

所有安装包内置 **20 人员 + 1 台考勤设备免费评估配额**，纯局域网离线即装即用。

| 安装/更新包 | 适用平台 | 用途说明 | 海外高速直链（GitHub CDN） |
|---|---|---|---|
| **Linux Docker 全量一体机包** | Linux `x86_64`（Docker 20.10+） | 首次离线部署（内置应用 + PostgreSQL 17 + Nginx） | [`ZUAD-Time-Linux-Docker-AllInOne-x64.tar.gz`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Linux-Docker-AllInOne-x64.tar.gz)（[`.sha256`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Linux-Docker-AllInOne-x64.tar.gz.sha256)） |
| **Linux Docker 轻量离线更新包** | 已装 Linux Docker 环境 | 轻量热更新（`~21 MB`），自动全库备份 + 失败自动回滚 + 一键 `--rollback` | [`ZUAD-Time-Linux-Docker-DeltaUpgrade-x64.tar.gz`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Linux-Docker-DeltaUpgrade-x64.tar.gz)（[`.sha256`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Linux-Docker-DeltaUpgrade-x64.tar.gz.sha256)） |
| **Windows 一键安装包** | Windows 10/11 / Server x64 | 首次安装（免 Docker，内置 PG 17 + 原生系统服务 + 托盘助手） | [`ZUAD-Time-Windows-x64-Setup.exe`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Windows-x64-Setup.exe)（[`.sha256`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Windows-x64-Setup.exe.sha256)） |
| **Windows 轻量离线更新包** | 已装 Windows 版本 | 轻量离线升级（`~8.5 MB`，比全量包小 82%），双快照 + 失败自动回滚 + 一键 `rollback.cmd` | [`ZUAD-Time-Windows-x64-Upgrade.zip`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Windows-x64-Upgrade.zip)（[`.sha256`](https://github.com/ndq2002/zuad-time/releases/latest/download/ZUAD-Time-Windows-x64-Upgrade.zip.sha256)） |
| **全量校验清单** | 全平台 | 全部文件 SHA-256 校验值 | [`SHA256SUMS.txt`](https://github.com/ndq2002/zuad-time/releases/latest/download/SHA256SUMS.txt) |

---

## 快速安装与升级

### 1. Linux Docker 首次部署
```bash
sha256sum -c ZUAD-Time-Linux-Docker-AllInOne-x64.tar.gz.sha256
docker load -i ZUAD-Time-Linux-Docker-AllInOne-x64.tar.gz
docker run -d --name zuad-time --restart unless-stopped \
  -p 3281:80 \
  -v zuad_time_pgdata:/var/lib/postgresql/data \
  -v zuad_time_data:/var/lib/meeting \
  zuad-time:latest
```
浏览器访问 `http://<服务器IP>:3281`（默认管理员 `admin` / `admin123`，首次登录强制改密）。

### 2. Linux Docker 离线增量升级与一键回滚
```bash
mkdir -p zuad-time-upgrade && tar -xzf ZUAD-Time-Linux-Docker-DeltaUpgrade-x64.tar.gz -C zuad-time-upgrade
cd zuad-time-upgrade
sudo ./upgrade.sh --apply       # 校验 + 全库备份 + 断网叠加升级 + 首页/资源验收 + 异常自动回滚
sudo ./upgrade.sh --rollback    # 升级后随时一键回滚至上一版本容器
```

### 3. Windows 首次安装与轻量离线升级
- **首次安装**：右键 `ZUAD-Time-Windows-x64-Setup.exe` → **以管理员身份运行**，完成后访问 `http://localhost:3281`。
- **后续增量升级**：解压 `ZUAD-Time-Windows-x64-Upgrade.zip`，右键 `upgrade.cmd` → **以管理员身份运行**；如需回退，右键 `rollback.cmd` → **以管理员身份运行**。

完整运维、数据备份恢复（`meeting-db`）及 `ZUADTA1` 授权激活说明请参阅 [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)。
