# Homematic IP

[Deutsch](Homematic-IP) | [English](Homematic-IP-en)

The bridge connects to the Homematic IP Home Control Unit (HCU) through a
persistent secure WebSocket and receives real-time events.

## Connection

| Parameter | Value |
|---|---|
| Protocol | WSS, WebSocket Secure |
| Port | 9001 |
| SSL | Custom certificate via `config/hcu.crt` if configured |
| Auth | `authtoken` and `plugin-id` headers |
| Events | `hmip-system-events: true` header |

If the connection drops, the bridge reconnects automatically with backoff. On
startup it requests a full system snapshot with `/hmip/home/getSystemState`.
Complete changed objects from HCU events replace their cache entries; added and
removed devices, groups and clients as well as `HOME_CHANGED` are also handled.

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

The HCU combines siren channels in an `ALARM_SWITCHING` group. The bridge
controls that group through the documented
`/hmip/group/switching/setState` Connect API path.

```http
POST /hmipAlarm
X-API-Key: <key>
Content-Type: application/json

{
  "on": true
}
```

Use `{"on": false}` to stop it. The bridge resolves the group ID from the
snapshot, or accepts an explicit `group`. Signal pattern and duration are
defined by the HCU group configuration, making this endpoint suitable for a
Loxone burglary-alarm trigger.

## Thermostats

```http
POST /hmipThermostat
X-API-Key: <key>
Content-Type: application/json

{
  "group": "HEATING_GROUP_ID",
  "temperature": 22.5
}
```

The Connect API controls a heating group. The HCU validates the value against
that group's configured minimum and maximum temperatures.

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
