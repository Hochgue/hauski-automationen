# HausKI · Automationen für Home Assistant

Hier liegt der YAML-Code zu den Automationen aus meinem Smart-Home-Projekt **HausKI**.
Was eine Automation macht, warum es sie gibt und was man dafür braucht, steht auf
**[hauski.at/automationen](https://www.hauski.at/automationen/)**. Hier gibt es nur den Code zum Übernehmen.

| Automation | Code | Beschreibung |
|---|---|---|
| Geschirrspüler startet mit Sonnenstrom | [geschirrspueler/](geschirrspueler/) | [hauski.at](https://www.hauski.at/automationen/geschirrspueler/) |
| Game on: Dartraum mit einem Befehl | [dartraum/](dartraum/) | [hauski.at](https://www.hauski.at/automationen/dartraum/) |
| Heizung: eine Automation pro Raum (+ Komfort-Sensor, TRV-Wächter) | [heizung/](heizung/) | [hauski.at](https://www.hauski.at/automationen/heizung/) |

## So übernimmst du eine Automation

1. In Home Assistant **Einstellungen → Automationen & Szenen** öffnen (bei Skripten: Reiter **Skripte**).
2. **Automation erstellen → Neue Automation erstellen**, dann rechts oben über **⋮ → In YAML bearbeiten** umschalten.
3. Den Inhalt der YAML-Datei einfügen.
4. Die Entitäten, die im Kopf der Datei aufgelistet sind, durch deine eigenen ersetzen.
5. Speichern und testen.

## Wichtig

- Die Entitäten im Code sind Platzhalter oder Beispielnamen. Ohne Anpassung läuft nichts.
- Der Code läuft bei mir, aber jedes Haus ist anders. Nutzung auf eigene Verantwortung.
- Arbeiten an der Elektroinstallation gehören in die Hände eines Fachbetriebs.

## Fragen und Ideen

Fragen gerne als [Issue](../../issues) oder über [hauski.at/kontakt](https://www.hauski.at/kontakt/).

Günther Hochreiter · [hauski.at](https://www.hauski.at)
