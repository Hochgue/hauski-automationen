# Geschirrspüler startet mit Sonnenstrom

Der Geschirrspüler wird eingeräumt und per Taster „scharf“ gemacht. Home Assistant startet ihn,
sobald PV-Überschuss da ist, oder wenn der Börsenstrom günstig ist und heute nicht mehr viel Sonne kommt.

Ausführlich: **https://www.hauski.at/automationen/geschirrspueler/**

| Datei | Zweck |
|---|---|
| [geschirrspueler-automatisch-starten.yaml](geschirrspueler-automatisch-starten.yaml) | startet nach PV-Überschuss oder Strompreis |
| [geschirrspueler-taster.yaml](geschirrspueler-taster.yaml) | Taster schaltet die Steckdose und setzt „bereit“ |

Voraussetzung: Der Geschirrspüler setzt nach Stromausfall sein Programm fort (bei vielen Geräten der Fall, vorher testen).
