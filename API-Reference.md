# API Reference

[Deutsch](API-Referenz) | [English](API-Reference)

All API endpoints return JSON. Protected endpoints require:

```http
X-API-Key: <key>
```

The key can be configured in `config/config.yaml` or generated in `data/api_key.txt`.

## Homematic IP

### Switch

```http
POST /hmipSwitch
Content-Type: application/json

{
  "device": "DEVICE_ID",
  "on": true,
  "channelIndex": 1
}
```

### Dimmer

```http
POST /hmipDimmer
Content-Type: application/json

{
  "device": "DEVICE_ID",
  "dimLevel": 70,
  "channelIndex": 1
}
```

`dimLevel` is a percentage from `0` to `100`.

### RGB Light

```http
POST /hmipRGB
Content-Type: application/json

{
  "device": "DEVICE_ID",
  "rgb": "R=255,G=128,B=0",
  "channelIndex": 1
}
```

### Thermostat

```http
POST /hmipThermostat
Content-Type: application/json

{
  "group": "HEATING_GROUP_ID",
  "temperature": 22.5
}
```

The Connect API controls the heating group rather than an individual
thermostat. The HCU validates the value against the group's configured minimum
and maximum temperatures.

### Alarm Siren

```http
POST /hmipAlarm
Content-Type: application/json

{
  "on": true
}
```

Use `{"on": false}` to stop the siren. The bridge automatically finds the
HCU's `ALARM_SWITCHING` group, or accepts an explicit `group` ID. It calls the
documented `/hmip/group/switching/setState` path. Acoustic/optical pattern and
duration are configured in the HCU group.

### Irrigation

```http
POST /hmipIrrigation
Content-Type: application/json

{
  "device": "DEVICE_ID",
  "on": true,
  "channelIndex": 1
}
```

### State Lookup

```http
GET /hmipState?device=DEVICE_ID
```

Reads the current device state from the local snapshot.

## Shelly

### Relay Control

```http
POST /shelly/<ip>/relay/<channel>
Content-Type: application/json

{
  "on": true
}
```

### Web UI Proxy

```http
GET /shelly/<ip>/webui/
```

Opens the proxied original Shelly web interface.

## Health Check

```http
GET /healthz
```

Returns HTTP `200` while healthy and `503` while degraded, including WebSocket,
snapshot, adapter, reconnect, and pending-request status.

---

*[Loxone UDP](Loxone-UDP-en) | [Web Interface](Web-Interface-en) | [Home](Home-en)*
