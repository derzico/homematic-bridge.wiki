# Homematic IP HCU

[Deutsch](Homematic-IP) | [English](Homematic-IP-en)

The bridge connects directly via WSS on port 9001, using token/plugin identity and system-event subscription. It loads an initial getSystemState snapshot, then applies documented events to the local snapshot. Changed objects are replacements, not arbitrary field merges; removed objects are deleted. Command acknowledgements are correlated by request ID.

Readiness starts only after a valid full snapshot was saved. Initial retrieval retries at most three times per connection, then reconnects. A read-only liveness request with response deadline detects silent failures; stale file mtime alone is not a failure. Connection configuration is re-read for each reconnect; changed host/token/plugin/TLS closes the old connection safely.

Controls follow the current channel/group snapshot. Shutter position/stop supports SHUTTER_CHANNEL; do not infer blind/tilt support merely from a model name. Heating acts on HEATING groups, not individual thermostat IDs. Universal-light options follow explicit optional features; channelActive is activity, not capability. See [API](API-Reference).

## Security and smoke-detector sirens

Arming comes from SECURITY_ZONE.active; security-home active means the solution is enabled, not armed. AlarmActive, intrusionAlarmActive and safetyAlarmActive are separate states. Missing values mean unknown. `/security` does not arm/disarm or acknowledge alarms.

`POST /hmipAlarm` controls an ALARM_SWITCHING group, preferring the explicit SECURITY SIREN mapping, with optional explicit group ID. Smoke detectors may be usable only if actually assigned to the matching supported group. Signal/runtime come from HCU configuration. Snapshot membership is not proof of actual acoustic operation. Arrange any real test separately; software updates never trigger a siren.
