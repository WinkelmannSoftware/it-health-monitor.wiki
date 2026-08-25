# Architektur und Server

## Komponenten

WS.ITTC besteht aktuell aus:

- Go-Backend
- PostgreSQL
- React-, TypeScript- und Vite-Frontend
- Linux-Agent `wsittc-agent`

Der Produktionszugriff erfolgt über Port `8080`. Port `5173` ist nur der Vite-Entwicklungsserver und kein normaler Produktionsport.

Wichtige Backend-Module sind `config`, `database`, `httpapi`, `devices`, `dashboard`, `health`, `agentauth`, `agentmessages`, `evaluation`, `enrollment`, `policy` und `policycontrol`.

## Verantwortlichkeiten

```text
Linux-Agent
  erfassen → normalisieren → lokal puffern → sicher übertragen

WS.ITTC-Server
  authentifizieren → speichern → bewerten → historisieren → bereitstellen
```

Der Agent erzeugt keine fachliche Ampel. Vom Gerät gemeldete technische Rohzustände wie SMART werden übertragen; die zentrale Bewertung führt der Server aus.

## Datenbankmigrationen

Der lokale Servercode enthält am 25.08.2026:

| Migration | Inhalt |
|---|---|
| `000001_initial_schema.sql` | initiales Schema |
| `000002_agent_ingestion.sql` | Agent-Ingestion |
| `000003_structured_measurements.sql` | strukturierte Messungen |
| `000004_health_evaluation.sql` | Health-Auswertung |
| `000005_monitoring_policy.sql` | Monitoring Policy und Retention |
| `000006_enrollment_credentials.sql` | Enrollment und Geräte-Credentials |
| `000007_policy_control.sql` | Device Policy State und Reports |
| `000008_capacity_baselines.sql` | beobachtete Kapazitäts-Baselines |

## Retention

Retention ist unabhängig von der Messhäufigkeit:

```text
Messen ≠ Übertragen ≠ dauerhaft speichern
```

Der aktuelle Code initialisiert folgende Serverwerte: Mini Health 30 Tage, Detailed Health 30 Tage, Raw Payload 14 Tage und Warnungen 365 Tage. Diese Werte sind der aktuelle Entwicklungsstandard, keine unveränderliche Empfehlung. Community soll sie zentral verwalten; Enterprise später pro Organisation.
