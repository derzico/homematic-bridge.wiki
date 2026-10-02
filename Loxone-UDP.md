# Loxone UDP

[Deutsch](Loxone-UDP) | [English](Loxone-UDP-en)

```yaml
loxone:
  miniserver_ip: 192.168.1.100
  udp_port: 7777
  resync_interval_seconds: 300
```

Zulässige Schlüssel sind `miniserver_ip` und `udp_port`, nicht `host`/`port`. Leere Adresse deaktiviert Weiterleitung. Intervall 0 deaktiviert nur periodische Vollsynchronisation.

Geräte-, Gruppen- und Home-Ereignisse werden weitergeleitet. Vollzustand nach Initialisierung jeder Verbindung, periodisch sowie auf `POST /api/loxone/resync` mit API-Key. Dashboard-Schaltfläche mit Session/CSRF. Resync überträgt den vorhandenen Zustand, keine Gerätebefehle; UDP bestätigt keine Zustellung.

```text
hmip_<DEVICE_ID>_ch<N>_<field>@<value>\r\n
hmip_<DEVICE_ID>_available@1\r\n
hmip_group_<GROUP_ID>_<field>@<value>\r\n
hmip_home_<field>@<value>\r\n
hmip_home_security_<field>@<value>\r\n
hmip_home_weather_<field>@<value>\r\n
hmip_home_security_zone_<ZONE>_groupId@<GROUP_ID>\r\n
shelly_<SOURCE_ID>_ch<N>_power_w@<watts>\r\n
shelly_<SOURCE_ID>_ch<N>_import_kwh@<counter>\r\n
shelly_<SOURCE_ID>_ch<N>_export_kwh@<counter>\r\n
```

Mehrere vollständige Zeilen können ein begrenztes UDP-Datagramm teilen. Boolean: 0/1; endliche Zahlen behalten API-Einheiten (z.B. dimLevel/shutterLevel 0–1, Temperatur °C). Strings mit Allowlist/sicherem Format. Fehlende Werte werden ausgelassen, nicht als Null erfunden. Quellen-IDs sind stabile lokale Shelly-IDs mit Messkanal; unter `/api/energy` ablesen.

Scharfschaltung stammt aus `hmip_group_<SECURITY_ZONE_ID>_active`. Das Sicherheits-Home-Flag `active` bedeutet nur Lösung aktiviert. Entfernte Geräte/Gruppen setzen Verfügbarkeit auf 0; gespeicherte Werte damit verknüpfen. Feld-Allowlists stehen in `app/loxone_udp.py`.

In Loxone einen UDP-Eingang auf dem gewählten Port einrichten und den vollständigen Variablennamen bis `@` mit Abschluss CR extrahieren. HTTP-Steuerung über virtuellen HTTP-Ausgang mit POST-JSON und `X-API-Key`; siehe [API-Referenz](API-Referenz). Bestehendes `/hmipRGB` erwartet R/G/B-Prozentwerte 0–100, nicht 0–255.
