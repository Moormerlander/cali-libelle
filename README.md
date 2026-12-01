# 🫧 CaLi – Digitale Libelle fürs Wohnmobil

**CaLi** (Camper-Libelle) ist eine elektronische Wasserwaage für Wohnmobile und Wohnwagen.
Ein ESP32-C3 liest einen MPU6050-Lagesensor aus, zeigt die Neigung als zwei Libellen auf einem
128×64-OLED an und meldet alle Werte an **Home Assistant** – so siehst du schon beim Einparken
auf dem Stellplatz, ob die Keile unters linke oder rechte Rad müssen.

> Aktuelle Version: **V3.0 HA**

---

## ✨ Funktionen

- Zwei Libellen auf dem OLED: **horizontal** (quer) und **vertikal** (längs)
- Großes, pulsierendes **„OK“**, sobald beide Achsen innerhalb von ±0,8° liegen
- Sonst Anzeige der Winkel mit Vorzeichen (`X:+1.3` / `Y:-0.4`)
- **Kalibrierung** per Taster am Gerät oder per Button in Home Assistant – Offsets bleiben nach Neustart erhalten
- **Home-Assistant-Entitäten**: Winkel, Status-Text, Kalibrier-Button, Display-Invertierung
- **Simulationsmodus** mit Schiebereglern – zum Testen von Dashboards und Automationen ohne das Fahrzeug zu bewegen
- **Invertierbares Display** (weiß auf schwarz / schwarz auf weiß)
- Webinterface auf Port 80, OTA-Updates, Captive Portal als Fallback

## 🧰 Hardware

| Bauteil | Hinweis |
|---|---|
| ESP32-C3 (z. B. ESP32-C3 DevKitM-1 / SuperMini) | Board `esp32-c3-devkitm-1`, Framework ESP-IDF |
| MPU6050 (GY-521) | I²C-Adresse `0x68` (AD0 auf GND) |
| OLED 1,3" SH1106, 128×64, I²C | I²C-Adresse `0x3C` |
| Taster (Schließer) | für die Kalibrierung |
| Stromversorgung | 5 V über USB-C, im Wohnmobil z. B. per 12 V → USB-Adapter |

![Verdrahtung](docs/bilder/verdrahtung.svg)

Details: siehe [docs/verdrahtung.md](docs/verdrahtung.md)

## 🖨️ Gehäuse

Ein 3D-druckbares Gehäuse (Case, Backplate, Bottom) liegt im Ordner [`gehaeuse/`](gehaeuse/)
– mit Maßen, Druckhinweisen und Montage.

![Gehäuseteile](docs/bilder/gehaeuse.png)

## 🚀 Installation

1. Repository klonen oder `cali-libelle.yaml` in dein ESPHome-Verzeichnis kopieren.
2. `secrets.yaml.example` nach `secrets.yaml` kopieren und WLAN-Daten eintragen:
   ```yaml
   wifi_ssid: "MeinWohnmobilWLAN"
   wifi_password: "geheim"
   ap_password: "mindestens8zeichen"
   ```
3. Erstes Flashen per USB:
   ```bash
   esphome run cali-libelle.yaml
   ```
   Danach gehen Updates per OTA.
4. In Home Assistant erscheint das Gerät **„Digitale Libelle“** automatisch unter *Einstellungen → Geräte & Dienste → ESPHome*.

Findet das Gerät kein WLAN, öffnet es den Hotspot **„CaLi-Setup“** – dort kannst du über das Captive Portal ein neues Netz eintragen (praktisch beim Wechsel des Router im Wohnmobil).

## 📐 Einbaulage & Kalibrierung

Die Konfiguration ist für den **Quereinbau** ausgelegt:

| Logische Achse | Bedeutung | MPU-Achse | Formel |
|---|---|---|---|
| X – „Horizontal“ | Neigung quer (links/rechts) | MPU-Y | `atan2(ay, az)` |
| Y – „Vertikal“ | Neigung längs (vorne/hinten) | MPU-X | `atan2(-ax, az)` |

Der Sensor muss **flach** liegen (Z-Achse nach oben). Ist er anders verbaut, passen die Formeln in
`angle_x`, `angle_y` und im Kalibrier-Button entsprechend an.

**Kalibrieren:**
1. Wohnmobil auf einer bekannt ebenen Fläche abstellen (oder mit einer echten Wasserwaage ausrichten).
2. Kalibrier-Taster drücken **oder** in Home Assistant auf **„Kalibrieren“** tippen.
3. Das Display zeigt 3 Sekunden **„KALIBRIERT“** – ab jetzt gilt diese Lage als 0°.

Die Offsets werden im Flash gespeichert und überleben Neustarts. Im Simulationsmodus ist die Kalibrierung gesperrt.

## 🏠 Home-Assistant-Entitäten

| Entität | Typ | Beschreibung |
|---|---|---|
| Horizontal | Sensor (°) | Querneigung |
| Vertikal | Sensor (°) | Längsneigung |
| CaLi Status | Text | `OK`, `X: +1.2  Y: -0.3`, `KALIBRIERT`, `SIM …` |
| Kalibrieren | Button | setzt die aktuelle Lage als Nullpunkt |
| OLED invertiert | Schalter | Display-Farben umkehren |
| CaLi Simulation | Schalter | Simulationsmodus an/aus |
| Simulation Horizontal / Vertikal | Slider (−10…+10°) | Simulierte Winkel |

Beispiele für Dashboard-Karten und Automationen: [docs/home-assistant.md](docs/home-assistant.md)

## 🖥️ Display-Anzeige

```
┌──┬─────────────────────────┐
│  │        X:+1.3           │   ← Winkelwerte oder großes „OK“
│ ○│        Y:-0.4           │
│──│                         │
│──│   ┌─────────┬─┬───────┐ │
│  │   │    ●    │ │       │ │   ← horizontale Libelle
└──┴───┴─────────┴─┴───────┴─┘
 ↑ vertikale Libelle
```

Beide Libellen zeigen einen Bereich von ±15°; die Markierungen in der Mitte geben den Zielbereich an.

## 📁 Repository-Struktur

```
.
├── cali-libelle.yaml        # ESPHome-Konfiguration
├── secrets.yaml.example     # Vorlage für Zugangsdaten
├── gehaeuse/                # STL-Dateien fürs 3D-gedruckte Gehäuse
├── docs/
│   ├── bilder/              # Verdrahtungsplan, Gehäuse-Vorschau
│   ├── verdrahtung.md       # Pinbelegung & Anschluss
│   └── home-assistant.md    # Dashboard- & Automations-Beispiele
├── .github/workflows/       # CI: prüft & kompiliert die Konfiguration
├── CHANGELOG.md
└── LICENSE
```

## 🔒 Sicherheit

`secrets.yaml` steht in `.gitignore` und wird **nie** mit hochgeladen. Die API läuft bewusst ohne
Verschlüsselung (für ein abgeschlossenes Wohnmobil-Netz gedacht). Wer CaLi in einem fremden Netz
betreibt, sollte `api: encryption: key: !secret api_key` und ein OTA-Passwort ergänzen.

## 📄 Lizenz

MIT – siehe [LICENSE](LICENSE).
