# Tempest Weather Station Console

Tempest Weather Station Console is a Raspberry Pi-focused weather display stack for always-on wall/tablet displays powered by a WeatherFlow Tempest station.

This project is designed to run as a local two-process system:

- Backend service (`TempestBlazorApp`) for WeatherFlow ingest, SignalR broadcast, and health endpoints
- Fullscreen kiosk UI (`Tempest.UI`) for at-a-glance weather display and touch-friendly controls

## What This App Is

This app turns a Raspberry Pi and display into a dedicated, near-real-time weather console for a specific Tempest station.

It is not a generic weather app and requires:

- a Tempest Weather System (Hub + outdoor sensor)
- your WeatherFlow API token
- your station ID (and device ID for backend polling)

## Core Features

- Fullscreen 1024x600 dashboard optimized for a 10.1-inch kiosk-style display
- Current conditions: temperature, feels-like, condition icon, high/low
- Wind panel: speed, gust, direction (degrees + cardinal)
- Additional metrics: humidity, pressure + trend, precipitation, lightning strikes, UV
- 7-day forecast cards with icons and precipitation chance
- Live status indicator and backend health diagnostics banner
- Automatic connection-loss detection and auto-restart behavior
- In-app menu actions: theme selection, restart backend+UI, reboot, exit
- Multi-theme support (switchable in UI)

## App Architecture

- `Tempest.UI` connects to backend SignalR endpoint `/weatherHub`
- `Tempest.UI` reads backend health from `/health` and `/health/details`
- `TempestBlazorApp` runs WebSocket polling via `TempestWebSocketService`
- Install supports `backend-only`, `ui-only`, or `both`

## Start Here

- [Install on Raspberry Pi](Install-on-Raspberry-Pi)
- [App Overview and Features](App-Overview)
- [Required Hardware (Tempest, Raspberry Pi, Display)](Hardware-Requirements)
- [Screenshots](Screenshots)
- [Quick Tour (Annotated UI Walkthrough)](Quick-Tour)
- [Icon Legend](Icon-Legend)

## One-Command Install (No Repo Clone)

On your Raspberry Pi, run this to download and start the installer bootstrap:

```bash
mkdir -p ~/tempest-bootstrap
cd ~/tempest-bootstrap

curl -fsSL https://raw.githubusercontent.com/chrisroden/tempest-weather-pi-console/main/scripts/pi/bootstrap-pi.sh -o bootstrap-pi.sh
curl -fsSL https://raw.githubusercontent.com/chrisroden/tempest-weather-pi-console/main/scripts/pi/install-pi.sh -o install-pi.sh
chmod +x bootstrap-pi.sh
chmod +x install-pi.sh
./bootstrap-pi.sh --download-release \
	--backend-archive-url "https://github.com/chrisroden/tempest-weather-pi-console/releases/download/<tag>/tempest-backend-linux-arm64.tar.gz" \
	--ui-archive-url "https://github.com/chrisroden/tempest-weather-pi-console/releases/download/<tag>/tempest-ui-linux-arm64.tar.gz"
```

Run `bootstrap-pi.sh` as your normal user (no `sudo`). The script uses `sudo` internally for privileged steps.

Replace `<tag>` with a release tag like `v1.2.3`.

Prefer click-download?

- Open:
	- `https://github.com/chrisroden/tempest-weather-pi-console/blob/main/scripts/pi/bootstrap-pi.sh`
	- `https://github.com/chrisroden/tempest-weather-pi-console/blob/main/scripts/pi/install-pi.sh`
- Click `Raw` for each, save as `bootstrap-pi.sh` and `install-pi.sh`, then run:

```bash
mkdir -p ~/tempest-bootstrap
cd ~/tempest-bootstrap
chmod +x bootstrap-pi.sh
chmod +x install-pi.sh
./bootstrap-pi.sh --help
```

Troubleshooting:

- `chmod: cannot access '/home/<user>/install-pi.sh'`: download `install-pi.sh` into the same folder as `bootstrap-pi.sh`.
- `mkdir: cannot create directory '//publish'`: run from a normal writable directory like `~/tempest-bootstrap`, not from `/`.

## Additional Deployment Details

For manual and advanced deployment workflows, see:

- `Deployment Steps.md`
