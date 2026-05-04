# Configuration

[Deutsch](Konfiguration) | [English](Configuration)

The bridge uses two configuration files:

| File | Purpose | In Git |
|---|---|---|
| `config/config.yaml` | User configuration | No |
| `config/internal_config.yaml` | Internal deployment settings | Yes, with safe defaults |

Use `config/config_sample.yaml` as the template for `config/config.yaml`.

## Homematic IP

```yaml
homematic_hcu: hcu1-E461.local
homematic_token:
ssl_cert_path:
ssl_verify: false
plugin_id:
```

| Key | Description |
|---|---|
| `homematic_hcu` | Hostname or IP address of the HCU |
| `homematic_token` | HmIP token requested with `app/request_token.py` |
| `ssl_cert_path` | Optional custom certificate path |
| `ssl_verify` | Enables or disables certificate verification |
| `plugin_id` | Optional plugin identifier sent to the HCU |

## Loxone UDP Push

```yaml
loxone:
  miniserver_ip: 192.168.1.100
  udp_port: 7777
```

If `miniserver_ip` is empty or the block is missing, UDP push is disabled.

## Shelly

```yaml
shelly:
  enabled: false
  subnet: "192.168.1.0/24"
  timeout_sec: 1.5
  username: admin
  password:
  scan_on_startup: false
  scan_interval_hours: 0
```

| Key | Description |
|---|---|
| `enabled` | Enables Shelly scan and web UI integration |
| `subnet` | CIDR subnet scanned for Shelly devices |
| `timeout_sec` | Timeout per IP during the scan |
| `username` / `password` | Credentials for protected Shelly devices |
| `scan_on_startup` | Runs a scan during startup |
| `scan_interval_hours` | Periodic scan interval, `0` disables it |

## API Authentication

```yaml
api_key:
require_api_key: true
api_key_file: data/api_key.txt
```

When `require_api_key` is enabled, API clients must send:

```http
X-API-Key: <key>
```

If `api_key` is empty, the bridge can use the fallback key from `api_key_file`.

## Web Login

The web UI uses session cookies. Set the password with:

```bash
docker compose exec homematic-bridge python app/set_password.py
docker compose restart
```

The generated session secret is stored in `data/secret_key.bin`, so sessions survive container restarts when `data/` is persisted.

## Runtime Changes

The configuration editor writes `config/config.yaml`. Some settings can be applied immediately, but infrastructure-level changes such as HCU connection details or auth behavior may still require a restart.

---

*[Installation](Installation-and-Docker) | [Homematic IP](Homematic-IP-en) | [Shelly](Shelly-en)*
