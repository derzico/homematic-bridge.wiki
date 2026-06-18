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

Format: `R=<0-100>,G=<0-100>,B=<0-100>` (Prozentwerte; `%`-Zeichen optional).
`R=0,G=0,B=0` schaltet das Licht aus.

> Das Gerät schaltet sich automatisch ein – kein separater Switch-Aufruf nötig.

---

## HmIP – Thermostat

```http
POST /hmipThermostat
Content-Type: application/json

{
  "group": "67fa2cda-670f-401b-ab53-595c3b747720",
  "temperature": 22.5
}
```

Die Connect API setzt Solltemperaturen auf einer Heizgruppe, nicht direkt auf
einem Thermostat. Die HCU prüft den Wert gegen `minTemperature` und
`maxTemperature` der Gruppe.

---

## HmIP – Alarm

```http
POST /hmipAlarm
Content-Type: application/json

{
  "on": true
}
```

| Feld | Typ | Beschreibung |
|---|---|---|
| `on` | boolean | `true` aktiviert, `false` stoppt die Sirenengruppe |
| `group` | string | Optional: ID der `ALARM_SWITCHING`-Gruppe; wird sonst automatisch ermittelt |

Die Bridge verwendet den offiziellen Connect-API-Pfad
`/hmip/group/switching/setState`. Akustisches/optisches Muster und Laufzeit
werden in der HCU-Gruppenkonfiguration festgelegt. Aus Kompatibilitätsgründen
werden auch `mode: "on"`/`"off"` sowie die früheren Einschaltwerte
`optical`, `acoustic` und `both` akzeptiert; sie wählen jedoch keine Signalart.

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

## Antwortformat

Erfolgreiche HmIP-Steuerbefehle liefern einen beschreibenden Status und die
zugehörige Request-ID, zum Beispiel:

```json
{
  "status": "3014F711A0001234AB5678: ON",
  "request_id": "5f6db02d-8637-44c6-89ea-54090ef52eed"
}
```

Shelly-Endpunkte liefern stattdessen unter anderem das Feld `success`. Bei
Fehlern enthält die Antwort ein `error`-Feld:

```json
{ "error": "Fehlerbeschreibung" }
```

HTTP-Statuscodes: `200` (OK), `400` (ungültige Parameter), `401` (fehlender
API-Key), `404` (Ziel nicht gefunden), `502` (HCU lehnt ab), `503`
(WebSocket getrennt) und `504` (HCU-Timeout).

---

*[← Loxone UDP](Loxone-UDP) | [Web-Interface →](Web-Interface) | [← Home](Home)*
