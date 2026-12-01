# Changelog

## [3.0] – V3.0 HA

### Neu
- Home-Assistant-Integration über die native ESPHome-API
- Status-Textsensor (`OK`, Winkelwerte, `KALIBRIERT`, Simulation)
- Kalibrierung per Home-Assistant-Button zusätzlich zum Taster
- Simulationsmodus mit Schiebereglern für beide Achsen
- Schalter zum Invertieren des OLED-Displays
- Begrüßungsbildschirm beim Start
- Webinterface, OTA-Updates, Captive Portal
- 3D-druckbares Gehäuse (STL) und Verdrahtungsplan

### Geändert
- Achsen für den Quereinbau zugeordnet (Horizontal = MPU-Y, Vertikal = MPU-X)
- Passwort des Fallback-Hotspots in `secrets.yaml` ausgelagert
