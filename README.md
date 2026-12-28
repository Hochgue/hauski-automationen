<p align="center">
  <a href="https://www.hauski.at">
    <img src="bilder/hauski-logo.jpg" alt="HausKI – Hochreiter Günther" width="560">
  </a>
</p>

<h3 align="center">Automationen für Home Assistant – aus der Praxis, für die Praxis</h3>

<p align="center">
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-YAML-18BCF2?logo=homeassistant&logoColor=white" alt="Home Assistant"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Lizenz-MIT-2563eb" alt="MIT-Lizenz"></a>
  <a href="https://www.hauski.at/automationen/"><img src="https://img.shields.io/badge/Beschreibungen-hauski.at-0d1524" alt="hauski.at"></a>
</p>

---

Hier liegt der YAML-Code zu den Automationen aus meinem Smart-Home-Projekt **HausKI**.
Was eine Automation macht, warum es sie gibt und **was man dafür braucht**, steht jeweils auf
**[hauski.at/automationen](https://www.hauski.at/automationen/)**. Hier gibt es den Code zum Übernehmen.

## Automationen

| | Automation | Code | Beschreibung |
|:-:|---|:-:|:-:|
| ⚡ | **Geschirrspüler startet mit Sonnenstrom**<br><sub>Start bei PV-Überschuss oder günstigem Börsenstrom, per Taster scharf geschaltet</sub> | [📂 Code](geschirrspueler/) | [🌐 hauski.at](https://www.hauski.at/automationen/geschirrspueler/) |
| ⚡ | **Akku-Ladegeräte schalten sich selbst ab**<br><sub>Abschalten nach Ladeende, alle 5 Minuten Prüfung auf neuen Akku</sub> | [📂 Code](akku-ladeautomatik/) | [🌐 hauski.at](https://www.hauski.at/automationen/akku-ladeautomatik/) |
| 🎯 | **Game on: Dartraum mit einem Befehl**<br><sub>Licht, PC, Fernseher, Lautsprecher und Playlist mit einem Sprachbefehl</sub> | [📂 Code](dartraum/) | [🌐 hauski.at](https://www.hauski.at/automationen/dartraum/)<br>[▶️ Video](https://www.youtube.com/watch?v=6-kDXVIaj8E) |
| 🔥 | **Heizung: eine Automation pro Raum**<br><sub>Wochenplan, Anwesenheit, Fenster und Außentemperatur, neustartfest</sub> | [📂 Code](heizung/) | [🌐 hauski.at](https://www.hauski.at/automationen/heizung/) |

Weitere Automationen kommen nach und nach dazu.

## So übernimmst du eine Automation

1. Auf **hauski.at** nachlesen, was die Automation braucht.
2. In Home Assistant **Einstellungen → Automationen & Szenen** öffnen (bei Skripten: Reiter **Skripte**).
3. **Automation erstellen → Neue Automation erstellen**, dann rechts oben über **⋮ → In YAML bearbeiten** umschalten.
4. Den Inhalt der YAML-Datei einfügen.
5. Die Entitäten, die im Kopf der Datei aufgelistet sind, durch deine eigenen ersetzen.
6. Speichern und testen.

> [!IMPORTANT]
> Die Entitäten im Code sind Platzhalter oder Beispielnamen. Ohne Anpassung läuft nichts.

> [!NOTE]
> Der Code läuft bei mir, aber jedes Haus ist anders. Nutzung auf eigene Verantwortung.
> Arbeiten an der Elektroinstallation gehören in die Hände eines Fachbetriebs.

## Fragen und Ideen

Fehler gefunden oder eine bessere Idee? Gerne als [Issue](../../issues) oder über
[hauski.at/kontakt](https://www.hauski.at/kontakt/).

<p align="center">
  <sub>Günther Hochreiter · <a href="https://www.hauski.at">hauski.at</a> · Oberösterreich</sub>
</p>
