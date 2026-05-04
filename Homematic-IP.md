# Homematic IP

[Deutsch](Homematic-IP) | [English](Homematic-IP-en)

Die Bridge verbindet sich über einen persistenten WebSocket mit der Homematic IP Cloud Control Unit (CCU / HCU) und empfängt Echtzeit-Events.

## Verbindung

| Parameter | Wert |
|---|---|
| Protokoll | WSS (WebSocket Secure) |
| Port | 9001 |
| SSL | Eigenes Zertifikat (`config/hcu.crt`) |
| Auth | `authtoken` + `plugin-id` im Header |

Die Verbindung wird bei Abbruch automatisch neu aufgebaut (Reconnect mit Backoff). Beim Start wird einmalig ein vollständiger Systemsnapshot abgerufen (`getSystemState`). Danach werden nur noch Delta-Events verarbeitet und in `data/system_state.json` gemergt.

## Unterstützte Gerätetypen

| Typ | Kanäle |
|---|---|
| **Schalter** | SWITCH_CHANNEL, SWITCH_MEASURING_CHANNEL, MULTI_MODE_INPUT_SWITCH_CHANNEL |
| **Dimmer** | DIMMER_CHANNEL |
| **RGB-Licht** | NOTIFICATION_LIGHT_CHANNEL |
| **Rollläden** | SHUTTER_CHANNEL, BLIND_CHANNEL |
| **Thermostat** | WALL_MOUNTED_THERMOSTAT_PRO_CHANNEL, HEATING_THERMOSTAT_CHANNEL, HEATING_THERMOSTAT_EVO_CHANNEL |
| **Rauchmelder** | SMOKE_DETECTOR_CHANNEL, ALARM_SIREN_CHANNEL |
| **Bewegungsmelder** | MOTION_DETECTION_CHANNEL, PRESENCE_DETECTION_CHANNEL |
| **Fensterkontakt** | SHUTTER_CONTACT_CHANNEL, ROTARY_HANDLE_CHANNEL, TILT_VIBRATION_SENSOR_CHANNEL |
| **Energiezähler** | ENERGY_SENSORS_INTERFACE_CHANNEL |

## Alarmsirenen

Rauchmelder mit `ALARM_SIREN_CHANNEL` (i.d.R. Kanal 2) können als Sirene angesteuert werden.

**Signalwerte** (optisch & akustisch):

| Signal | Bedeutung |
|---|---|
| `FULL_ALARM` | Vollalarm |
| `INTRUSION_ALARM` | Einbruch |
| `PRE_ALARM` | Voralarm |
| `NO_ALARM` | Aus |

### API-Steuerung

```http
POST /hmipAlarm
X-API-Key: <key>
Content-Type: application/json

{
  "mode": "both",
  "signal": "FULL_ALARM"
}
```

`mode`: `optical`, `acoustic`, `both`, `off` — `device` + `channelIndex` optional (sonst alle Sirenen).

### Rauchmelder-Test (Web-UI)

Im Dashboard gibt es zwei Buttons:
- **Rauchmelder testen**: 5 Sekunden Vollalarm, stoppt automatisch
- **Alarm löschen**: Setzt alle Sirenen auf `NO_ALARM`

## Heizungsthermostate

```http
POST /hmipThermostat
X-API-Key: <key>
Content-Type: application/json

{
  "device": "DEVICE_ID",
  "temperature": 22.5,
  "channelIndex": 1
}
```

Temperaturbereich: **4,5 – 30,5 °C**

## RGB-Lichter

```http
POST /hmipColor
X-API-Key: <key>
Content-Type: application/json

{
  "device": "DEVICE_ID",
  "hue": 240,
  "saturation": 1.0,
  "dimLevel": 0.8,
  "channelIndex": 2
}
```

> Das Gerät schaltet sich beim Setzen der Farbe automatisch ein – kein separater `setSwitchState`-Aufruf nötig.

## Bewässerungsaktor

```http
POST /hmipIrrigation
X-API-Key: <key>
Content-Type: application/json

{
  "device": "DEVICE_ID",
  "on": true,
  "channelIndex": 1
}
```

---

*[← Home](Home) | [Shelly →](Shelly) | [Loxone UDP →](Loxone-UDP) | [API-Referenz →](API-Referenz)*
