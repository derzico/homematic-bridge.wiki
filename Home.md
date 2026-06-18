# Homematic Bridge

[Deutsch](Home) | [English](Home-en)

**homematic-bridge** ist eine Python-Bridge zwischen Homematic IP (HmIP) und externen Systemen wie Shelly und Loxone. Sie stellt eine Web-Oberfläche sowie eine HTTP-API zur Steuerung von Geräten bereit.

## Übersicht

| Komponente | Details |
|---|---|
| Sprache | Python 3.11 |
| HTTP-Server | Flask + waitress, Port **8080** |
| HmIP-Verbindung | WebSocket (WSS), Port **9001** |
| Deployment | Docker |
| Lizenz | Apache-2.0 |

## Features

- **Homematic IP**: Echtzeit-Gerätestatus via WebSocket, spezifikationsgerechte Aktualisierung des lokalen Snapshots
- **Steuerung per HTTP-API**: Schalten, Dimmen, Farbe, Rollläden, Thermostate, Alarmsirenen, Bewässerung
- **Shelly-Integration**: Automatischer Netzwerk-Scan (Gen1 + Gen2), Relay-Steuerung, Web-UI-Proxy mit Auto-Login
- **Loxone UDP Push**: Gerätezustände werden bei jedem HmIP-Event als UDP-Pakete an den Loxone Miniserver übertragen
- **Web-Interface**: Dashboard, Geräteübersicht, Heizungsseite, Status-Seite, Konfigurationseditor
- **Authentifizierung**: Session-Auth für Web-UI, API-Key für HTTP-API

## Wiki-Seiten

| Seite | Inhalt |
|---|---|
| [Installation & Docker](Installation-und-Docker) | Docker-Setup, erster Start, Volume-Mounts |
| [Konfiguration](Konfiguration) | config.yaml und internal_config.yaml erklärt |
| [Homematic IP](Homematic-IP) | WebSocket-Verbindung, Gerätetypen, Alarm, Thermostat |
| [Shelly](Shelly) | Auto-Scan, Steuerung, Web-UI-Proxy |
| [Loxone UDP](Loxone-UDP) | UDP-Push-Format, Variablennamen, Loxone-Konfiguration |
| [API-Referenz](API-Referenz) | Alle Endpunkte mit Request/Response-Beispielen |
| [Web-Interface](Web-Interface) | Dashboard, Geräteseiten, Konfigurationseditor |

## Architektur

```
main.py
  ├── HmIPAdapter (WebSocket-Thread)
  │     ├── hmip_websocket.py  – WebSocket-Loop, Reconnect
  │     ├── hmip_messages.py   – Nachrichten-Builder (Steuerung)
  │     └── loxone_udp.py      – UDP-Push bei jedem HmIP-Event
  ├── ShellyAdapter
  │     └── shelly_adapter.py  – Scan, Cache, Steuerung
  └── Flask (waitress)
        ├── routes.py          – Alle HTTP-Routen
        └── templates/         – Jinja2-Templates
```

## Schnellstart

```bash
git clone https://github.com/derzico/homematic-bridge.git
cd homematic-bridge
cp config/config_sample.yaml config/config.yaml
# config/config.yaml anpassen
docker compose up -d --build
```

Web-Interface: `http://<host>:8080`
