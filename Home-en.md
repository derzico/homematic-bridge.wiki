# Homematic Bridge – 1.19.0

[Deutsch](Home) | [English](Home-en)

Python 3.11+ bridge connecting Homematic IP HCU (WSS :9001), Shelly and Loxone. Flask/Waitress provides the HTTP API and web interface on :8080. Docker Compose is the standard deployment.

- Snapshot-validated shutter/light/heating controls, with correlated HCU acknowledgements.
- Device, home and group events plus initial/periodic/manual Loxone full-state push.
- Shelly discovery, relay control and delete/rebuild cache management.
- Read-only security status: arming is separate from active alarms.
- Opt-in local Shelly energy history, without cloud or device reconfiguration.
- API-key authentication, browser sessions/CSRF and secret-free diagnostics.

## Documentation

- [Installation & Docker](Installation-and-Docker)
- [Configuration](Configuration)
- [Homematic IP](Homematic-IP-en)
- [Shelly](Shelly-en)
- [Loxone UDP](Loxone-UDP-en)
- [API reference](API-Reference)
- [Web interface](Web-Interface-en)
- [Version 1.19](Version-1.19-en)
- [Protected backups](Backups-en)
