# Tracker

Self-hosted personal recordkeeping for inventory, protocols, doses, vitals, food, workouts, labs and notes. Tracker is not medical or dosing advice.

## Native installation — Linux VM or LXC

Use a Debian or Ubuntu VM or unprivileged LXC with Python 3.11 or newer, its venv module, curl, and systemd if you want automatic startup. No Docker is required. On Debian/Ubuntu install prerequisites:

```sh
sudo apt-get update
sudo apt-get install -y python3 python3-venv curl ca-certificates
```

Download the TAR.GZ or ZIP application package and SHA256SUMS.txt from [Releases](../../releases). From the download directory run `sha256sum --ignore-missing -c SHA256SUMS.txt`, ensure the selected archive is listed as OK, and extract into a new directory. Do not use GitHub's automatically generated source archives. Run from the extracted tracker directory as a dedicated unprivileged account:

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

## Optional Docker deployment on other systems

The application archives also contain a Dockerfile and Compose configuration for users who already have their own Docker environment. Prebuilt images are not distributed by this native release pipeline; Docker is an optional, locally built deployment and is not part of release qualification.

After verifying and extracting an application archive, run from that directory:

```sh
docker compose build
docker compose up -d --no-build
```

Open http://localhost:8080. Set TRACKER_PORT to change the loopback port. Do not expose an unauthenticated instance directly to a network. The named volume tracker-data persists separately from the container. Stop the service and back up the volume before upgrading; never use `docker compose down -v` unless you intend to erase it.

## Security and privacy

Tracker stores sensitive health records. Keep local backups private, secure the host, and configure authentication and HTTPS for any remote access. The distribution contains no personal records or private developer history.
