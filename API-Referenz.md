# API-Referenz

Alle API-Endpunkte erfordern den Header `X-API-Key: <key>`. Den API-Key findet man in `data/api_key.txt` oder in der Web-Oberfläche unter `/config`.

## Authentifizierung

```http
X-API-Key: mein-api-key-hier
```

Ist `REQUIRE_API_KEY: false` in der Konfiguration gesetzt, entfällt die Authentifizierung (nur für lokale Entwicklung).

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

| Feld | Typ | Pflicht | Beschreibung |
|---|---|---|---|
| `device` | string | ✓ | HmIP Geräte-ID |
| `on` | bool | ✓ | `true` = ein, `false` = aus |
| `channelIndex` | int | ✓ | Kanalindex (meist 1) |

---

## HmIP – Dimmen

```http
POST /hmipDimmer
Content-Type: application/json

{
  "device": "3014F711A0001234AB5678",
  "dimLevel": 0.75,
  "channelIndex": 1
}
```

`dimLevel`: 0.0 (aus) – 1.0 (voll)

---

## HmIP – Rollläden

```http
POST /hmipShutter
Content-Type: application/json

{
  "device": "3014F711A0001234AB5678",
  "level": 0.5,
  "channelIndex": 1
}
```

`level`: 0.0 (geschlossen) – 1.0 (offen)

---

## HmIP – RGB-Licht

```http
POST /hmipColor
Content-Type: application/json

{
  "device": "3014F711A0001234AB5678",
  "hue": 120,
  "saturation": 1.0,
  "dimLevel": 0.8,
  "channelIndex": 2
}
```

| Feld | Bereich | Beschreibung |
|---|---|---|
| `hue` | 0–360 | Farbton |
| `saturation` | 0.0–1.0 | Sättigung |
| `dimLevel` | 0.0–1.0 | Helligkeit |

Alternativ kann Loxone RGB-Werte senden (`R=50,G=100,B=200`) – die Bridge konvertiert automatisch.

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

Bereich: 4,5 – 30,5 °C

---

## HmIP – Alarm

```http
POST /hmipAlarm
Content-Type: application/json

{
  "mode": "both",
  "signal": "FULL_ALARM",
  "device": "3014F711A0001234AB5678",
  "channelIndex": 2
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

## Shelly – Schalten

```http
POST /shellySwitch
Content-Type: application/json

{
  "ip": "192.168.2.142",
  "channel": 0,
  "on": true
}
```

---

## Geräteliste

```http
GET /api/devices
```

Gibt alle Geräte aller Adapter als JSON zurück.

```http
GET /api/shelly
```

Gibt alle Shelly-Geräte mit aktuellem Status zurück.

---

## Alarm-Steuerung (Web-Auth)

Diese Endpunkte erfordern einen eingeloggten Browser-Session (kein API-Key):

```http
POST /alarm/test-smoke
```
Löst 5 Sekunden Vollalarm auf allen Sirenen aus.

```http
POST /alarm/clear-smoke
```
Setzt alle Sirenen auf `NO_ALARM`.

---

## Antwortformat

Alle API-Endpunkte antworten mit JSON:

```json
{ "success": true }
```

oder bei Fehler:

```json
{ "success": false, "error": "Fehlerbeschreibung" }
```

HTTP-Statuscodes: `200` (OK), `400` (ungültige Parameter), `502` (Gerät nicht erreichbar), `401` (fehlender API-Key).

---

*[← Loxone UDP](Loxone-UDP) | [Web-Interface →](Web-Interface) | [← Home](Home)*
