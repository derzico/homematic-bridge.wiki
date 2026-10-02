# API-Referenz – 1.19.0

[Deutsch](API-Referenz) | [English](API-Reference)

Externe Steuerung: POST-JSON und `X-API-Key: <key>` (API-Key-Pflicht standardmäßig aktiv). Keine ungeschützte Steuerung ins Internet stellen. Browser-Änderungen benötigen stattdessen eine angemeldete Session und CSRF-Token. `/healthz` ist öffentlich und nur lesend.

| Methode/Pfad | JSON / Zweck |
| --- | --- |
| `POST /hmipSwitch` | `{"device":"<id>","on":true,"channelIndex":1}` |
| `POST /hmipDimmer` | `{"device":"<id>","dimLevel":75,"channelIndex":1}` |
| `POST /hmipRGB` | `{"device":"<id>","rgb":"R=50,G=30,B=100","channelIndex":1}` |
| `POST /hmipThermostat` | `{"group":"<HEATING-id>","temperature":21}` |
| `POST /hmipHeating` | `{"group":"<HEATING-id>","action":"mode","mode":"AUTOMATIC"}` |
| `POST /hmipHeating` | `{"group":"<HEATING-id>","action":"temperature","temperature":21}` |
| `POST /hmipHeating` | `{"group":"<HEATING-id>","action":"boost","boost":true}` |
| `POST /hmipShutter` | `{"device":"<id>","channelIndex":1,"action":"position","level":32}` |
| `POST /hmipShutter` | `{"device":"<id>","channelIndex":1,"action":"stop"}` |
| `POST /hmipLight` | `{"device":"<id>","channelIndex":1,"action":"dim","dimLevel":40}` |
| `POST /hmipLight` | `{"device":"<id>","channelIndex":1,"action":"rgb","hue":120,"saturation":80,"dimLevel":40}` |
| `POST /hmipLight` | `{"device":"<id>","channelIndex":1,"action":"scene","sceneId":1,"dimLevel":40}` |
| `POST /hmipLight` | `{"group":"<switching-id>","action":"rgb","hue":120,"dimLevel":40}` |
| `POST /hmipAlarm` | `{"on":true}` / `{"on":false}`; optional explizit `group` |
| `POST /hmipIrrigation` | `{"device":"<id>","on":true}` |
| `GET /hmipState?device=<id>&channelIndex=1` | Gespeicherter Kanalstatus |
| `POST /api/shelly/<ip>/relay/<channel>` | `{"on":true}` |
| `POST /api/loxone/resync` | Gespeicherten Vollzustand an Loxone senden |
| `GET /api/security` | Zonen-/Alarm-/Sensorstatus nur lesend |
| `GET /api/energy` | Aufzeichnungsstatus und lokale Historie |
| `GET /api/diagnostics` | Geheimnisfreie Version/Build/Laufzeit-Diagnose |
| `GET /healthz` | 200 bereit, 503 beeinträchtigt |

Dimm-/RGB-Prozentwerte 0–100, Farbton ganze Zahl 0–359. Rollladenposition 0–100 entspricht direkt HCU 0–1 ohne Invertierung; der Aktor verwendet Referenzfahrzeiten, keine gemessene Höhe. Neue Lichtsteuerung prüft deklarierte Fähigkeiten; Farbtemperatur (`action: "temperature"`, `colorTemperature` in Kelvin) braucht eine explizite CCT-Fähigkeit. Produktnamen allein reichen nicht.

Heizmodus nur MANUAL/AUTOMATIC; Gruppen-Temperaturgrenzen und Boost-Erlaubnis werden geprüft. Gruppen-RGB ist eine Serie passender Geräteaufrufe. Bei Fehlern werden bestätigte Teilbefehle gemeldet, ohne physische Rücknahme vorzutäuschen.

HCU-Steuerung ist erst nach korrelierter Bestätigung erfolgreich: getrennt 503, abgelehnt 502, Timeout 504; Payload-/Zielprüfung kann 400/404/409 liefern. Bestätigung ist kein unabhängiger Nachweis von Bewegung/Ton. Sirenenart/Laufzeit folgen der HCU-Gruppe; automatische Auswahl bevorzugt die SECURITY-SIREN-Zuordnung. Rauchmeldernutzung hängt von tatsächlicher Gruppenzuordnung und Unterstützung ab. Ein Update führt keinen echten Sirenentest aus.

Resync-Erfolg bedeutet `sent`, nicht zugestellt: UDP hat keine Bestätigung. Health prüft Verbindung, initialisierten gültigen Snapshot und Adapter, nicht allein das Dateialter. Energiehistorie ist standardmäßig deaktiviert und kann nicht rückwirkend rekonstruiert werden. Siehe [Versionshinweise](Version-1.19).
