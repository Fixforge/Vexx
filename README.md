# Vexx
Lightweight monitoring, alerting, and safe remediation toolkit for Linux self-hosters. Includes Telegram alerts, trust dashboard, and bounded auto-remediation policies.
# Vexx — Server monitoring that actually fixes things

**Self-healing server monitoring for home server operators and small production boxes.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## What it does

Vexx watches your server around the clock — disk, RAM, CPU, temperature, and the services you care about. When something goes wrong, it restarts what it can and logs everything to a journal you can inspect anytime. The dashboard shows you the current state of your system at a glance, updated every 5 seconds.

## What "self-healing" means

Most monitoring tools alert you when something breaks. Vexx does one better — it tries to fix it first. If a monitored service goes down, Vexx restarts it automatically and tells you it happened. You wake up to a working server instead of an outage.

## What it monitors

- **Disk** — usage percentage with configurable warning thresholds
- **RAM** — used/available with percentage alerts
- **CPU** — 1-minute and 5-minute load average
- **Temperature** — CPU/system temperature from hardware sensors
- **Services** — systemd service health; auto-restart on failure

## Screenshot

*(Replace with your own screenshot: `docs/screenshot.png`)*

```
┌──────────────────────────────────────────────────────┐
│  Vexx  ·  homelab-server                       live  │
│  Updated 18:29:04                                    │
├────────────┬────────────┬────────────┬───────────────┤
│  Disk     │  RAM       │  CPU Load  │  Temperature  │
│  42%      │  61%       │  23%       │  54.2°C      │
│  ──────   │  ──────    │  1m: 0.45  │  cpu          │
│  ████░░░  │  ██████░░  │  5m: 0.38  │               │
├────────────┴─────────────────────────┬───────────────┤
│  Service Health                      │  Uptime       │
│  ● docker        running            │  47d 3h 12m   │
│  ● nginx         running            │  since 2/10   │
│  ● postgresql    running            │               │
└─────────────────────────────────────┴───────────────┘
```

## Install

One command, no configuration required:

```bash
curl -fsSL https://fixforge.io/vexx/install.sh | bash
```

The installer sets up the monitor as a systemd service, starts the dashboard on port 8080, and opens the firewall. That's it.

**Default dashboard URL:** `http://your-server:8080`

## Configure

Edit `/opt/vexx/config.json` to set your warning thresholds and the services you want monitored:

```json
{
  "thresholds": {
    "disk_pct": { "warn": 75, "crit": 90 },
    "ram_pct":  { "warn": 75, "crit": 90 },
    "cpu_pct":  { "warn": 70, "crit": 90 },
    "temp_c":   { "warn": 70, "crit": 85 }
  },
  "services": ["docker", "nginx", "postgresql"]
}
```

Restart the dashboard after editing:

```bash
sudo systemctl restart vexx-dashboard
```

## How it works

1. The `vexx` service runs as a systemd daemon, checking your system every 60 seconds
2. Events are written to `/opt/vexx/journal.jsonl` — one JSON object per line
3. The dashboard serves the HTML interface and reads from the journal via polling
4. If a monitored service goes down, Vexx attempts a restart automatically
5. All self-healing actions are logged in the journal with timestamps

The dashboard requires no database, no backend, and no internet connection. It runs entirely on your server.

## Requirements

- Linux (systemd required)
- Python 3.8+
- `psutil` Python package (`pip install psutil`)
- `lm-sensors` for temperature monitoring (`apt install lm-sensors`)

## Uninstall

```bash
sudo systemctl stop vexx vexx-dashboard
sudo systemctl disable vexx vexx-dashboard
sudo rm -rf /opt/vexx
sudo rm /etc/systemd/system/vexx.service
sudo rm /etc/systemd/system/vexx-dashboard.service
sudo sed -i '/# vexx-marker/,/^$/d' /etc/crontab
```

## License

MIT — do whatever you want with it. Attribution appreciated.

---

*Vexx is a FixForge product.*
