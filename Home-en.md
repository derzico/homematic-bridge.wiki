# Homematic Bridge

[Deutsch](Home) | [English](Home-en)

**homematic-bridge** is a Python bridge between Homematic IP (HmIP/HCU) and external systems such as Shelly and Loxone. It provides a web interface and an HTTP API for reading and controlling smart-home devices.

## Overview

| Component | Details |
|---|---|
| Runtime | Python 3.11+, Flask, Waitress |
| Homematic IP | Persistent secure WebSocket to the HCU |
| Shelly | Network scan, relay control, Web UI proxy |
| Loxone | UDP push for HmIP state changes |
| Deployment | Docker Compose |
| Web UI | Dashboard, devices, status, heating, Shelly, configuration |

## Main Features

- Real-time HmIP updates via WebSocket
- Snapshot and delta merge into `data/system_state.json`
- HTTP API for switches, dimmers, RGB lights, thermostats, alarms, and irrigation
- Shelly auto scan with cache and relay control
- Shelly Web UI proxy with configured credentials
- UDP push to Loxone Miniserver
- Password-protected web interface and optional API-key protection
- Docker-friendly persistent data layout

## Architecture

```text
Homematic IP HCU
  |
  | WSS :9001
  v
homematic-bridge
  |-- Web UI / HTTP API :8080
  |-- UDP push -> Loxone Miniserver
  |-- Shelly scan/control -> local network
  `-- data/*.json cache and snapshots
```

## Wiki Pages

| Page | Contents |
|---|---|
| [Installation & Docker](Installation-and-Docker) | Setup, token, Docker Compose, volumes, updates |
| [Configuration](Configuration) | `config.yaml`, `internal_config.yaml`, auth, runtime behavior |
| [Homematic IP](Homematic-IP-en) | WebSocket, supported device types, alarm, thermostat |
| [Shelly](Shelly-en) | Scan, relay control, Web UI proxy |
| [Loxone UDP](Loxone-UDP-en) | UDP format and Loxone Config examples |
| [API Reference](API-Reference) | Endpoints, request bodies, examples |
| [Web Interface](Web-Interface-en) | Dashboard, device views, configuration editor |

## Quick Start

```bash
git clone https://github.com/derzico/homematic-bridge.git
cd homematic-bridge
cp config/config_sample.yaml config/config.yaml
# edit config/config.yaml
docker compose up -d --build
```

Open the web interface at:

```text
http://<bridge-ip>:8080
```

---

*[Deutsch](Home) | [Installation & Docker](Installation-and-Docker) | [Configuration](Configuration)*
