# Loxone UDP Push

[Deutsch](Loxone-UDP) | [English](Loxone-UDP-en)

For every HmIP event received via WebSocket, the bridge sends affected channel values as UDP packets to the Loxone Miniserver.

## Configuration

```yaml
loxone:
  miniserver_ip: 192.168.1.100
  udp_port: 7777
```

If the `loxone` block is missing or `miniserver_ip` is empty, UDP push is disabled.

## Packet Format

Each state value is sent as one line:

```text
hmip_<DEVICE_ID>_ch<CHANNEL_INDEX>_<FIELD_NAME>@<VALUE>\r\n
```

Examples:

```text
hmip_3014F711A0001234AB5678_ch1_on@1\r\n
hmip_3014F711A0001234AB5678_ch1_currentTemperature@21.5\r\n
hmip_3014F711A0001234AB5678_ch1_windowState@OPEN\r\n
```

In Loxone Config, create a UDP input and extract values with a text parser.

## Field Types

Boolean fields are sent as `0` or `1`.

| Field | Meaning |
|---|---|
| `on` | Switch state |
| `motionDetected` | Motion detected |
| `presenceDetected` | Presence detected |
| `windowOpen` | Window open |
| `lowBat` | Low battery |
| `unreach` | Not reachable |
| `dutyCycle` | Duty-cycle warning |
| `sabotage` | Sabotage |
| `smokeDetectorActive` | Smoke detector active |

Numeric fields are sent as decimal numbers.

| Field | Meaning |
|---|---|
| `currentTemperature` | Current temperature in C |
| `setPointTemperature` | Target temperature in C |
| `humidity` | Humidity in percent |
| `valvePosition` | Valve opening, `0.0` to `1.0` |
| `dimLevel` | Brightness, `0.0` to `1.0` |
| `level` | Shutter/blind position, `0.0` to `1.0` |
| `rssiDeviceValue` | RSSI signal value |

String fields are sent as text.

| Field | Meaning |
|---|---|
| `smokeDetectorAlarmType` | Smoke detector alarm type |
| `windowState` | Window state such as `OPEN` or `CLOSED` |
| `alarmSignalType` | Alarm signal type |
| `opticalAlarmSignal` | Optical alarm signal |
| `acousticAlarmSignal` | Acoustic alarm signal |

## Loxone Config Example

Create a UDP input:

| Field | Value |
|---|---|
| Port | `7777` |
| Protocol | UDP |

For each value, create a virtual input with a text parser:

```text
Start delimiter: hmip_<DEVICE_ID>_ch1_currentTemperature@
End delimiter:   \r
```

For a window contact:

```text
Start delimiter: hmip_<DEVICE_ID>_ch1_windowOpen@
End delimiter:   \r
```

`1` means open, `0` means closed.

## Loxone to HmIP via HTTP

Loxone can also control the bridge through virtual HTTP outputs. Configure:

| Field | Value |
|---|---|
| Address | `http://<bridge-ip>:8080` |
| Header | `X-API-Key: <key>` and `Content-Type: application/json` |

Switch example:

```json
{"device":"<ID>","on":true,"channelIndex":1}
```

RGB example:

```json
{"device":"<ID>","rgb":"R=<vR>,G=<vG>,B=<vB>","channelIndex":1}
```

`<vR>`, `<vG>`, and `<vB>` are percentage values from 0 to 100.

Heating group example:

```json
{"group":"<HEATING_GROUP_ID>","temperature":<v>}
```

Burglary siren on/off:

```json
{"on":true}
{"on":false}
```

Send these bodies to `/hmipAlarm`. The bridge automatically resolves the HCU's
`ALARM_SWITCHING` group. If needed, pass an explicit group ID with
`{"group":"<ALARM_SWITCHING_GROUP_ID>","on":true}`. Signal pattern and duration
are configured in the HCU.

Device ID and channel index are shown in the web interface under `/devices/<id>`.

---

*[Shelly](Shelly-en) | [API Reference](API-Reference) | [Web Interface](Web-Interface-en) | [Home](Home-en)*
