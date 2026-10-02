# Installation und Docker

[Deutsch](Installation-und-Docker) | [English](Installation-and-Docker)

```sh
git clone https://github.com/derzico/homematic-bridge.git
cd homematic-bridge
cp config/config_sample.yaml config/config.yaml
```

Zuerst HCU-Host/Token, Zertifikat und optionale Integrationen konfigurieren. Token über `app/request_token.py` beziehen und Plugin an der HCU freigeben. Die Compose-Datei mountet `config/hcu.crt`; vor dem Start das tatsächliche Zertifikat bereitstellen, kein leeres Verzeichnis gleichen Namens.

```sh
docker compose up -d --build
curl --fail http://127.0.0.1:8080/healthz
```

Web-Oberfläche: http://<bridge-host>:8080. Login-Fallback ist der API-Key, sofern kein Web-Passwort-Hash gesetzt ist. Eigenes Passwort über `python app/set_password.py` in der Installationsumgebung setzen. Zugriff im vertrauenswürdigen LAN oder über geschützten Reverse-Proxy halten.

## Persistente Mounts

| Host | Container | Zweck |
| --- | --- | --- |
| `./config` | `/app/config` | Beschreibbares Verzeichnis, atomare Config-/Energieupdates |
| `./config/hcu.crt` | `/app/config/hcu.crt` | Zertifikat separat read-only |
| `./data` | `/app/data` | Snapshot, Shelly-Cache, API-/Session-Schlüssel, optionale Energie-SQLite |
| `./logs` | `/app/logs` | Logs |

## Gesichertes Update / Rückfall

Zuerst Code, Config und Daten sichern; Backups enthalten Geheimnisse und bleiben geschützt. Bisheriges Docker-Image und Compose-Datei festhalten/aufbewahren. Zugangsdaten nicht durch Vorlagen ersetzen. Neues Image vor dem Neustart bauen/testen. Tests verwenden simulierten Geräteverkehr und können mit `docker run --rm --network none <neues-image> python -m pytest -q` laufen. `--build-arg BRIDGE_BUILD_SHA=<commit>` dokumentiert die Herkunft.

Nach dem Update `/healthz` mit status ok/snapshot_ready true und Docker healthy prüfen; Version/Build unter `/diagnostics`. Beim Rückfall aktuelle Config/Daten behalten und passendes altes Image/Compose verwenden. Keine blinde Datenrücksicherung: Sie kann aktuelle Schlüssel/Zustände ersetzen. `restart: unless-stopped` startet einen nur unhealthy markierten Container nicht neu. WebSocket-Recovery erfolgt in der Anwendung.
