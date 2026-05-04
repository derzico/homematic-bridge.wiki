# Installation & Docker

[Deutsch](Installation-und-Docker) | [English](Installation-and-Docker)

This page describes the recommended Docker Compose setup and the optional local Python setup.

## Requirements

- Docker and Docker Compose
- Network access to the Homematic IP Control Unit (HCU)
- HmIP auth token
- Optional: Loxone Miniserver IP/port
- Optional: Shelly devices in a reachable local subnet

## Docker Quick Start

```bash
git clone https://github.com/derzico/homematic-bridge.git
cd homematic-bridge
cp config/config_sample.yaml config/config.yaml
```

Edit `config/config.yaml`, then start the bridge:

```bash
docker compose up -d --build
```

The web interface is available at:

```text
http://<bridge-ip>:8080
```

## Persistent Data

The Docker setup keeps runtime files in mounted directories:

| Path | Purpose |
|---|---|
| `config/config.yaml` | User configuration |
| `config/internal_config.yaml` | Internal settings such as web login hash |
| `data/system_state.json` | HmIP snapshot and merged deltas |
| `data/shelly_devices.json` | Shelly discovery cache |
| `data/api_key.txt` | Generated API key fallback |
| `data/secret_key.bin` | Flask session secret |

## Getting the HmIP Token

Request the Homematic token once before the first production start:

```bash
docker compose run --rm homematic-bridge python app/request_token.py
```

Follow the interactive instructions and store the token in `config/config.yaml`.

## Web Login Password

Set or change the web login password with:

```bash
docker compose exec homematic-bridge python app/set_password.py
docker compose restart
```

## Updating

```bash
git pull
docker compose up -d --build
```

Check logs:

```bash
docker compose logs -f
```

## Local Python Setup

```bash
pip install -r requirements.txt
cp config/config_sample.yaml config/config.yaml
python main.py
```

Local mode is useful for development and testing. Docker Compose is recommended for deployment.

## Health Check

```bash
curl http://<bridge-ip>:8080/healthz
```

## Troubleshooting

| Symptom | Check |
|---|---|
| Web UI does not open | Container status, port `8080`, firewall |
| HmIP does not connect | HCU hostname/IP, token, certificate settings |
| Shelly devices are missing | `shelly.enabled`, subnet, credentials, local firewall |
| Loxone receives nothing | `loxone.miniserver_ip`, UDP port, Loxone UDP input |

---

*[Home](Home-en) | [Configuration](Configuration) | [API Reference](API-Reference)*
