# Homematic IP

[Deutsch](Homematic-IP) | [English](Homematic-IP-en)

The bridge connects to the Homematic IP Cloud Control Unit (CCU/HCU) through a persistent secure WebSocket and receives real-time events.

## Connection

| Parameter | Value |
|---|---|
| Protocol | WSS, WebSocket Secure |
| Port | 9001 |
| SSL | Custom certificate via `config/hcu.crt` if configured |
| Auth | `authtoken` and `plugin-id` headers |

If the connection drops, the bridge reconnects automatically with backoff. On startup it requests a full system snapshot with `getSystemState`; after that, delta events are merged into `data/system_state.json`.

## Supported Device Types

| Type | Channels |
|---|---|
| Switches | `SWITCH_CHANNEL`, `SWITCH_MEASURING_CHANNEL`, `MULTI_MODE_INPUT_SWITCH_CHANNEL` |
| Dimmers | `DIMMER_CHANNEL` |
| RGB lights | `NOTIFICATION_LIGHT_CHANNEL` |
| Shutters/blinds | `SHUTTER_CHANNEL`, `BLIND_CHANNEL` |
| Thermostats | `WALL_MOUNTED_THERMOSTAT_PRO_CHANNEL`, `HEATING_THERMOSTAT_CHANNEL`, `HEATING_THERMOSTAT_EVO_CHANNEL` |
| Smoke detectors / sirens | `SMOKE_DETECTOR_CHANNEL`, `ALARM_SIREN_CHANNEL` |
| Motion and presence | `MOTION_DETECTION_CHANNEL`, `PRESENCE_DETECTION_CHANNEL` |
| Window contacts | `SHUTTER_CONTACT_CHANNEL`, `ROTARY_HANDLE_CHANNEL`, `TILT_VIBRATION_SENSOR_CHANNEL` |
| Energy sensors | `ENERGY_SENSORS_INTERFACE_CHANNEL` |

## Alarm Sirens

Smoke detectors with `ALARM_SIREN_CHANNEL` can be controlled as sirens.

| Signal | Meaning |
|---|---|
| `FULL_ALARM` | Full alarm |
| `INTRUSION_ALARM` | Intrusion alarm |
| `PRE_ALARM` | Pre-alarm |
| `NO_ALARM` | Off |

```http
POST /hmipAlarm
X-API-Key: <key>
Content-Type: application/json

{
  "mode": "both",
  "signal": "FULL_ALARM"
}
```

`mode` can be `optical`, `acoustic`, `both`, or `off`. `device` and `channelIndex` are optional; if omitted, all sirens are targeted.

## Thermostats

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

Valid temperature range: `4.5` to `30.5` C.

## RGB Lights

```http
POST /hmipRGB
X-API-Key: <key>
Content-Type: application/json

{
  "device": "DEVICE_ID",
  "rgb": "R=255,G=128,B=0",
  "channelIndex": 2
}
```

The device turns on implicitly when the color is set; no separate switch command is required.

## Irrigation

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

*[Home](Home-en) | [Shelly](Shelly-en) | [Loxone UDP](Loxone-UDP-en) | [API Reference](API-Reference)*
