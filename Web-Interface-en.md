# Web Interface

[Deutsch](Web-Interface) | [English](Web-Interface-en)

The web interface is available at:

```text
http://<bridge-ip>:8080
```

It requires a login with username and password. The password can be set from the command line.

## Pages

### Dashboard (`/`)

Overview page with:

- Alarm status and smoke-detector actions
- System information such as HmIP connection status and last snapshot
- Heating overview with current and target temperatures
- Weather values from HmIP weather sensors, if available

Smoke-detector buttons:

| Button | Action |
|---|---|
| Test smoke detectors | 5-second full alarm, stops automatically |
| Clear alarm | Sets all sirens to `NO_ALARM` |

Both actions show a confirmation dialog before execution.

### Devices (`/devices`)

Lists all HmIP devices grouped by room. Each device shows type, channel count, and reachability. Clicking a device opens the detail page.

### Device Detail (`/devices/<id>`)

Shows all channels for one device:

- Channel type and index
- Channel values
- Raw JSON data for debugging

### Device Status (`/devices/status`)

Status overview with warnings for:

- Low battery
- Not reachable
- Weak RSSI
- Duty-cycle warning

### Heating (`/heating`)

Shows heating groups with current temperature, target temperature, valve position, and thermostat status.

### Shelly (`/shelly`)

Lists discovered Shelly devices with:

- Name, IP, model, generation
- Online/offline status and RSSI
- Relay state and direct control buttons
- Link to the proxied Shelly Web UI

### Configuration (`/config`)

Browser-based editor for `config/config.yaml`:

- Edit directly in the browser
- Validate before saving
- Some changes may require a restart

Sensitive values such as passwords are visible in the editor, so access should be limited to trusted users.

## Login

Default password behavior: the generated API key from `data/api_key.txt` can be used until a dedicated web password is configured.

Set a custom password:

```bash
docker compose exec homematic-bridge python app/set_password.py
docker compose restart
```

The Flask session secret is stored in `data/secret_key.bin` and should be persisted with the Docker volume.

---

*[API Reference](API-Reference) | [Home](Home-en) | [Installation](Installation-and-Docker) | [Configuration](Configuration)*
