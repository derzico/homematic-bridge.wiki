# Shelly Integration

[Deutsch](Shelly) | [English](Shelly-en)

The bridge can discover Shelly devices in the local network, control relays, and provide direct access to the original Shelly Web UI through an integrated proxy.

## Supported Generations

| Generation | Protocol | Auth |
|---|---|---|
| Gen 1 | REST API such as `/relay/0` and `/status` | Basic Auth |
| Gen 2 | RPC API such as `/rpc/Switch.Set` | Basic Auth |
| Gen 3 | RPC API | Basic Auth |

## Automatic Scan

At startup or on a configured interval, the bridge scans the configured subnet for Shelly devices. Found devices are cached in `data/shelly_devices.json`.

```yaml
shelly:
  enabled: true
  subnet: "192.168.1.0/24"
  timeout_sec: 1.5
  username: admin
  password:
  scan_on_startup: true
  scan_interval_hours: 24
```

## Relay Control

```http
POST /shelly/192.168.1.142/relay/0
X-API-Key: <key>
Content-Type: application/json

{
  "on": true
}
```

The URL schema is `POST /shelly/<ip>/relay/<channel>`. The device must have
been discovered by the Shelly scan and be present in the cache.

The web UI also exposes direct on/off buttons on the Shelly page.

## Web UI Proxy

Every Shelly device has its own web interface. The bridge proxy forwards requests and applies the configured Shelly credentials, so users do not have to enter the Shelly password again.

```text
http://<bridge-ip>:8080/shelly/<device-ip>/webui/
```

Example:

```text
http://192.168.1.10:8080/shelly/192.168.1.142/webui/
```

Technical behavior:

- HTML responses are rewritten from absolute URLs to proxy URLs
- JavaScript `fetch`, XHR, and `location.href` calls are routed through the proxy
- Meta refresh tags are rewritten
- Basic Auth is added automatically from the configured credentials

## Shelly Page

The `/shelly` page lists discovered devices with:

- Name, IP, model, generation
- Online/offline state
- Current relay state
- Direct relay buttons
- Proxy link to the Shelly Web UI

---

*[Homematic IP](Homematic-IP-en) | [Loxone UDP](Loxone-UDP-en) | [API Reference](API-Reference) | [Web Interface](Web-Interface-en)*
