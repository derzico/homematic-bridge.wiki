# Version 1.19.0

[Deutsch](Version-1.19) | [English](Version-1.19-en)

This release extends existing HCU channels and cached Shelly devices, not new hardware platforms. It adds snapshot-validated shutter position/stop, heating group setpoint/mode/boost, capability-aware light/group controls, read-only security and secret-free diagnostics. Commands wait for correlated HCU acknowledgement; physical operation is not independently tested.

Loxone receives device/home/group events plus full state after initialization, every 300 seconds by default and on manual request. A zero resync interval disables periodic repeats. UDP sending is not delivery confirmation. Arming follows SECURITY_ZONE.active, not the enabled flag of the security solution.

Energy history is off by default and can be enabled explicitly on /energy. Settings are stored privately in config/energy.yaml; SQLite history in data/energy.sqlite3. Only existing online Gen1 meter/emeter devices are read. No scan, relay, firmware or configuration commands. Initial readings form a baseline; independent import/export counter resets and gaps are handled. Daily/monthly totals are approximations, especially across outages or midnight, not billing measurements. Disabling preserves the database.

Also included: HCU liveness/snapshot recovery, controlled configuration reconnect, proper health readiness, graceful shutdown, strict HTTP validation, Shelly Digest authentication, actual switch component IDs and cache delete/rebuild management. The Shelly Web UI is a separate-origin redirect, not an auto-login proxy.

See [API reference](API-Reference), [configuration](Configuration), [Loxone](Loxone-UDP-en), [web interface](Web-Interface-en) and [safe installation/update](Installation-and-Docker). Back up configuration/data and retain the previous image before updating; never publish credentials or replace existing keys with samples. Automated tests simulate device commands; no real siren test or energy opt-in is performed by an update.
