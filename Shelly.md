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

Erkennung erfolgt manuell, sofern kein Start-/Intervallscan konfiguriert ist. Cache: `data/shelly_devices.json`. Gen1 nutzt Basic, Gen2+ RPC Digest mit festem Benutzer `admin`. Tatsächliche Switch-Komponenten werden aus dem Status ermittelt, nicht als fortlaufende Kanalnummern vorausgesetzt.

## Geräteverwaltung

- Löschen entfernt nur den Bridge-Cacheeintrag, keine Geräte-Konfiguration.
- Netzwerk scannen behält bekannte Offline-Geräte.
- Vollständig neu einlesen ersetzt den Cache nach erfolgreichem Scan; vorübergehend offline Geräte werden ebenfalls entfernt.
- Ein noch erreichbares gelöschtes Gerät kehrt beim nächsten Scan zurück. Parallele Scan-/Lösch-/Statuszugriffe sind geschützt.

## HTTP

```http
POST /api/shelly/<ip>/relay/<channel>
X-API-Key: <api-key>
Content-Type: application/json

{"on":true}
```

Gerät/IP und tatsächlicher Kanal müssen im Cache stehen. Der Browser-Endpunkt `/shelly/<ip>/relay/<channel>` benötigt Session und CSRF, nicht nur den API-Key.

## Web UI

`/shelly/<ip>/webui/` leitet zur separaten Geräte-Origin weiter. Kein Reverse-Proxy, keine JavaScript-Umschreibung und kein Passwort-Auto-Login. Nur gecachte IPv4-Adressen sind zulässig; der Browser muss das Gerät erreichen können.

## Energie

Optionale lokale Historie liest nur bestehende erreichbare Gen1-meter/emeter-Kanäle; keine zusätzlichen Scans, Relais-/Firmware-/Konfigurationsbefehle. Explizit auf `/energy` aktivieren; siehe [1.19](Version-1.19). Offline-Phantome sind keine Voraussetzung.
