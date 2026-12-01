# Tracker

Self-hosted recordkeeping for inventory, protocols, doses, vitals, food, workouts, labs and notes. Tracker does not provide medical or dosing advice.

## Recommended: Docker Desktop or Docker Engine

Docker Desktop on Windows/macOS must use Linux containers. Linux users can use Docker Engine. Release 834 uses a local image build; prebuilt images are planned for a subsequent release.

### Windows PowerShell (Release 834)

Start Docker Desktop. Run the following in PowerShell. It verifies the published ZIP against its approved checksum manifest, builds a Linux container locally, and opens Tracker on loopback. The named volume persists independently of the container.

```powershell
$ErrorActionPreference = "Stop"
$base = "https://github.com/th3sh1z/tracker/releases/download/v834"
$work = Join-Path $env:TEMP ("tracker-" + [guid]::NewGuid())
New-Item -ItemType Directory $work | Out-Null
Invoke-WebRequest "$base/tracker-834.zip" -OutFile "$work/tracker-834.zip"
Invoke-WebRequest "$base/SHA256SUMS.txt" -OutFile "$work/SHA256SUMS.txt"
if ((Get-FileHash "$work/SHA256SUMS.txt").Hash.ToLower() -ne "de8cefda3f8daf4e4c851a5fd1759b8360ca2ff78a88175d151feeabd3159faa") { throw "Manifest mismatch" }
$line = @(Get-Content "$work/SHA256SUMS.txt" | Where-Object { $_ -match '^[a-f0-9]{64}  tracker-834\.zip$' })
if ($line.Count -ne 1 -or (Get-FileHash "$work/tracker-834.zip").Hash.ToLower() -ne ($line[0] -split ' ')[0]) { throw "Archive mismatch" }
Expand-Archive "$work/tracker-834.zip" "$work/source"
@'
FROM python:3.12-slim
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1 TRACKER_DATA_DIR=/data TRACKER_BACKUP_DIR=/data/backups
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends curl tzdata && rm -rf /var/lib/apt/lists/*
COPY . .
RUN bash install.sh && groupadd -g 10001 tracker && useradd -u 10001 -g 10001 -m tracker && mkdir -p /data && chown tracker:tracker /data && chmod 700 /data && chmod -R a+rX /app
USER 10001:10001
VOLUME ["/data"]
EXPOSE 8000
CMD ["/app/.venv/bin/python","-m","uvicorn","app.main:app","--host","0.0.0.0","--port","8000"]
'@ | Set-Content "$work/source/tracker/Dockerfile" -Encoding ASCII
docker build -t tracker:834 "$work/source/tracker"
if ($LASTEXITCODE) { throw "Docker build failed" }
docker run -d --name tracker --restart unless-stopped -p 127.0.0.1:8080:8000 -v tracker-data:/data tracker:834
if ($LASTEXITCODE) { throw "Docker start failed" }
docker logs tracker
```

Open http://localhost:8080 after startup. For macOS or Linux, extract the ZIP, copy the Dockerfile above into the extracted tracker directory, and run the same docker build and docker run commands. Do not overwrite an existing installation. This recipe is a local-build option and has not yet been qualified on Docker Desktop.

### Data, backups and upgrades

Stop the container before making an offline volume backup. Example from a shell in a directory where the backup should be saved:

```sh
docker stop tracker
docker run --rm -v tracker-data:/data:ro -v "${PWD}:/backup" alpine tar -czf /backup/tracker-data-backup.tar.gz -C /data .
docker start tracker
```

Keep the backup private. To upgrade, back up data first, stop and remove only the old container, and start the new image with the same named volume. Do not delete tracker-data or run multiple instances against it. Retain the old image and pre-upgrade backup for rollback.

## Alternative: Debian/Ubuntu VM or unprivileged LXC

No Docker required. Install Python 3.11 or newer, its venv module, curl, and ca-certificates.

```sh
sudo apt-get update
sudo apt-get install -y python3 python3-venv curl ca-certificates
```

Download tracker-834.tar.gz and SHA256SUMS.txt from [Release 834](../../releases/tag/v834). Verify the manifest against the digest above and run `sha256sum --ignore-missing -c SHA256SUMS.txt`. Extract into a new directory, and run the following from the extracted tracker directory as an unprivileged user:

```sh
bash install.sh
mkdir -p "$HOME/.local/share/tracker/data"
chmod 700 "$HOME/.local/share/tracker/data"
TRACKER_DATA_DIR="$HOME/.local/share/tracker/data" .venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Use an SSH tunnel to access port 8000 inside the guest. For automatic startup, create a systemd service using the dedicated account, absolute application path, absolute TRACKER_DATA_DIR and the Uvicorn command above. Stop the service before upgrades, make an offline backup of the whole data directory, install the new version in a separate directory, and switch the service to it. Preserve the data path and retain the old code and backup.

## Security

The application stores sensitive health data. Keep it on loopback by default. Configure authentication and TLS before remote access through a trusted private network or reverse proxy. Keep backups private. The public release contains no personal records or private developer history.
