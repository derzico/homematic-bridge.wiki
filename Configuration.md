# Configuration

[Deutsch](Konfiguration) | [English](Configuration)

Use `config/config_sample.yaml` as a template for private `config/config.yaml`.

```yaml
homematic_hcu: hcu.example.local
homematic_token: <token>
plugin_id: de.schnellniclas.homematic-bridge
ssl_verify: true
ssl_cert_path: config/hcu.crt
require_api_key: true
api_key_file: data/api_key.txt
loxone:
  miniserver_ip:
  udp_port: 7777
  resync_interval_seconds: 300
shelly:
  enabled: false
  subnet: "192.168.1.0/24"
  timeout_sec: 1.5
  username: admin
  password:
  scan_on_startup: false
  scan_interval_hours: 0
energy:
  enabled: false
  interval_seconds: 60
  retention_days: 90
  timezone: Europe/Berlin
```

Use your own HCU host and trusted certificate; do not disable TLS verification as a general workaround. The token workflow is `python app/request_token.py`, completed with the required HCU authorization. Scans accept IPv4 networks with at most 4096 addresses. Energy interval: 30–86400 seconds, retention: 1–730 local calendar days, timezone: valid IANA name. Loxone resync interval: 0 or 30–86400 seconds.

Browser config edits are validated before persistence and applied at runtime. HCU host/token/plugin/TLS edits cause a controlled reconnect. The energy page saves its opt-in separately in `config/energy.yaml`, overriding the main energy block; invalid overrides fall back to the main configuration. Remove that sidecar deliberately if you want the main block to control it again.

## internal_config.yaml

```yaml
system_state_path: data/system_state.json
device_html_path: static/device_overview.html
log_file: logs/bridge.log
log_level: INFO
health_stale_seconds: 60
ack_timeout_seconds: 3
# web_password_hash: <generated-hash>
```

`health_stale_seconds` is retained for compatibility, not a file-age health cutoff. Readiness requires a valid initialized full snapshot. API-key precedence: environment `BRIDGE_API_KEY`, internal/main config, key file, generated key. Existing internal overrides of auth settings take precedence over the main config. Protect both configs, certificates, password hashes and all data/key files; never commit them. Docker mounts the config directory so atomic updates work, and mounts the certificate separately read-only.
