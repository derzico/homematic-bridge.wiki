# Web-Interface

[Deutsch](Web-Interface) | [English](Web-Interface-en)

Aufruf: http://<bridge-host>:8080. Anmeldung mit konfiguriertem Passwort-Hash; ohne Hash dient der API-Key als Passwort. Ein Benutzername ist nicht erforderlich. Eigenes Passwort: `python app/set_password.py`. Flask verwendet signierte Cookie-Sessions, keine serverseitige Session-Datenbank. Änderungen über den Browser benötigen ein CSRF-Token.

| Seite | Inhalt |
| --- | --- |
| `/` | Tatsächlicher Status, Wetter/Heizung, manueller Loxone-Vollsync |
| `/devices/html` | Geräteübersicht |
| `/devices/<id>` | Kanäle und Rohwerte |
| `/devices/status` | Batterie-/Erreichbarkeitswarnungen |
| `/heating` | Gruppen-Sollwert, MANUAL/AUTOMATIC, Boost |
| `/controls` | Konfigurierte Rollläden/Lichter und passende Lichtgruppen |
| `/security` | Zonen-Scharfschaltung, Alarm und Sensoren nur lesend |
| `/energy` | Explizites Opt-in und lokale Zählerhistorie |
| `/diagnostics` | Geschützte, geheimnisfreie JSON-Diagnose |
| `/shelly` | Scan, Relais, Cache löschen/neu einlesen, separate Geräte-WebUI |
| `/config` | Validierter Config-Editor |

HCU-Befehle warten auf Bestätigung; die physische Wirkung wird nicht unabhängig nachgemessen. Unbekannt bedeutet nicht sicher/unscharf. Keine automatische Rauchalarmquittierung und keine Sirenenknöpfe im Dashboard. Config-Änderungen werden zur Laufzeit übernommen; HCU-Verbindungsänderungen führen zum kontrollierten Reconnect. Der Editor enthält Zugangsdaten und muss geschützt bleiben.
