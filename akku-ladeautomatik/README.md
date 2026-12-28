# Akku-Ladegeräte schalten sich selbst ab

![Akku-Ladegeräte schalten sich selbst ab](bilder/titelbild.jpg)

Akku einstecken und vergessen: Ist der Akku voll, schaltet Home Assistant die Ladegeräte ab.
Alle fünf Minuten wird kurz nachgesehen, ob ein neuer Akku eingesteckt wurde.

Ausführlich: **https://www.hauski.at/automationen/akku-ladeautomatik/**

| Datei | Zweck |
|---|---|
| [akku-ladeautomatik.yaml](akku-ladeautomatik.yaml) | Automation: Abschalten nach Ladeende und regelmäßige Prüfung |

Voraussetzung: eine schaltbare Zwischensteckdose mit Leistungsmessung. Funktioniert mit jedem Ladegerät,
das nach dem Wiedereinschalten von selbst weiterlädt.
