# WS.ITTC

WS.ITTC ist ein entstehendes, selbst betriebenes IT Team Cockpit. Der **IT - Health - Monitor** ist ein zentraler Bestandteil: Linux-Agenten erfassen technische Rohdaten, der Server speichert und bewertet sie und das Webfrontend stellt Geräte, Historie und Zustände dar.

Das Projekt richtet sich an kleine Unternehmen, kleine IT-Teams, Selfhoster und Homelab-Anwender ohne eigenes großes Monitoring-Team.

## Entwicklungsstand am 25.08.2026

| Bereich | Status |
|---|---|
| Server, PostgreSQL und React-Weboberfläche | ✅ implementierte Grundlage |
| Agent-Ingestion, Geräteübersicht, Historie und Health-Auswertung | ✅ implementiert |
| Device Enrollment und individuelle Device Tokens | ✅ implementiert und praktisch getestet |
| Zentrale Monitoring Policy und Rolloutstatus | ✅ implementiert und praktisch getestet |
| Capacity Calculator V2 mit beobachteten Daten | ✅ implementiert |
| Community-Login mit `admin`/`viewer` | ⬜ geplant |
| E-Mail-Benachrichtigungen | ⬜ geplant |
| Sicheres Agent Auto-Update | ⬜ geplant |
| Enterprise-Funktionen für mehrere Organisationen | ⬜ spätere Entwicklungsstufe |

## Agent-Versionen

- Aktuell veröffentlichtes GitHub-Release: **v1.0.12.1**
- Aktueller Entwicklungskandidat: **v1.0.13** im Branch `feature/agent-policy-client-v1.0.13`
- Stand des Bugfixes: Commit `cda1b5718237e939846a9dddc03f9c820c3815a6`
- Paketkandidat: `wsittc-linux-agent-v1.0.13.2.zip`
- Interne Agent-Version und Projektordner bleiben `1.0.13` beziehungsweise `wsittc-linux-agent-v1.0.13`

Für v1.0.13 existieren am 25.08.2026 noch kein Merge nach `main`, kein Tag und kein GitHub-Release. Die Version befindet sich im finalen Release-Test.

## Grundprinzip

```text
Agent: sammelt → normalisiert → puffert → überträgt
Server: speichert → bewertet → historisiert → warnt
```

Health-Auswertung und Grenzwerte gehören auf den Server. Fehlende Sensorwerte werden als `unknown` behandelt und sind nicht automatisch ein Agentfehler.

## Aktuelle Architektur

- Go-Backend
- PostgreSQL
- React + TypeScript + Vite
- Produktionszugriff über Port `8080`
- Vite-Port `5173` ausschließlich für die Frontend-Entwicklung

## Dokumentation

Die Navigation führt zu Installation und Betrieb des Agenten sowie zu Serverarchitektur, APIs, Enrollment, Managed Policy, Health-Auswertung, Kapazitätsplanung, Sicherheit und Roadmap.

> Der Agent misst. WS.ITTC bewertet.
