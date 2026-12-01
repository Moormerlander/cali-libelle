# Home Assistant – Beispiele

Die Entitäts-IDs unten gehen vom Gerätenamen `cali-libelle` aus. Prüfe die tatsächlichen IDs unter
*Einstellungen → Geräte & Dienste → ESPHome → Digitale Libelle*.

## Dashboard-Karte

```yaml
type: vertical-stack
cards:
  - type: tile
    entity: sensor.cali_libelle_cali_status
    name: Libelle
    icon: mdi:spirit-level
  - type: horizontal-stack
    cards:
      - type: gauge
        entity: sensor.cali_libelle_horizontal
        name: Quer
        min: -5
        max: 5
        needle: true
        severity:
          green: -0.8
          yellow: -2
          red: -5
      - type: gauge
        entity: sensor.cali_libelle_vertikal
        name: Längs
        min: -5
        max: 5
        needle: true
        severity:
          green: -0.8
          yellow: -2
          red: -5
  - type: entities
    entities:
      - entity: button.cali_libelle_kalibrieren
      - entity: switch.cali_libelle_oled_invertiert
      - entity: switch.cali_libelle_cali_simulation
```

## Automation: Benachrichtigung, wenn das Wohnmobil gerade steht

```yaml
alias: CaLi – Wohnmobil steht gerade
trigger:
  - platform: state
    entity_id: sensor.cali_libelle_cali_status
    to: "OK"
    for: "00:00:05"
action:
  - service: notify.mobile_app_mein_handy
    data:
      title: "🫧 CaLi"
      message: "Wohnmobil steht gerade – Keile passen!"
mode: single
```

## Template: Welche Seite muss hoch?

```yaml
template:
  - sensor:
      - name: "CaLi Hinweis"
        state: >
          {% set x = states('sensor.cali_libelle_horizontal') | float(0) %}
          {% set y = states('sensor.cali_libelle_vertikal') | float(0) %}
          {% set ns = namespace(t=[]) %}
          {% if x > 0.8 %}{% set ns.t = ns.t + ['links anheben'] %}
          {% elif x < -0.8 %}{% set ns.t = ns.t + ['rechts anheben'] %}{% endif %}
          {% if y > 0.8 %}{% set ns.t = ns.t + ['hinten anheben'] %}
          {% elif y < -0.8 %}{% set ns.t = ns.t + ['vorne anheben'] %}{% endif %}
          {{ ns.t | join(', ') if ns.t else 'Gerade' }}
```

> ⚠️ Welche Seite bei positivem Winkel „hoch“ muss, hängt von der Einbaurichtung ab.
> Einmal testen (z. B. Keil links unterlegen) und die Seiten im Template ggf. tauschen.

## Simulationsmodus

1. **CaLi Simulation** einschalten.
2. Mit den Slidern **Simulation Horizontal / Vertikal** beliebige Winkel einstellen.
3. Display, Sensoren und Status verhalten sich wie im echten Betrieb – ideal zum Testen von
   Dashboards und Automationen (oder für Videoaufnahmen), ohne das Fahrzeug zu bewegen.
