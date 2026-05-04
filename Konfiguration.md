# Konfiguration

[Deutsch](Konfiguration) | [English](Configuration)

Die Bridge verwendet zwei Konfigurationsdateien:

| Datei | Zweck | In Git |
|---|---|---|
| `config/config.yaml` | Benutzer-Konfiguration (Zugangsdaten, Geräte) | Nein (gitignored) |
| `config/internal_config.yaml` | Deployment-Einstellungen (Pfade, Log, Passwort-Hash) | Ja |

---

## config.yaml

Vorlage: `config/config_sample.yaml`

### Homematic IP

```yaml
homematic_hcu: hcu1-E461.local   # Hostname oder IP der HCU
homematic_token:                  # HmIP Auth-Token (via request_token.py)
ssl_cert_path:                    # Pfad zum HCU-Zertifikat (optional)
ssl_verify: false                 # TLS-Prüfung (im Dev-Modus false)
plugin_id:                        # Plugin-ID (via request_token.py)
friendly_name:
  en: "Homematic HTTP Bridge"
  de: "Homematic HTTP Bridge"
```

| Option | Typ | Pflicht | Beschreibung |
|---|---|---|---|
| `homematic_hcu` | string | Ja | Hostname oder IP der Homematic HCU |
| `homematic_token` | string | Ja | Auth-Token für die WebSocket-Verbindung |
| `plugin_id` | string | Ja | Plugin-ID, die beim Token-Request vergeben wurde |
| `ssl_cert_path` | string | Nein | Pfad zum HCU-SSL-Zertifikat (z.B. `config/hcu.crt`) |
| `ssl_verify` | bool | Nein | TLS-Prüfung aktivieren (Standard: `false`) |
| `friendly_name` | dict | Nein | Anzeigename der Bridge (mehrsprachig) |

### Loxone UDP Push

```yaml
loxone:
  miniserver_ip:    # z.B. 192.168.1.100 (leer lassen = deaktiviert)
  udp_port: 7777
```

| Option | Typ | Beschreibung |
|---|---|---|
| `miniserver_ip` | string | IP des Loxone Miniservers. Leer = Loxone-Push deaktiviert |
| `udp_port` | int | UDP-Port am Miniserver (Standard: 7777) |

### Shelly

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

| Option | Typ | Beschreibung |
|---|---|---|
| `enabled` | bool | Shelly-Integration aktivieren |
| `subnet` | string | Netzwerk für den IP-Sweep (CIDR-Notation) |
| `timeout_sec` | float | Timeout pro IP beim Scan (Standard: 1.5 s) |
| `username` | string | HTTP-Benutzername für passwortgeschützte Shellys |
| `password` | string | HTTP-Passwort |
| `scan_on_startup` | bool | Automatischer Scan beim Serverstart |
| `scan_interval_hours` | float | Zyklischer Scan (0 = deaktiviert, z.B. 24 = täglich) |

### API-Authentifizierung

```yaml
api_key:                        # optional: eigenen Key eintragen
require_api_key: true           # false = API ohne Key erreichbar
api_key_file: data/api_key.txt  # Fallback-Datei (wird automatisch erzeugt)
```

| Option | Typ | Beschreibung |
|---|---|---|
| `api_key` | string | Fester API-Key. Leer = aus `api_key_file` laden oder auto-generieren |
| `require_api_key` | bool | API-Key-Prüfung aktivieren (Standard: `true`) |
| `api_key_file` | string | Pfad zur API-Key-Datei (Fallback) |

> **Hinweis:** Wenn `require_api_key: false`, ist die API ohne Authentifizierung erreichbar. Dies sollte nur in gesicherten Netzwerken verwendet werden.

---

## internal_config.yaml

Diese Datei steuert Deployment-Parameter und wird mit ins Repository eingecheckt.

```yaml
system_state_path: data/system_state.json
device_html_path: static/device_overview.html
log_file: logs/bridge.log
log_level: error
log_rotate: true
health_stale_seconds: 60
# web_password_hash: pbkdf2:sha256:...
```

| Option | Typ | Beschreibung |
|---|---|---|
| `system_state_path` | string | Pfad zum HmIP-Snapshot (JSON) |
| `log_file` | string | Pfad zur Log-Datei |
| `log_level` | string | Log-Level: `debug`, `info`, `warning`, `error` |
| `log_rotate` | bool | Tägliche Log-Rotation aktivieren |
| `health_stale_seconds` | int | Ab wann gilt ein Snapshot als veraltet (Standard: 60 s) |
| `web_password_hash` | string | Passwort-Hash für die Web-Oberfläche (via `set_password.py`) |

---

## Passwort setzen

```bash
python app/set_password.py
```

Das Skript fragt das gewünschte Passwort ab und schreibt den Hash direkt in `config/internal_config.yaml`.

## Token anfordern

```bash
python app/request_token.py
```

Einmaliger Pairing-Vorgang mit der HCU. Token und Plugin-ID werden automatisch in `config/config.yaml` eingetragen. Während des Pairings muss der blaue Taster an der HCU gedrückt werden.

## Konfiguration zur Laufzeit ändern

Die Konfiguration kann auch über die Web-Oberfläche unter `/config` bearbeitet werden. Änderungen werden sofort übernommen, ohne Neustart.

---

*Weitere Seiten: [Home](Home) | [Installation](Installation-und-Docker) | [HmIP](Homematic-IP) | [Shelly](Shelly) | [Loxone](Loxone-UDP) | [API](API-Referenz) | [Web-Interface](Web-Interface)*

---

## Sicherheit

> **Hinweis:** Die Bridge kommuniziert über **HTTP (Port 8080)** ohne TLS. API-Key und Session-Cookies sind im Netzwerktraffic im Klartext sichtbar. Im lokalen Heimnetz ist das Risiko begrenzt. Für externen Zugriff empfiehlt sich ein **TLS-Reverse-Proxy** (z. B. Caddy, Nginx).

### SSL/TLS zur HCU (optional)

Standardmäßig ist `ssl_verify: false`. Für eine verifizierte Verbindung:

**1. Zertifikat von der HCU herunterladen:**

```bash
openssl s_client -connect <HCU-IP>:9001 -showcerts </dev/null 2>/dev/null \
  | openssl x509 -outform PEM > config/hcu.crt
```

**2. `config/config.yaml` anpassen:**

```yaml
ssl_verify: true
ssl_cert_path: config/hcu.crt
```

**3. Bridge neu starten.**

> Das HCU-Zertifikat ist auf den internen CN ausgestellt (z. B. `HCU1-3014F711A00045E26991E461`), nicht auf den mDNS-Hostname. Die Hostname-Prüfung wird daher intern deaktiviert, die Zertifikatsprüfung bleibt aktiv.

> `*.crt`-Dateien sind in `.gitignore` eingetragen und werden nicht ins Repository eingecheckt.
