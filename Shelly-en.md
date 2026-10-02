# Shelly

[Deutsch](Shelly) | [English](Shelly-en)

```yaml
shelly:
  enabled: true
  subnet: "192.168.1.0/24"
  timeout_sec: 1.5
  username: admin
  password:
  scan_on_startup: false
  scan_interval_hours: 0
```

Discovery is explicit unless startup/periodic scanning is configured. The cache is `data/shelly_devices.json`. Gen1 uses Basic authentication; Gen2+ RPC uses Digest with the fixed `admin` user. Actual switch component IDs are discovered from status, not assumed to be consecutive.

## Cache management

- Delete removes a device from the bridge cache only, not from the device itself.
- Scan network preserves known offline devices.
- Rebuild device list replaces the cache after a successful scan; temporarily offline devices are removed too.
- A still-reachable deleted device returns on a later scan. Concurrent scan/delete/status updates are guarded.

## HTTP

```http
POST /api/shelly/<ip>/relay/<channel>
X-API-Key: <api-key>
Content-Type: application/json

{"on":true}
```

Device/IP and actual channel must be cached. The browser endpoint `/shelly/<ip>/relay/<channel>` needs a session and CSRF, not just an API key.

## Web UI

`/shelly/<ip>/webui/` redirects to the separate device origin. It is not a reverse proxy, does not rewrite device JavaScript and does not provide password auto-login. Only cached IPv4 addresses are accepted; the browser must be able to reach the device.

## Energy

Optional local history reads existing online Gen1 meter/emeter channels only; no new scans or relay/firmware/configuration commands. Enable explicitly on `/energy`; see [1.19](Version-1.19-en). Offline phantom cache entries are not required.
