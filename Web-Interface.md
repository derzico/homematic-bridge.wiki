# Web-Interface

Das Web-Interface ist unter `http://<bridge-ip>:8080` erreichbar. Es erfordert einen Login (Benutzername + Passwort), der mit `python app/set_password.py` gesetzt wird.

## Seiten

### Dashboard (`/`)

Übersichtsseite mit:
- **Alarm-Status**: Aktiver Rauchmelder-Alarm mit Buttons zum Testen und Löschen
- **Systeminfo**: HmIP-Verbindungsstatus, Letzter Snapshot, Duty-Cycle
- **Heizungsübersicht**: Ist- und Solltemperaturen aller Heizgruppen
- **Wetter**: Außentemperatur, Helligkeit, Windrichtung (aus HmIP-Wettersensor)

#### Alarm-Buttons

| Button | Funktion |
|---|---|
| 🔔 Rauchmelder testen | 5s Vollalarm (optisch + akustisch), stoppt automatisch |
| 🔕 Alarm löschen | Setzt alle Sirenen sofort auf NO_ALARM |

Beide Buttons zeigen einen Bestätigungsdialog vor der Ausführung.

---

### Geräteübersicht (`/devices`)

Listet alle HmIP-Geräte gegliedert nach Räumen. Pro Gerät werden Typ, Kanalanzahl und Erreichbarkeit angezeigt. Klick auf ein Gerät öffnet die Detailseite.

---

### Gerätedetail (`/devices/<id>`)

Zeigt alle Kanäle eines Geräts mit:
- Kanaltyp und Index
- Alle Kanalwerte (aufgeklappt/zugeklappt)
- Rohdaten als JSON (für Debugging)

---

### Gerätestatus (`/devices/status`)

Übersicht aller Geräte mit Warnungen:
- 🔋 Schwache Batterie (`lowBat`)
- 📡 Nicht erreichbar (`unreach`)
- 📶 Schwaches RSSI-Signal
- ⚠️ Duty-Cycle-Warnung

---

### Heizung (`/heating`)

Zeigt alle Heizgruppen mit:
- Ist-Temperatur und Solltemperatur
- Ventilöffnung
- Status der Thermostate in der Gruppe

---

### Shelly (`/shelly`)

Übersicht aller erkannten Shelly-Geräte:
- Name, IP, Modell, Generation
- Online/Offline-Status mit RSSI
- Relay-Zustand (Ein/Aus) mit direkten Steuertasten
- Link zur Shelly-Web-Oberfläche (über integrierten Proxy)

---

### Konfigurationseditor (`/config`)

Web-basierter Editor für `config.yaml`:
- Direktes Bearbeiten im Browser
- Validierung vor dem Speichern
- Neustart erforderlich nach Änderungen

> **Hinweis:** Sensitive Daten wie Passwörter sind im Editor sichtbar. Zugriff nur für eingeloggte Benutzer.

---

## Login

Die Authentifizierung nutzt Server-seitige Sessions (Cookie). Passwort setzen:

```bash
python app/set_password.py
```

Nach dem Login bleibt die Session aktiv bis der Browser geschlossen wird oder der Server neu startet (bei verändertem Secret Key).

Der Secret Key wird in `data/secret_key.bin` gespeichert (wird automatisch generiert). Beim Docker-Deployment ist `./data` als Volume eingehängt, sodass der Key über Neustarts erhalten bleibt.

---

## Navigation

Die Navigationsleiste oben verlinkt alle Seiten. Die aktive Seite ist hervorgehoben. Das Interface verwendet ein dunkles Theme.

---

*[← API-Referenz](API-Referenz) | [← Home](Home) | [Installation →](Installation-und-Docker) | [Konfiguration →](Konfiguration)*
