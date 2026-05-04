# Installation und Docker

[Deutsch](Installation-und-Docker) | [English](Installation-and-Docker)

## Voraussetzungen

- Docker und Docker Compose (empfohlen)
- Alternativ: Python 3.11 lokal
- Homematic IP HCU (Home Control Unit) im Netzwerk
- HmIP Auth-Token (einmalig anzufordern)

---

## Schnellstart mit Docker (empfohlen)

### 1. Repository klonen

```bash
git clone https://github.com/derzico/homematic-bridge.git
cd homematic-bridge
```

### 2. Konfiguration anlegen

```bash
cp config/config_sample.yaml config/config.yaml
```

Die Datei `config/config.yaml` nach eigenem Bedarf befüllen – siehe [Konfiguration](Konfiguration).

### 3. Passwort für die Web-Oberfläche setzen

```bash
# Lokal (Python 3.11):
python app/set_password.py

# Oder direkt im Container (nach erstem Start):
docker exec -it homematic-bridge python app/set_password.py
```

Der erzeugte Hash wird in `config/internal_config.yaml` unter `web_password_hash` eingetragen.

### 4. HmIP-Token anfordern (einmalig)

```bash
docker compose run --rm homematic-bridge python app/request_token.py
```

Das Skript führt interaktiv durch den Pairing-Prozess und speichert Token und Plugin-ID in `config/config.yaml`. Während des Pairings muss der blaue Taster an der HCU gedrückt werden.

### 5. Container starten

```bash
docker compose up -d
```

Die Web-Oberfläche ist danach unter `http://<host>:8080` erreichbar.

---

## docker-compose.yml – Erläuterung

```yaml
services:
  homematic-bridge:
    build: .
    container_name: homematic-bridge
    restart: unless-stopped
    ports:
      - "8080:8080"          # HTTP-Server
    environment:
      - TZ=Europe/Vienna     # Zeitzone anpassen
    volumes:
      - ./config/config.yaml:/app/config/config.yaml
      - ./config/internal_config.yaml:/app/config/internal_config.yaml
      - ./config/hcu.crt:/app/config/hcu.crt:ro   # SSL-Zertifikat der HCU (optional)
      - ./data:/app/data     # Laufzeit-Daten (Snapshot, API-Key, Shelly-Cache)
      - ./logs:/app/logs     # Log-Dateien
```

### Volume-Mounts im Detail

| Mount | Zweck |
|---|---|
| `config/config.yaml` | Benutzer-Konfiguration (HmIP-Zugangsdaten, Shelly, Loxone) |
| `config/internal_config.yaml` | Deployment-Einstellungen (Log, Passwort-Hash, Pfade) |
| `config/hcu.crt` | SSL-Zertifikat der HCU – nur nötig wenn `ssl_verify: true` |
| `data/` | Persistente Laufzeit-Daten (wird automatisch befüllt) |
| `logs/` | Log-Dateien (`bridge.log`) |

> **Wichtig:** `config/config.yaml` ist in `.gitignore` – sie enthält Passwörter und Tokens und darf nicht ins Repository!

---

## Lokale Installation ohne Docker

```bash
# Virtuelle Umgebung erstellen
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Abhängigkeiten installieren
pip install -r requirements.txt

# Server starten (benötigt config/config.yaml)
python main.py
```

### Abhängigkeiten

| Paket | Version | Zweck |
|---|---|---|
| Flask | 3.1.x | HTTP-Framework |
| waitress | 3.0.x | WSGI-Server (produktionsreif) |
| websocket-client | 1.9.x | HmIP WebSocket-Verbindung |
| PyYAML | 6.0.x | Konfiguration laden |
| requests | 2.32.x | Shelly HTTP-API |
| Jinja2 | (via Flask) | HTML-Templates |

---

## Verzeichnisstruktur nach dem ersten Start

```
homematic-bridge/
├── config/
│   ├── config.yaml          ← selbst anlegen
│   ├── internal_config.yaml ← Deployment-Einstellungen
│   └── hcu.crt              ← optional
├── data/
│   ├── system_state.json    ← HmIP-Snapshot (auto-generiert)
│   ├── shelly_devices.json  ← Shelly-Cache (nach Scan)
│   ├── api_key.txt          ← auto-generierter API-Key
│   └── secret_key.bin       ← Flask Session-Secret
└── logs/
    └── bridge.log
```

---

## Gesundheitscheck

```bash
curl http://localhost:8080/healthz
```

Antwort:
```json
{
  "ws_connected": true,
  "snapshot_age_ms": 1234,
  "devices_count": 42,
  "pending_requests": 0,
  "status": "ok"
}
```

Status `"degraded"` bedeutet: WebSocket nicht verbunden oder Snapshot älter als 60 Sekunden.

---

*Weitere Seiten: [Home](Home) | [Konfiguration](Konfiguration) | [HmIP](Homematic-IP) | [Shelly](Shelly) | [Loxone](Loxone-UDP) | [API](API-Referenz) | [Web-Interface](Web-Interface)*

---

## Update

```bash
git pull
docker compose up -d --build
docker compose logs -f
```

`config/`, `data/` und `logs/` bleiben durch die Volume-Mounts erhalten. Token und API-Key müssen **nicht** neu generiert werden.

---

## Troubleshooting

| Problem | Lösung |
|---|---|
| `Kein homematic_token` | `docker compose run --rm homematic-bridge python app/request_token.py` ausführen |
| `devices_count: 0` in `/healthz` | Bridge neu starten, triggert `getSystemState` |
| WebSocket verbindet nicht | HCU-Hostname/IP prüfen; bei SSL-Fehlern `ssl_verify: false` setzen |
| `401 Unauthorized` bei API | `X-API-Key`-Header prüfen; Key aus `data/api_key.txt` |
| Login schlägt fehl | Standard-Passwort = API-Key; oder `python app/set_password.py` |
| Logs erscheinen nicht | `log_level` in `internal_config.yaml` auf `info` oder `debug` setzen |
| Shelly-Geräte nicht gefunden | `scan_networks` in config.yaml prüfen; Scan unter `/shelly` manuell starten |
