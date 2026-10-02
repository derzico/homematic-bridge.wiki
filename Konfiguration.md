# Konfiguration

[Deutsch](Konfiguration) | [English](Configuration)

Vorlage `config/config_sample.yaml` für private `config/config.yaml` verwenden.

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

Eigenen HCU-Host und vertrauenswürdiges Zertifikat verwenden; TLS-Prüfung nicht pauschal als Problemlösung abschalten. Token-Workflow: `python app/request_token.py` mit erforderlicher HCU-Freigabe. Scans akzeptieren IPv4-Netze mit höchstens 4096 Adressen. Energieintervall: 30–86400 Sekunden, Aufbewahrung: 1–730 lokale Kalendertage, Zeitzone: gültiger IANA-Name. Loxone-Vollsync-Intervall: 0 oder 30–86400 Sekunden.

Browser-Configänderungen werden vor dem Speichern validiert und zur Laufzeit übernommen. Änderungen von HCU-Host/Token/Plugin/TLS führen zum kontrollierten Reconnect. Die Energieseite speichert das Opt-in separat in `config/energy.yaml`, mit Vorrang vor dem Energieblock der Hauptdatei; ungültige Overrides fallen auf die Hauptkonfiguration zurück. Die Sidecar-Datei bewusst entfernen, wenn wieder der Hauptblock gelten soll.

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

`health_stale_seconds` bleibt kompatibel, ist keine Dateialtersgrenze für Health. Readiness erfordert einen gültigen initialisierten Vollsnapshot. API-Key-Priorität: Umgebung `BRIDGE_API_KEY`, interne/Hauptkonfiguration, Key-Datei, erzeugter Key. Vorhandene interne Auth-Overrides haben Vorrang vor der Hauptdatei. Beide Configs, Zertifikat, Passwort-Hash und Daten/Key-Dateien schützen, niemals veröffentlichen. Docker mountet das Config-Verzeichnis für atomare Updates und das Zertifikat separat read-only.
