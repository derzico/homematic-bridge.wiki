# Web-Interface

[Deutsch](Web-Interface) | [English](Web-Interface-en)

Das Web-Interface ist unter `http://<bridge-ip>:8080` erreichbar. Es erfordert einen Login (Benutzername + Passwort), das über die Web-Oberfläche oder per Befehl gesetzt wird.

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

Die Authentifizierung nutzt Server-seitige Sessions (Cookie).

**Standard-Passwort:** API-Key aus `data/api_key.txt` (wird beim ersten Start automatisch generiert).

**Eigenes Passwort setzen:**

```bash
# Mit Docker (empfohlen):
docker compose exec homematic-bridge python app/set_password.py

# Ohne Docker:
python app/set_password.py
```

Das Skript fragt interaktiv nach dem neuen Passwort und speichert den Hash in `config/internal_config.yaml`. Danach Bridge neu starten:

```bash
docker compose restart
```

> Der Secret Key für Sessions liegt in `data/secret_key.bin` (auto-generiert, per Volume persistent). Sessions bleiben nach einem Neustart gültig.

---

## Navigation

Die Navigationsleiste oben verlinkt alle Seiten. Die aktive Seite ist hervorgehoben. Das Interface verwendet ein dunkles Theme.

---

*[← API-Referenz](API-Referenz) | [← Home](Home) | [Installation →](Installation-und-Docker) | [Konfiguration →](Konfiguration)*
