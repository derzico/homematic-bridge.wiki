# Homematic Bridge – 1.19.0

[Deutsch](Home) | [English](Home-en)

Python-Bridge für Homematic IP HCU (WSS :9001), Shelly und Loxone. Flask/Waitress stellt HTTP-API und Web-Oberfläche auf :8080 bereit. Standardinstallation mit Docker Compose.

- Snapshotvalidierte Rollladen-/Licht-/Heizsteuerung mit korrelierter HCU-Bestätigung.
- Geräte-, Home- und Gruppenereignisse sowie initialer/periodischer/manueller Loxone-Vollzustand.
- Shelly-Erkennung, Relaissteuerung und Geräte löschen/vollständig neu einlesen.
- Sicherheitsstatus nur lesend: Scharfschaltung getrennt von aktiven Alarmen.
- Optionale lokale Shelly-Energiehistorie, ohne Cloud oder Geräteumkonfiguration.
- API-Key, Browser-Session/CSRF und geheimnisfreie Diagnose.

## Dokumentation

- [Installation & Docker](Installation-und-Docker)
- [Konfiguration](Konfiguration)
- [Homematic IP](Homematic-IP)
- [Shelly](Shelly)
- [Loxone UDP](Loxone-UDP)
- [API-Referenz](API-Referenz)
- [Web-Interface](Web-Interface)
- [Version 1.19](Version-1.19)
- [Geschützte Sicherungen](Backups)
