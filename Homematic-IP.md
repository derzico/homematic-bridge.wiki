# Homematic IP

[Deutsch](Homematic-IP) | [English](Homematic-IP-en)

Die Bridge verbindet sich über einen persistenten WebSocket mit der Homematic
IP Home Control Unit (HCU) und empfängt Echtzeit-Events.

## Verbindung

| Parameter | Wert |
|---|---|
| Protokoll | WSS (WebSocket Secure) |
| Port | 9001 |
| SSL | Selbstsigniertes HCU-Zertifikat; optional eigener CA-Pfad |
| Auth | `authtoken` + `plugin-id` im Header |
| Events | `hmip-system-events: true` im Header |

Die Verbindung wird bei Abbruch automatisch neu aufgebaut (Reconnect mit
Backoff). Beim Start wird einmalig ein vollständiger Systemsnapshot abgerufen
(`/hmip/home/getSystemState`). Danach ersetzen die vollständigen Changed-Objekte
aus HCU-Events die jeweiligen Cache-Einträge; Added-/Removed-Events für Geräte,
Gruppen und Clients sowie `HOME_CHANGED` werden ebenfalls verarbeitet.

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

Die HCU fasst Sirenenkanäle in einer Gruppe vom Typ `ALARM_SWITCHING`
zusammen. Die Bridge schaltet diese Gruppe über den dokumentierten
Connect-API-Pfad `/hmip/group/switching/setState`. Direkte, undokumentierte
Device-Kommandos werden nicht verwendet.

### API-Steuerung

```http
POST /hmipAlarm
X-API-Key: <key>
Content-Type: application/json

{
  "on": true
}
```

Mit `{"on": false}` wird die Gruppe ausgeschaltet. Die Gruppen-ID wird aus dem
Snapshot ermittelt oder optional als `group` übergeben. Signalart und Laufzeit
werden in der HCU-Gruppenkonfiguration festgelegt. Dadurch eignet sich der
Endpunkt auch als Einbruchssirenen-Trigger für Loxone.

## Heizungsthermostate

```http
POST /hmipThermostat
X-API-Key: <key>
Content-Type: application/json

{
  "group": "HEATING_GROUP_ID",
  "temperature": 22.5
}
```

Die Solltemperatur wird gemäß Connect API auf der Heizgruppe gesetzt. Die HCU
prüft den Wert gegen die gruppenspezifischen Minimal- und Maximalwerte.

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
