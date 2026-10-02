# API reference – 1.19.0

[Deutsch](API-Referenz) | [English](API-Reference)

External control uses POST JSON and `X-API-Key: <key>` (API-key enforcement defaults to true). Do not expose unprotected control to the Internet. Browser mutation endpoints instead require an authenticated session and CSRF token. `/healthz` is public and read-only.

| Method/path | JSON / purpose |
| --- | --- |
| `POST /hmipSwitch` | `{"device":"<id>","on":true,"channelIndex":1}` |
| `POST /hmipDimmer` | `{"device":"<id>","dimLevel":75,"channelIndex":1}` |
| `POST /hmipRGB` | `{"device":"<id>","rgb":"R=50,G=30,B=100","channelIndex":1}` |
| `POST /hmipThermostat` | `{"group":"<HEATING-id>","temperature":21}` |
| `POST /hmipHeating` | `{"group":"<HEATING-id>","action":"mode","mode":"AUTOMATIC"}` |
| `POST /hmipHeating` | `{"group":"<HEATING-id>","action":"temperature","temperature":21}` |
| `POST /hmipHeating` | `{"group":"<HEATING-id>","action":"boost","boost":true}` |
| `POST /hmipShutter` | `{"device":"<id>","channelIndex":1,"action":"position","level":32}` |
| `POST /hmipShutter` | `{"device":"<id>","channelIndex":1,"action":"stop"}` |
| `POST /hmipLight` | `{"device":"<id>","channelIndex":1,"action":"dim","dimLevel":40}` |
| `POST /hmipLight` | `{"device":"<id>","channelIndex":1,"action":"rgb","hue":120,"saturation":80,"dimLevel":40}` |
| `POST /hmipLight` | `{"device":"<id>","channelIndex":1,"action":"scene","sceneId":1,"dimLevel":40}` |
| `POST /hmipLight` | `{"group":"<switching-id>","action":"rgb","hue":120,"dimLevel":40}` |
| `POST /hmipAlarm` | `{"on":true}` / `{"on":false}`; optional explicit `group` |
| `POST /hmipIrrigation` | `{"device":"<id>","on":true}` |
| `GET /hmipState?device=<id>&channelIndex=1` | Cached channel state |
| `POST /api/shelly/<ip>/relay/<channel>` | `{"on":true}` |
| `POST /api/loxone/resync` | Send cached full state to Loxone |
| `GET /api/security` | Read-only zone/alarm/sensor state |
| `GET /api/energy` | Collector status and local history |
| `GET /api/diagnostics` | Secret-free version/build/runtime diagnosis |
| `GET /healthz` | 200 ready, 503 degraded |

Dim/RGB percentage values use 0–100, hue uses integer 0–359. Shutter level 0–100 maps directly to HCU 0–1 without inversion; the controller uses reference running time, not measured height. New light controls validate declared optional features; color temperature (`action: "temperature"`, `colorTemperature` in kelvin) needs an explicit CCT capability. Model names do not imply support.

Heating modes: MANUAL/AUTOMATIC only; group temperature bounds and boost eligibility are checked. Group RGB is a sequence of eligible per-device requests. A failure reports confirmed partial completion, without pretending to roll back physical actions.

HCU control succeeds only after a correlated acknowledgement: disconnected 503, rejected 502, timeout 504; payload/target validation can return 400/404/409. Acknowledgement does not independently verify physical movement/sound. Siren type/runtime are HCU-group settings; automatic selection prefers the SECURITY solution's SIREN group. Smoke-detector use depends on actual group membership and device support. No real siren test is performed by an update.

Resync success means `sent`, not delivered: UDP has no acknowledgement. Health checks connection, initialized valid snapshot and adapters, not file age alone. Energy defaults to disabled; history cannot be reconstructed retrospectively. See [release notes](Version-1.19-en).
