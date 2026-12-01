# Verdrahtung

Alle Module laufen mit **3,3 V** vom ESP32-C3. MPU6050 und OLED teilen sich den I²C-Bus.

![Verdrahtung](bilder/verdrahtung.svg)

## Pinbelegung

| ESP32-C3 | MPU6050 (GY-521) | OLED SH1106 | Taster |
|---|---|---|---|
| 3V3 | VCC | VCC | – |
| GND | GND | GND | Pin 2 |
| GPIO4 (SDA) | SDA | SDA | – |
| GPIO5 (SCL) | SCL | SCL | – |
| GND | AD0 (→ Adresse 0x68) | – | – |
| GPIO0 | – | – | Pin 1 |

Der Taster schaltet GPIO0 gegen GND; der interne Pull-up ist in der Konfiguration aktiviert,
ein externer Widerstand ist nicht nötig. Entprellt wird per Software (20 ms).

## Schema

```
            ESP32-C3
          ┌───────────┐
   3V3 ───┤ 3V3       │
   GND ───┤ GND       │
          │     GPIO4 ├──── SDA ──┬── MPU6050 SDA
          │           │           └── OLED SDA
          │     GPIO5 ├──── SCL ──┬── MPU6050 SCL
          │           │           └── OLED SCL
          │     GPIO0 ├──── Taster ──── GND
          └───────────┘
```

## Hinweise zum Einbau im Wohnmobil

- Den MPU6050 **starr** mit dem Gehäuse und das Gehäuse **starr** mit dem Fahrzeug verbinden –
  jedes Spiel verfälscht die Messung.
- Einbaulage: Sensor flach, Z-Achse nach oben, Platine **quer** zur Fahrtrichtung
  (siehe Achsentabelle im README).
- Nicht direkt neben Heizung oder Kühlschrank montieren; starke Temperaturschwankungen lassen
  den Sensor leicht driften. Nach dem Einbau einmal kalibrieren.
- Versorgung über einen hochwertigen 12 V → 5 V USB-Adapter; billige Wandler können Störungen
  auf dem I²C-Bus verursachen.
- Bei langen I²C-Leitungen (> 30 cm) die Frequenz in der YAML von `400kHz` auf `100kHz` senken.

## I²C-Scan

Beim Start loggt ESPHome die gefundenen Geräte (`scan: true`). Erwartet werden:

```
[i2c] Found i2c device at address 0x3C   ← OLED
[i2c] Found i2c device at address 0x68   ← MPU6050
```
