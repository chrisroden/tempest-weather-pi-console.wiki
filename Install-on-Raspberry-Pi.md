# Install on Raspberry Pi

This project includes an interactive installer that detects Raspberry Pi OS flavor and configures backend/UI services.

Before installing, review:

- [App Overview and Features](App-Overview)
- [Required Hardware (Tempest, Raspberry Pi, Display)](Hardware-Requirements)
- [Screenshots](Screenshots)

## Quickstart (Recommended, No Repo Clone)

Run bootstrap directly on the Pi:

```bash
mkdir -p ~/tempest-bootstrap
cd ~/tempest-bootstrap

curl -fsSL https://raw.githubusercontent.com/chrisroden/tempest-weather-pi-console/main/scripts/pi/bootstrap-pi.sh -o bootstrap-pi.sh
chmod +x bootstrap-pi.sh
./bootstrap-pi.sh --download-release \
	--backend-archive-url "https://github.com/chrisroden/tempest-weather-pi-console/releases/download/<tag>/tempest-backend-linux-arm64.tar.gz" \
	--ui-archive-url "https://github.com/chrisroden/tempest-weather-pi-console/releases/download/<tag>/tempest-ui-linux-arm64.tar.gz"
```

Run `bootstrap-pi.sh` as your normal user (no `sudo`). The script uses `sudo` internally for privileged steps.

Replace `<tag>` with a release tag like `v1.2.3`.

After you approve the install summary, the installer performs final service checks.
It may pause at `Service status:` for a few minutes on first run while backend/UI start.

Common errors and fixes:

- `mkdir: cannot create directory '//publish'`
	- Cause: bootstrap was run from an unexpected path and resolved repo root as `/`.
	- Fix: run from a user-writable folder like `~/tempest-bootstrap` as shown above.

## Quickstart (From Cloned Repo)

If you already cloned the repository, run from repo root:

```bash
chmod +x scripts/pi/*.sh
./scripts/pi/bootstrap-pi.sh
```

What bootstrap does:

- installs prerequisites (`curl`, `jq`, `tar`)
- for `--build-local` (default): installs or upgrades **.NET 10 SDK** (+ runtimes) when missing or older than 10.x, then publishes backend/UI to `publish/backend` and `publish/ui`
- for `--download-release`: skips the SDK install (release archives are self-contained)
- launches `install-pi.sh` with those publish directories

If you prefer prebuilt artifacts instead of building on the Pi (from a cloned repo):

```bash
./scripts/pi/bootstrap-pi.sh \
	--download-release \
	--backend-archive-url "https://example.com/tempest-backend-linux-arm64.tar.gz" \
	--ui-archive-url "https://example.com/tempest-ui-linux-arm64.tar.gz"
```

## Unattended Install (Config File)

Create a private config file:

```bash
cp scripts/pi/install.env.example scripts/pi/install.env
nano scripts/pi/install.env
chmod 600 scripts/pi/install.env
```

Then run:

```bash
./scripts/pi/bootstrap-pi.sh --config scripts/pi/install.env --yes
```

`install-pi.sh` also supports direct non-interactive usage:

```bash
./scripts/pi/install-pi.sh \
	--mode both \
	--install-root /opt/tempest \
	--service-user pi \
	--backend-source "$PWD/publish/backend" \
	--ui-source "$PWD/publish/ui" \
	--token "<token>" \
	--station-id 12345 \
	--device-id 67890 \
	--port 5000 \
	--backend-url "http://localhost:5000" \
	--stale-threshold-seconds 15 \
	--theme Default \
	--enable-at-boot yes \
	--yes
```

Useful extra flags:

- `--dry-run` validates and prints summary without making changes
- `--write-config <file>` writes an env file from interactive answers

## What It Installs

- `tempest-backend.service` for `TempestBlazorApp`
- `tempest-ui.service` for `Tempest.UI` (desktop installs)
- Production appsettings generated from your prompted values

## Supported Modes

- `backend-only`
- `ui-only`
- `both` (default on desktop-capable Pi OS)

On Lite/headless systems, installer defaults to `backend-only` and warns before UI install.

## Run the Installer

From the repo root on your Raspberry Pi:

```bash
chmod +x scripts/pi/install-pi.sh scripts/pi/uninstall-pi.sh scripts/pi/reconfigure-pi.sh
./scripts/pi/install-pi.sh
```

The installer prompts for:

- install mode
- install root (default `/opt/tempest`)
- service user
- backend/ui publish directories
- WeatherFlow API token, station ID, device ID
- backend port and UI backend URL
- UI theme
- enable at boot

## OS Flavor Detection

The installer auto-detects:

- architecture (`arm64`, `armhf`)
- OS codename (`trixie`, `bookworm`, etc.)
- desktop presence (for UI viability)

## Manage Installation

Reconfigure interactively:

```bash
./scripts/pi/reconfigure-pi.sh
```

Uninstall:

```bash
./scripts/pi/uninstall-pi.sh
```

Uninstall removes `/opt/tempest` and leftover `/opt/tempest.bak.pre-update-*` backup copies.

Smoke test after install:

```bash
chmod +x scripts/pi/smoke-test-pi.sh
./scripts/pi/smoke-test-pi.sh
```

For desktop installs where UI must be running too:

```bash
./scripts/pi/smoke-test-pi.sh --mode both
```

## Release Artifacts For Download Mode

The workflow `.github/workflows/release-pi-artifacts.yml` builds release tarballs for:

- `linux-arm64`
- `linux-arm`

It runs on tag pushes (`v*.*.*`) or manually (`workflow_dispatch`) and uploads:

- `tempest-backend-<rid>.tar.gz`
- `tempest-ui-<rid>.tar.gz`

Use those URLs with bootstrap download mode:

```bash
./scripts/pi/bootstrap-pi.sh \
	--download-release \
	--backend-archive-url "https://github.com/<owner>/<repo>/releases/download/<tag>/tempest-backend-linux-arm64.tar.gz" \
	--ui-archive-url "https://github.com/<owner>/<repo>/releases/download/<tag>/tempest-ui-linux-arm64.tar.gz"
```

## Logs and Status

```bash
sudo systemctl status tempest-backend
sudo systemctl status tempest-ui
sudo journalctl -u tempest-backend -f
sudo journalctl -u tempest-ui -f
```

## UI Restart, Exit, Reboot, and Update (passwordless sudo)

The in-app controls run as the **service user** (the account in `tempest-ui.service` / `tempest-backend.service`) with no interactive password prompt.

- **Restart Service & UI** — `sudo systemctl restart tempest-backend.service`, wait for `/health`, then `sudo systemctl restart tempest-ui.service`
- **Exit** — `sudo systemctl stop` both units (stays down; does not use `pkill`)
- **Reboot** — `sudo /usr/sbin/reboot`
- **About → Check for updates** — compares `/opt/tempest/VERSION` to the latest GitHub release (no sudo). If you are already current, About says so. If a newer release exists, **Update now** appears.
- **About → Update now** — `sudo -n /usr/local/sbin/tempest-update` (runs `/opt/tempest/install-pi.sh --update --yes --keep-ui-running`) and streams progress in the dialog. On success, tap **Restart** (the UI is not restarted automatically).

`install-pi.sh` writes a dedicated sudoers drop-in and update helper on install and update:

- File: `/etc/sudoers.d/tempest`
- Helper: `/usr/local/sbin/tempest-update` (root-owned)
- Installer copy: `/opt/tempest/install-pi.sh` (root-owned `755`)
- Allows passwordless for the service user only:
  - `systemctl restart|stop|start` for `tempest-backend.service` and `tempest-ui.service`
  - `/usr/sbin/reboot`
  - `/usr/local/sbin/tempest-update`

In-app **Restart** uses `systemctl` (not home-directory scripts). **Exit** uses `systemctl stop` so units stay down (unlike `pkill`, which races with `Restart=always`).

Existing Pis need **one** CLI update or reinstall of a release that writes the helper and extra sudoers line before About can apply updates:

```bash
sudo /opt/tempest/install-pi.sh --update --yes
```

`--update` rewrites `/etc/sudoers.d/tempest` and `/usr/local/sbin/tempest-update` on every run, including when you are already on the latest release, so a Pi with a missing or stale sudoers file (Restart/Exit/Reboot do nothing) is repaired by the same command. `--update` also deletes leftover `/opt/tempest.bak.pre-update-*` directories (full copies of the install from earlier versions). That runs even when you are already on the latest release, so after this installer is on the Pi you can reclaim disk with the same command. Extract dirs under `/tmp` are removed when the update finishes or fails.

When applying a newer release, `--update` also best-effort installs/upgrades the system **.NET 10** runtime (`dotnet` + `aspnetcore` under `/usr/share/dotnet`) if it is missing or older than 10.x. Release app binaries are self-contained, so a runtime install failure does not abort the app update.

To reclaim space on a Pi that still has the old copies:

```bash
sudo rm -rf /opt/tempest.bak.pre-update-*
```

**Update runs but the version does not change:** installers up to and including v1.1.15 could exit at the end of `--update` (after swapping binaries, before writing `/opt/tempest/VERSION`, refreshing `/opt/tempest/install-pi.sh`, or restarting services), so About kept showing the old version and every later update reran the same stale installer. Fixed in v1.1.16. To recover, run the fixed installer from `main` once:

```bash
curl -fsSL https://raw.githubusercontent.com/chrisroden/tempest-weather-pi-console/main/scripts/pi/install-pi.sh | sudo bash -s -- --update --yes
```

After that, in-app and CLI updates work normally. Confirm with `cat /opt/tempest/VERSION`.

Manual repair if needed (replace `SERVICE_USER` with your service user from `User=` in the unit file):

```bash
sudo tee /etc/sudoers.d/tempest >/dev/null <<'EOF'
SERVICE_USER ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart tempest-backend.service, /usr/bin/systemctl restart tempest-ui.service, /usr/bin/systemctl stop tempest-backend.service, /usr/bin/systemctl stop tempest-ui.service, /usr/bin/systemctl start tempest-backend.service, /usr/bin/systemctl start tempest-ui.service, /usr/sbin/reboot
SERVICE_USER ALL=(ALL) NOPASSWD: /usr/local/sbin/tempest-update
EOF
sudo chmod 440 /etc/sudoers.d/tempest
sudo visudo -cf /etc/sudoers.d/tempest
sudo -u SERVICE_USER sudo -n -l
```

Notes:

- Match the user to `User=` in `/etc/systemd/system/tempest-ui.service`.
- Prefer this narrow `NOPASSWD` rule; full passwordless sudo for the account is not required.
- If the rule names a different account (for example an old default user) or uses `PASSWD:` instead of `NOPASSWD:`, Restart/Reboot/Exit/Update will fail.


## Advanced Manual Flow

If you need full manual deployment or troubleshooting steps, use `Deployment Steps.md`.
