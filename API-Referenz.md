# API-Referenz

[Deutsch](API-Referenz) | [English](API-Reference)

Alle API-Endpunkte erfordern den Header `X-API-Key: <key>`. Den API-Key findet man in `data/api_key.txt` oder in der Web-Oberfläche unter `/config`.

## Authentifizierung

```http
X-API-Key: mein-api-key-hier
```

Ist `require_api_key: false` in `config.yaml` gesetzt, entfällt die Authentifizierung.

---

## HmIP – Schalten

```http
POST /hmipSwitch
Content-Type: application/json

{
  "device": "3014F711A0001234AB5678",
  "on": true,
  "channelIndex": 1
}
```

**GET-Variante** (z. B. für einfache URL-Aufrufe aus Loxone):

```
GET /hmipSwitch?device=3014F711A0001234AB5678&on=true&channelIndex=1
```

---

## HmIP – Dimmen

```http
POST /hmipDimmer
Content-Type: application/json

{
  "device": "3014F711A0001234AB5678",
  "dimLevel": 75,
  "channelIndex": 1
}
```

`dimLevel`: 0–100 (Prozent). `0` = ausschalten.

---

## HmIP – RGB-Licht

```http
POST /hmipRGB
Content-Type: application/json

{
  "device": "3014F711A0001234AB5678",
  "rgb": "R=50,G=30,B=100",
  "channelIndex": 1
}
```

Format: `R=<0-255>,G=<0-255>,B=<0-255>` (Loxone-kompatibel, `%`-Zeichen optional).  
`R=0,G=0,B=0` schaltet das Licht aus.

> Das Gerät schaltet sich automatisch ein – kein separater Switch-Aufruf nötig.

---

## HmIP – Thermostat

```http
POST /hmipThermostat
Content-Type: application/json

{
  "device": "3014F711A0001234AB5678",
  "temperature": 22.5,
  "channelIndex": 1
}
```

Bereich: **4,5 – 30,5 °C**

---

## HmIP – Alarm

```http
POST /hmipAlarm
Content-Type: application/json

{
  "mode": "both",
  "signal": "FULL_ALARM"
}
```

| Feld | Werte | Beschreibung |
|---|---|---|
| `mode` | `optical`, `acoustic`, `both`, `off` | Signalart |
| `signal` | `FULL_ALARM`, `INTRUSION_ALARM`, `PRE_ALARM`, `NO_ALARM` | Signaltyp |
| `device` | string | Optional – ohne Angabe alle Sirenen |
| `channelIndex` | int | Optional, Standard: 2 |

---

## HmIP – Bewässerung

```http
POST /hmipIrrigation
Content-Type: application/json

{
  "device": "3014F711A0001234AB5678",
  "on": true,
  "channelIndex": 1
}
```

---

## HmIP – Gerätezustand abfragen

```http
GET /hmipState?device=3014F711A0001234AB5678&channelIndex=1
X-API-Key: <key>
```

Beispiel-Antwort (Schalter):
```json
{
  "on": true,
  "functionalChannelType": "SWITCH_CHANNEL"
}
```

Liefert den aktuellen Zustand aus dem lokalen Snapshot – kein Live-Abruf von der HCU.

---

## Shelly – Schalten

```http
POST /shelly/<ip>/relay/<channel>
Content-Type: application/json

{ "on": true }
```

---

## Healthcheck

```http
GET /healthz
```

```json
{
  "ws_connected": true,
  "snapshot_age_ms": 1234,
  "devices_count": 42,
  "pending_requests": 0,
  "status": "ok"
}
```

`status`: `ok` | `degraded` | `unhealthy`  
`degraded` = WebSocket getrennt oder Snapshot älter als 60 Sekunden.

---

## Alarm-Steuerung (Web-Auth)

Diese Endpunkte erfordern einen eingeloggten Browser-Session (kein API-Key):

```http
POST /alarm/test-smoke   # 5s Vollalarm auf allen Sirenen
POST /alarm/clear-smoke  # Alle Sirenen auf NO_ALARM
```

---

## Antwortformat

```json
{ "success": true }
```

Bei Fehler:

```json
{ "success": false, "error": "Fehlerbeschreibung" }
```

HTTP-Statuscodes: `200` (OK), `400` (ungültige Parameter), `502` (Gerät nicht erreichbar), `401` (fehlender API-Key).

---

*[← Loxone UDP](Loxone-UDP) | [Web-Interface →](Web-Interface) | [← Home](Home)*
