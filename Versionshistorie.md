# Versionshistorie

## 1.0.13 – finaler Release-Test

Basis ist v1.0.12.1. Neu beziehungsweise erweitert:

- Device-Token-Unterstützung
- Managed Policy Client
- Policy-Hinweise aus Ingestion-Antworten
- ETag, `If-None-Match` und HTTP `304 Not Modified`
- kanonische SHA-256-Policy-Hash-Prüfung
- atomare lokale Policy-Speicherung und persistenter Policy State
- Applied-/Rejected-/Error-Reports
- Effective Config für Schedulerwerte
- `--policy-status`
- erweiterte Ausgaben in `--schedule-status` und `--doctor`
- Installer-Fix gegen zusätzliche `[transport]`-Tabellen

Interne Version: `1.0.13`. Aktueller Paketkandidat: `wsittc-linux-agent-v1.0.13.2.zip`; Projektordner: `wsittc-linux-agent-v1.0.13`.

## 1.0.12.1

- eindeutige Semantik fehlender Compact-Felder
- echte Nullwerte bleiben im Detailed-Modus erhalten
- korrigierte 24-Stunden-Auswertung

## 1.0.12

- `--check-config`
- erweiterter `--doctor`
- SHA256-Prüfung im Installer
- Outbox-Quarantäne
- stabilisierte Scheduler-Prüfung

## 1.0.11

- lokale, offlinefähige Outbox
- optionaler HTTPS-Transport mit separater Token-Datei
- append-only Tageshistorien

Ältere Versionsdetails stehen im `CHANGELOG.md` des Agent-Repositories.
