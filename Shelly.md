# Shelly-Integration

[Deutsch](Shelly) | [English](Shelly-en)

Die Bridge erkennt Shelly-Geräte automatisch im Netzwerk und ermöglicht Steuerung sowie direkten Zugriff auf die Shelly-Web-Oberfläche über einen integrierten Proxy.

## Unterstützte Generationen

| Generation | Protokoll | Auth |
|---|---|---|
| Gen 1 (SHSW-1, SHPLG-S, SHEM, …) | REST-API (`/relay/0`, `/status`) | Basic Auth |
| Gen 2 (Plus, Pro) | RPC-API (`/rpc/Switch.Set`) | Basic Auth |
| Gen 3 | RPC-API | Basic Auth |

## Automatischer Scan

Beim Start und periodisch danach scannt die Bridge alle konfigurierten Netzwerke nach Shelly-Geräten. Gefundene Geräte werden in `data/shelly_devices.json` gecacht.

Konfiguration in `config.yaml`:

```yaml
shelly:
  username: admin
  password: geheim
  scan_networks:
    - 192.168.2.0/24
    - 192.168.1.0/24
```

## Relay-Steuerung per API

```http
POST /shelly/192.168.2.142/relay/0
X-API-Key: <key>
Content-Type: application/json

{
  "on": true
}
```

Das URL-Schema lautet `POST /shelly/<ip>/relay/<channel>`. Das Gerät muss
zuvor vom Shelly-Scan erkannt und im Cache vorhanden sein.

## Web-UI-Proxy

Jedes Shelly-Gerät hat eine eigene Web-Oberfläche. Der Proxy leitet Anfragen transparent durch und loggt den Benutzer automatisch ein – kein separates Passwort eingeben nötig.

**URL-Schema:**
```
http://<bridge-ip>:8080/shelly/<geraet-ip>/webui/
```

Beispiel:
```
http://192.168.2.108:8080/shelly/192.168.2.142/webui/
```

Die Shelly-Seite im Web-Interface enthält für jedes Gerät einen direkten Link zum Proxy.

### Technische Details

- HTML-Antworten werden on-the-fly umgeschrieben (absolute URLs → Proxy-URLs)
- Ein JavaScript-Interceptor leitet XHR-, Fetch- und `location.href`-Aufrufe durch den Proxy
- `<meta http-equiv="refresh">`-Tags werden ebenfalls umgeschrieben
- Authentifizierung erfolgt automatisch mit den konfigurierten Credentials

## Shelly-Seite im Web-Interface

Unter `/shelly` werden alle erkannten Geräte angezeigt:
- Name, IP, Generation, Modell
- Online/Offline-Status
- Aktueller Relay-Zustand
- Ein/Aus-Buttons
- Link zur Web-Oberfläche

---

*[← Homematic IP](Homematic-IP) | [Loxone UDP →](Loxone-UDP) | [API-Referenz →](API-Referenz) | [Web-Interface →](Web-Interface)*
