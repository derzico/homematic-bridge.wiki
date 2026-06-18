# Loxone UDP Push

[Deutsch](Loxone-UDP) | [English](Loxone-UDP-en)

Bei jedem HmIP-Event (Delta-Update via WebSocket) werden die betroffenen Kanalzustände als UDP-Pakete an den Loxone Miniserver gesendet.

## Konfiguration

```yaml
loxone:
  host: 192.168.2.50
  port: 7777
```

Ist kein `loxone`-Block in der Config vorhanden, ist der UDP-Push deaktiviert.

## Paketformat

Jeder Zustandswert wird als einzelne Zeile gesendet:

```
hmip_<DEVICE_ID>_ch<CHANNEL_INDEX>_<FELDNAME>@<WERT>\r\n
```

**Beispiel:**
```
hmip_3014F711A0001234AB5678_ch1_on@1\r\n
hmip_3014F711A0001234AB5678_ch1_currentTemperature@21.5\r\n
hmip_3014F711A0001234AB5678_ch1_windowState@OPEN\r\n
```

Der Empfänger in Loxone ist ein **UDP-Eingang** im Loxone Config. Die Variablen werden per Textparser aus dem UDP-String extrahiert.

## Feldtypen

### Bool-Felder → 0 oder 1

| Feldname | Bedeutung |
|---|---|
| `on` | Schaltzustand |
| `motionDetected` | Bewegung erkannt |
| `presenceDetected` | Präsenz erkannt |
| `windowOpen` | Fenster offen |
| `lowBat` | Batteriewarnung |
| `unreach` | Nicht erreichbar |
| `dutyCycle` | Duty-Cycle-Warnung |
| `sabotage` | Sabotage |
| `smokeDetectorActive` | Rauchmelder aktiv |
| `moistureDetected` | Feuchtigkeit erkannt |
| `waterlevelDetected` | Wasserstand erkannt |

### Numerische Felder → Dezimalzahl

| Feldname | Bedeutung |
|---|---|
| `currentTemperature` | Aktuelle Temperatur (°C) |
| `setPointTemperature` | Solltemperatur (°C) |
| `humidity` | Luftfeuchtigkeit (%) |
| `valvePosition` | Ventilöffnung (0.0–1.0) |
| `dimLevel` | Helligkeit (0.0–1.0) |
| `level` | Rolladenposition (0.0–1.0) |
| `rssiDeviceValue` | RSSI-Signalstärke |

### String-Felder → Text

| Feldname | Bedeutung |
|---|---|
| `smokeDetectorAlarmType` | Alarmart des Rauchmelders |
| `windowState` | Fensterzustand (OPEN, CLOSED, …) |
| `alarmSignalType` | Alarmsignaltyp |
| `opticalAlarmSignal` | Optisches Alarmsignal |
| `acousticAlarmSignal` | Akustisches Alarmsignal |

## Loxone-Konfiguration

### UDP-Empfänger anlegen

1. In Loxone Config: **Peripherie → UDP** → neuen UDP-Eingang anlegen
2. Port: `7777` (wie in config.yaml)
3. Protokoll: UDP

### Wert extrahieren (Textparser)

Für jede Variable einen **Virtuellen Eingang** mit Textparser anlegen:

- **Trennzeichen Anfang:** `hmip_3014F711A0001234AB5678_ch1_currentTemperature@`
- **Trennzeichen Ende:** `\r`

### Beispiel: Fensterkontakt

```
Trennzeichen Anfang: hmip_<DEVICE_ID>_ch1_windowOpen@
Trennzeichen Ende:   \r
```

Wert `1` = offen, `0` = geschlossen → direkt als Digitaleingang verwendbar.

### Loxone RGB-Steuerung → Bridge

Loxone kann die Bridge per HTTP steuern. Für RGB-Lichter empfiehlt sich folgender Format in der Loxone Befehlszeile:

```
R=<Rot>,G=<Grün>,B=<Blau>
```

Die Bridge konvertiert RGB → HSV intern.

---

*[← Shelly](Shelly) | [API-Referenz →](API-Referenz) | [Web-Interface →](Web-Interface) | [← Home](Home)*

---

## HTTP-Steuerung: Loxone → HmIP

Über **Virtuelle HTTP-Ausgänge** in Loxone Config kann Loxone die Bridge steuern.

**Virtuellen HTTP-Ausgang anlegen** (Peripherie → Virtuell → Virtueller HTTP-Ausgang):

| Feld | Wert |
|---|---|
| Adresse | `http://<bridge-ip>:8080` |
| Header | `X-API-Key: <key>` und `Content-Type: application/json` |

### Schalten

| Feld | Wert |
|---|---|
| Befehl EIN | `/hmipSwitch` |
| Body EIN | `{"device":"<ID>","on":true,"channelIndex":1}` |
| Befehl AUS | `/hmipSwitch` |
| Body AUS | `{"device":"<ID>","on":false,"channelIndex":1}` |

### Dimmer

| Feld | Wert |
|---|---|
| Befehl EIN | `/hmipDimmer` |
| Body EIN | `{"device":"<ID>","dimLevel":<v>,"channelIndex":1}` |
| Body AUS | `{"device":"<ID>","dimLevel":0,"channelIndex":1}` |

`<v>` = Ausgabewert des Lichtsteuerungsbausteins (0–100).

### RGB-Licht

| Feld | Wert |
|---|---|
| Befehl EIN | `/hmipRGB` |
| Body EIN | `{"device":"<ID>","rgb":"R=<vR>,G=<vG>,B=<vB>","channelIndex":1}` |
| Body AUS | `{"device":"<ID>","rgb":"R=0,G=0,B=0","channelIndex":1}` |

`<vR>`, `<vG>`, `<vB>` = RGB-Prozentwerte (0–100).

### Heizgruppe

| Feld | Wert |
|---|---|
| Befehl | `/hmipThermostat` |
| Body | `{"group":"<HEATING_GROUP_ID>","temperature":<v>}` |

Die HCU validiert `<v>` gegen die Minimal- und Maximaltemperatur der Gruppe.

### Einbruchssirene

| Feld | Wert |
|---|---|
| Befehl EIN | `/hmipAlarm` |
| Body EIN | `{"on":true}` |
| Befehl AUS | `/hmipAlarm` |
| Body AUS | `{"on":false}` |

Die Bridge ermittelt die HCU-Gruppe vom Typ `ALARM_SWITCHING` automatisch. Bei
mehreren passenden Gruppen kann die ID mit
`{"group":"<ALARM_SWITCHING_GROUP_ID>","on":true}` angegeben werden. Signalart
und Laufzeit werden in der HCU konfiguriert.

Die Geräte-ID und den Channel-Index findet man in der Weboberfläche unter `/devices/<id>`.
