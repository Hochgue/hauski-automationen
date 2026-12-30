# Heizung: eine Automation pro Raum

Statt mehrerer Automationen pro Heizkörper regelt eine einzige Automation den Raum:
Wochenplan, Anwesenheit, offenes Fenster und Außentemperatur.

Ausführlich: **https://www.hauski.at/automationen/heizung/**

| Datei | Zweck |
|---|---|
| [komfort-sensor.yaml](komfort-sensor.yaml) | Template-Sensor „jemand ist im Raum“, kommt in die templates.yaml |
| [heizung-raum.yaml](heizung-raum.yaml) | Automation für einen Raum, pro Raum kopieren und anpassen |
| [trv-sync.yaml](trv-sync.yaml) | schickt die Raumtemperatur an den Thermostat (nötig bei externem Raumsensor) |
| [trv-waechter.yaml](trv-waechter.yaml) | optional: passt auf, dass die Thermostate nach dem Raumsensor regeln |

## Gelernt: neustartfest bauen

Die erste Fassung hat über `last_changed` gerechnet, wie lange jemand im Raum ist.
Nach einem Neustart von Home Assistant oder Zigbee2MQTT galten alle Sensoren als
„gerade geändert“, und jeder Raum ging auf Komfort. Seit Dezember 2026 übernimmt
das ein eigener Komfort-Sensor mit `delay_on`, der jeden Neustart übersteht.

Zeiten und Solltemperaturen im Block `soll` sind Beispielwerte.

## Gelernt: Raumtemperatur regelmäßig senden

Ein Thermostat mit externem Raumsensor braucht laufend neue Werte. Wir haben anfangs
nur bei einer Änderung gesendet. Nachts blieb die Temperatur lange gleich, der
TRVZB bekam nichts mehr und schaltete auf `remote_source_offline`. Dasselbe passierte,
weil die Übertragung an ein geschlossenes Fenster gebunden war. Seit Dezember 2026
sendet `trv-sync.yaml` zusätzlich alle 5 Minuten und ohne Fenster-Bedingung.
