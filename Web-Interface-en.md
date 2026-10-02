# Web interface

[Deutsch](Web-Interface) | [English](Web-Interface-en)

Open http://<bridge-host>:8080. Login uses the configured password hash; without one it falls back to the API key. There is no required username. Set a dedicated password using `python app/set_password.py`. Flask uses signed cookie sessions, not server-side session storage. Browser mutations require a CSRF token.

| Page | Purpose |
| --- | --- |
| `/` | Actual status, weather/heating, manual Loxone full sync |
| `/devices/html` | Device overview |
| `/devices/<id>` | Channels and raw values |
| `/devices/status` | Battery/reachability warnings |
| `/heating` | Group temperature, MANUAL/AUTOMATIC, boost |
| `/controls` | Configured shutters/lights and eligible light groups |
| `/security` | Read-only zone arming, alarm and sensor states |
| `/energy` | Explicit opt-in and local meter history |
| `/diagnostics` | Authenticated, secret-free JSON |
| `/shelly` | Scan, relay control, delete/rebuild cache, separate device Web UI |
| `/config` | Validated config editor |

HCU commands wait for acknowledgement; the physical device result is not independently verified. Unknown values are not treated as safe/disarmed. No automatic smoke-alarm acknowledgement and no dashboard siren buttons. Configuration edits apply at runtime; HCU connection changes cause a controlled reconnect. The editor contains credentials and must remain protected.
