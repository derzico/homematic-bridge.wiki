# Homematic IP HCU

[Deutsch](Homematic-IP) | [English](Homematic-IP-en)

Die Bridge verbindet sich direkt über WSS auf Port 9001 mit Token/Plugin-Identität und System-Event-Abonnement. Initial wird getSystemState geladen, danach dokumentierte Ereignisse auf den lokalen Snapshot angewendet. Changed-Objekte ersetzen vorhandene Objekte, keine beliebigen Feldmerges; Removed-Objekte werden gelöscht. Befehlsbestätigungen werden über Request-ID korreliert.

Readiness beginnt erst nach gespeichertem gültigem Vollsnapshot. Initialer Abruf höchstens dreimal pro Verbindung, danach Reconnect. Lesende Liveness-Abfrage mit Antwortfrist erkennt stille Ausfälle; alte Datei-mtime allein ist kein Fehler. Verbindungsparameter werden pro Reconnect neu gelesen; geänderter Host/Token/Plugin/TLS schließt die alte Verbindung kontrolliert.

Steuerung folgt dem aktuellen Kanal-/Gruppensnapshot. Rollladenposition/Stop unterstützt SHUTTER_CHANNEL; keine Jalousie-/Lamellenunterstützung allein aus Produktnamen ableiten. Heizung steuert HEATING-Gruppen, keine einzelnen Thermostat-IDs. Universelle Lichtoptionen folgen expliziten Fähigkeiten; channelActive ist Aktivität, keine Fähigkeit. Siehe [API](API-Referenz).

## Sicherheit und Rauchmelder-Sirenen

Scharfschaltung stammt aus SECURITY_ZONE.active; Sicherheits-Home active bedeutet Lösung aktiviert, nicht scharf. AlarmActive, intrusionAlarmActive und safetyAlarmActive sind getrennte Zustände. Fehlende Werte bedeuten unbekannt. `/security` schaltet nicht scharf/unscharf und quittiert keine Alarme.

`POST /hmipAlarm` steuert eine ALARM_SWITCHING-Gruppe, bevorzugt die explizite SECURITY-SIREN-Zuordnung, optional mit expliziter Gruppen-ID. Rauchmelder sind nur bei tatsächlicher Zuordnung zur passenden unterstützten Gruppe nutzbar. Signal/Laufzeit kommen aus der HCU-Konfiguration. Snapshot-Zuordnung beweist nicht die akustische Wirkung. Echten Test separat vorbereiten; Updates lösen niemals eine Sirene aus.
