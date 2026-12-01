# Gehäuse

3D-druckbares Gehäuse für die CaLi in drei Teilen.

![Gehäuseteile](../docs/bilder/gehaeuse.png)

> 💡 GitHub zeigt STL-Dateien direkt als drehbares 3D-Modell an – einfach eine Datei anklicken.

## Teile

| Datei | Teil | Maße (B × T × H) |
|---|---|---|
| [`Libelle_Case.stl`](Libelle_Case.stl) | Hauptgehäuse mit Display-Fenster | 49,8 × 50,6 × 38,6 mm |
| [`Libelle_Backplate.stl`](Libelle_Backplate.stl) | Rückwand | 47,2 × 15,5 × 37,1 mm |
| [`Libelle_Bottom.stl`](Libelle_Bottom.stl) | Boden | 47,0 × 45,6 × 7,0 mm |

Materialbedarf insgesamt: höchstens ca. 23 g PLA (bei 100 % Füllung, real deutlich weniger).

## Druckeinstellungen

| Einstellung | Wert |
|---|---|
| Material | _TODO_ |
| Schichthöhe | _TODO_ |
| Infill | _TODO_ |
| Stützstrukturen | _TODO_ |
| Wände / Perimeter | _TODO_ |

> Für den Einsatz im Wohnmobil ist **PETG oder ASA** empfehlenswert: PLA kann sich im Sommer
> hinter der Windschutzscheibe verformen.

## Montage

_TODO: Reihenfolge, Schrauben/Einsätze, Befestigung von ESP32-C3, MPU6050 und OLED._

Wichtig für die Messgenauigkeit: Der MPU6050 muss **fest und spielfrei** im Gehäuse sitzen und
das Gehäuse fest am Fahrzeug montiert sein. Nach dem Einbau einmal kalibrieren
(siehe [README](../README.md#-einbaulage--kalibrierung)).
