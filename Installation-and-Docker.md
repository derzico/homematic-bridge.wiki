# Installation & Docker

[Deutsch](Installation-und-Docker) | [English](Installation-and-Docker)

```sh
git clone https://github.com/derzico/homematic-bridge.git
cd homematic-bridge
cp config/config_sample.yaml config/config.yaml
```

Configure your HCU host/token, certificate and optional integrations first. Obtain the token using `app/request_token.py` and authorize the plugin on the HCU. The supplied Compose file mounts `config/hcu.crt`; provide that actual certificate before starting, not an empty directory with the same name.

```sh
docker compose up -d --build
curl --fail http://127.0.0.1:8080/healthz
```

Web interface: http://<bridge-host>:8080. Default login fallback: the API key, unless a web password hash has been configured. Set a dedicated password with `python app/set_password.py` in the installation environment. Keep access on a trusted LAN or protected reverse proxy.

## Persistent mounts

| Host | Container | Purpose |
| --- | --- | --- |
| `./config` | `/app/config` | Writable directory, atomic config/energy updates |
| `./config/hcu.crt` | `/app/config/hcu.crt` | Certificate, separately read-only |
| `./data` | `/app/data` | Snapshot, Shelly cache, API/session keys, optional energy SQLite |
| `./logs` | `/app/logs` | Logs |

## Safe update / rollback

Back up source, configs and data first; backups contain secrets and must stay protected. Record and retain the previous Docker image and Compose file. Do not replace credentials with samples. Build/test the new image before recreating the service. Tests use mocked device traffic and can run with `docker run --rm --network none <new-image> python -m pytest -q`. Supply `--build-arg BRIDGE_BUILD_SHA=<commit>` for provenance.

After updating, require `/healthz` status ok, snapshot_ready true and Docker healthy; check `/diagnostics` for version/build. Preserve live config/data on rollback and use the matching previous image/Compose. No blind data restore: it can replace current keys or state. `restart: unless-stopped` does not restart a container just because its health is unhealthy. WebSocket recovery is handled by the application.
