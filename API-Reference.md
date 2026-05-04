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
  "dimLevel": 0.7,
  "channelIndex": 1
}
```

`dimLevel` is typically `0.0` to `1.0`.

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
  "device": "DEVICE_ID",
  "temperature": 22.5,
  "channelIndex": 1
}
```

Valid temperature range: `4.5` to `30.5` C.

### Alarm Siren

```http
POST /hmipAlarm
Content-Type: application/json

{
  "mode": "both",
  "signal": "FULL_ALARM"
}
```

`mode`: `optical`, `acoustic`, `both`, or `off`.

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
POST /shellySwitch
Content-Type: application/json

{
  "ip": "192.168.1.142",
  "channel": 0,
  "on": true
}
```

### Web UI Proxy

```http
GET /shelly/<ip>/webui/
```

Opens the proxied original Shelly web interface.

## Web-only Actions

The smoke-detector test and clear actions are intended for the authenticated web interface and use CSRF protection:

```http
POST /alarm/test-smoke
POST /alarm/clear-smoke
```

## Health Check

```http
GET /healthz
```

Returns a JSON health response for monitoring and container checks.

---

*[Loxone UDP](Loxone-UDP-en) | [Web Interface](Web-Interface-en) | [Home](Home-en)*
