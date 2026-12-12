# Deployments, die sich selbst absichern

**Kurz:** Ein eigenes Deploy-Werkzeug veröffentlicht elf Projekte (statische Astro-Seiten und Laravel-Apps) auf Shared Hosting, weitere sind im Aufbau. Es prüft vor jedem Release, was schiefgehen kann, schaltet atomar um und geht bei Fehlern automatisch auf den letzten Stand zurück.

## Problem

Viele kleine Projekte, ein Entwickler, wenig Zeit. Jedes Projekt hatte seinen eigenen Weg auf den Server: mal FTP, mal ein Skript, mal von Hand. Fehler fielen erst live auf, ein Rückweg fehlte, und niemand wusste genau, welcher Stand gerade online ist.

## Randbedingungen

- Shared Hosting, keine Container, kein Kubernetes
- keine Zugangsdaten in GitHub, auch nicht als CI-Secret
- statische Seiten und Laravel mit demselben Ablauf
- ein Rollback muss im Notfall immer funktionieren

## Entscheidung

Ein Deploy-Werkzeug mit festem Ablauf. Jede Prüfung ist ein **Gate**: Ist es rot, geht nichts live.

```mermaid
flowchart LR
    A[Vorprüfung<br/>Umgebung, Code-Stand] --> B[Gates vor dem Build<br/>CI, Changelog, Bausteine, Sicherheit]
    B --> C[Build und Prüfung<br/>Qualität, Barrierefreiheit]
    C --> D[atomarer Wechsel]
    D --> E{Smoke-Test}
    E -->|rot| RB[automatischer Rollback]
    E -->|grün| T[Release markiert]
```

Leitideen:

- **Atomar:** Releases liegen nebeneinander, Umschalten und Zurückschalten dauern Millisekunden. Bei Laravel sichert das Deploy-Werkzeug vor Migrationen die Datenbank.
- **Geprüft ist, was live geht:** Hochgeladen wird genau der Commit, den die CI geprüft hat, nicht der lokale Arbeitsstand.
- **Der Rückweg bleibt offen:** Ein Rollback braucht keine Vorprüfung und läuft auch mit altem Werkzeug-Stand.
- **Notausgänge mit Begründung:** Ein Gate lässt sich im Notfall überspringen, aber nur mit Begründung im Log.

## Ergebnis

- ein Befehl je Projekt, gleicher Ablauf für Astro und Laravel
- die meisten Fehler stoppen die Gates vor dem Upload; fällt der Smoke-Test durch, ist nach Sekunden wieder der alte Stand live
- jeder Live-Stand ist nachvollziehbar, jeder Lauf protokolliert
- Changelog-Pflicht: Nutzer sehen, was sich geändert hat

## Wie es weitergeht

Das Deploy-Werkzeug ist nicht fertig, sondern wächst mit den Projekten. Die Gates kamen nach und nach dazu, jeweils als Antwort auf ein echtes Problem: erst CI und Smoke-Test, später der Stand der gemeinsamen Bausteine, Changelog-Pflicht, Qualität und Sicherheit, zuletzt Prüfungen für Laravel. Jede Änderung läuft als Pull Request mit eigener CI, in den ersten vier Wochen waren es über 50.

Was ich heute anders machen würde: Bash war schnell am Start und trägt bis heute, samt eigener Tests. Bei dieser Größe würde ich die Regeln aber früher in eine Sprache mit gängigem Test-Framework ziehen und Bash nur für die Aufrufe der Systemwerkzeuge behalten.

---

Wie das im Detail aufgebaut ist, erzähle ich gern im Gespräch.
