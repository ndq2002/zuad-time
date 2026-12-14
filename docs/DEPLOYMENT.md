# ZUAD Time — Self-Hosted Deployment, Offline Upgrade & Rollback Guide

## 1. Verify Package Integrity (SHA-256)

Every official release includes `.sha256` sidecars and a combined `SHA256SUMS.txt`.

**Linux / macOS:**
```bash
sha256sum -c ZUAD-Time-Linux-Docker-AllInOne-x64.tar.gz.sha256
```

**Windows (PowerShell):**
```powershell
Get-FileHash .\ZUAD-Time-Windows-x64-Setup.exe -Algorithm SHA256
Get-FileHash .\ZUAD-Time-Windows-x64-Upgrade.zip -Algorithm SHA256
```

---

## 2. Linux Docker All-in-One (Fresh Install)

**Requirements:** Linux `x86_64`, Docker Engine 20.10+, 2 GB RAM, 10 GB free disk. Zero outbound internet required.

```bash
docker load -i ZUAD-Time-Linux-Docker-AllInOne-x64.tar.gz
docker run -d --name zuad-time --restart unless-stopped \
  -p 3281:80 \
  -v zuad_time_pgdata:/var/lib/postgresql/data \
  -v zuad_time_data:/var/lib/meeting \
  zuad-time:latest
```

- Opens on `http://<server-ip>:3281` (LAN HTTP ready out of the box).
- Default administrator: `admin` / `admin123` (forced password change on first login).
- PostgreSQL 17 data (`zuad_time_pgdata`) and uploads/licenses (`zuad_time_data`) persist outside the container image.

### Built-In Backup & Restore CLI (`meeting-db`)
```bash
docker exec zuad-time meeting-db status
docker exec zuad-time meeting-db backup
docker exec zuad-time meeting-db restore /var/lib/meeting/backups/zuad-time-YYYYMMDD-HHMMSS.zip --yes
```

---

## 3. Linux Docker Offline Delta Upgrade (`~21 MB`) & One-Command Rollback

For existing `zuad-time` Docker installations — updates only the application layer over the existing local base image (`--network=none`), preserving all PostgreSQL 17 attendance data, user passwords, device keys, and licenses:

```bash
mkdir -p zuad-time-upgrade
tar -xzf ZUAD-Time-Linux-Docker-DeltaUpgrade-x64.tar.gz -C zuad-time-upgrade
cd zuad-time-upgrade

# Dry-run preflight (verifies SHA-256 & container status without touching service)
sudo ./upgrade.sh

# Execute transactional offline upgrade (backup -> overlay -> health + GET / + /assets/* check -> auto-rollback on error)
sudo ./upgrade.sh --apply
```

**One-Command Manual Rollback** (even after a successful upgrade):
```bash
sudo ./upgrade.sh --rollback
```

---

## 4. Windows Installer (Fresh Install, No Docker Needed)

1. Right-click `ZUAD-Time-Windows-x64-Setup.exe` and choose **Run as Administrator**.
2. Installs bundled PostgreSQL 17 (`127.0.0.1:15488`), native Windows Service (`ZUADTimeService`), and Tray Manager (`ZUADTimeHelper.exe`) into `C:\Program Files\ZUAD-Time`, with persistent data under `C:\ProgramData\ZUAD-Time`.
3. Open `http://localhost:3281` or `http://<lan-ip>:3281`.

---

## 5. Windows Lightweight Offline Delta Upgrade (`~8.5 MB`) & Rollback

For existing Windows installations (`C:\Program Files\ZUAD-Time`):

1. Extract `ZUAD-Time-Windows-x64-Upgrade.zip`.
2. Right-click **`upgrade.cmd`** → **Run as Administrator** (or run in PowerShell: `.\upgrade.ps1 -DryRun` to preview first).
3. The transactional updater automatically:
   - Verifies SHA-256 of every file in the update package (`SHA256SUMS.txt`).
   - Checks installed PG 17 compatibility and guards against accidental downgrades.
   - Stops `ZUADTimeService` cleanly and waits for `postmaster.pid` flush.
   - Creates a dual pre-upgrade snapshot (`app/` + `data/`) under `C:\ProgramData\ZUAD-Time\upgrade-backups\`.
   - Overlays only application files while preserving `postgres\`, `web\face-models\`, database, and licenses.
   - Verifies `/api/health`, `GET /` (`id="root"`), and all `/assets/*` resources; **automatically rolls back** both app and data if any check fails.

**One-Command Manual Rollback:**
- Right-click **`rollback.cmd`** → **Run as Administrator** (restores previous app binary & frontend), or run `.\upgrade.ps1 -Rollback -RestoreData` in an Administrator PowerShell to restore both app and pre-upgrade database snapshot.

---

## 6. ZUADTA1 License Activation

Every fresh installation starts with **20 staff + 1 device free evaluation quota**.
1. Open **Settings → License** in ZUAD Time (`http://<server-ip>:3281/settings-system`).
2. **Online Activation**: Enter your activation code and click **Activate**.
3. **Air-Gapped Offline Activation**: Export your **Hardware Fingerprint**, request a signed `ZUADTA1` `.lic` certificate via [andy@uad360.com](mailto:andy@uad360.com), and import it directly in the console.
