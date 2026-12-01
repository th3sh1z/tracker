# Tracker

Self-hosted personal recordkeeping for inventory, protocols, doses, vitals, food, workouts, labs and notes. Tracker is not medical or dosing advice.

## Docker — recommended

Use Docker Desktop in Linux-container mode on Windows or macOS, or Docker Engine with Compose on Linux. No Python installation or GitHub account is needed. Download the matching release files from [Releases](../../releases). Use AMD64 for standard Intel/AMD PCs and ARM64 for Apple Silicon and ARM Linux.

For Release 835 or later, download the Docker image archive for your architecture and SHA256SUMS.txt from Releases. Verify the archive against the manifest before loading. On Linux, use `sha256sum --ignore-missing -c SHA256SUMS.txt`. On Windows PowerShell use `Get-FileHash -Algorithm SHA256 <filename>` and compare the digest.

### Quick start (Windows PowerShell, macOS or Linux)

From the download directory, substitute the release number and architecture as necessary:

```sh
docker load -i tracker-835-docker-amd64.tar.gz
docker run -d --name tracker --restart unless-stopped --security-opt no-new-privileges --cap-drop ALL -p 127.0.0.1:8080:8000 -v tracker-data:/data tracker:835
```

Open http://localhost:8080. The default binds only to loopback; no network exposure is required. Data lives in the named Docker volume tracker-data, independently of the container and image. Do not run multiple instances against the same volume. Use a different local port if 8080 is occupied. The Docker Desktop Containers screen provides start, stop and log controls.

### Optional Docker Compose deployment

Download and verify the application ZIP or TAR.GZ as well, then extract it. Open a terminal in the extracted tracker directory. In PowerShell:

```powershell
$env:TRACKER_VERSION = "835"
docker compose up -d --no-build
docker compose ps
```

In a Linux/macOS shell:

```sh
export TRACKER_VERSION=835
docker compose up -d --no-build
docker compose ps
```

Set TRACKER_PORT to change the local port. If a prebuilt image is unavailable, build locally from the extracted package: `docker compose build` followed by `docker compose up -d --no-build` (leave TRACKER_VERSION unset to use the local tag). Do not combine this with a running quick-start container.

### Docker upgrades and backups

Stop Tracker with `docker stop tracker` for quick start, or `docker compose down` for Compose (never add -v). Make an offline backup of the entire tracker-data volume, including SQLite, uploads and settings. For example, with the application stopped:

```sh
docker run --rm -v tracker-data:/data:ro -v "${PWD}:/backup" alpine tar -czf /backup/tracker-data-backup.tar.gz -C /data .
```

In PowerShell use the same command. Keep the backup private. Load the new image. For quick start, remove only the stopped container with `docker rm tracker`, then repeat the quick-start command with the new image tag and same volume. For Compose, extract the new application package to a different directory, set TRACKER_VERSION to the new release, and start Compose from that directory. Retain the old image and backup. Rollback requires restoring the corresponding pre-upgrade backup with the old application stopped. Never run `docker compose down -v` unless you intend to erase all records.

## Alternative — Linux VM or LXC

Use a Debian or Ubuntu VM or unprivileged LXC with Python 3.11 or newer, its venv module, curl, and systemd if you want automatic startup. No Docker is required. On Debian/Ubuntu install prerequisites:

```sh
sudo apt-get update
sudo apt-get install -y python3 python3-venv curl ca-certificates
```

Download the application TAR.GZ or ZIP and checksum manifest from Releases, verify the selected archive, and extract into a new directory. Run from the extracted tracker directory as a dedicated unprivileged account:

```sh
bash install.sh
mkdir -p "$HOME/.local/share/tracker/data"
chmod 700 "$HOME/.local/share/tracker/data"
TRACKER_DATA_DIR="$HOME/.local/share/tracker/data" .venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Access through an SSH tunnel (forward a local port to the guest's loopback port 8000). For persistent operation, create a systemd service. Example: assuming the dedicated account is tracker, application files are in /opt/tracker/app-current (the extracted tracker directory), and data is in /var/lib/tracker, create /etc/systemd/system/tracker.service:

```ini
[Unit]
Description=Tracker
After=network.target

[Service]
User=tracker
Group=tracker
WorkingDirectory=/opt/tracker/app-current
Environment=TRACKER_DATA_DIR=/var/lib/tracker
ExecStart=/opt/tracker/app-current/.venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
Restart=on-failure
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

Create the account and directories, give the dedicated user access to the extracted application and data, run the installer as that account, and then run `sudo systemctl daemon-reload && sudo systemctl enable --now tracker`. For remote access, use a properly configured authenticated TLS reverse proxy or trusted VPN. Do not expose the unauthenticated application directly to the internet.

For upgrades, stop the service, back up the entire data directory, extract into a new directory, install dependencies and switch the service's working directory and executable to the new version. Keep TRACKER_DATA_DIR unchanged. Verify your records before removing the previous installation. Restore the old data backup if rolling back.

## Security and privacy

Tracker stores sensitive health records. Keep local backups private, secure the host, and configure authentication and HTTPS for any remote access. The distribution contains no personal records or private developer history.
