# Praktische Prüfung v1.0.13

Keine privaten Hostdaten oder echten Token in öffentliche Prüfprotokolle übernehmen.

## Aktueller Teststand

### Test A – Legacy-Kompatibilität

**Ergebnis: BESTANDEN**

- Agent v1.0.13 installiert
- Legacy Token weiterhin akzeptiert
- Synchronisierung erfolgreich
- ohne Managed Policy bleibt lokale Konfiguration aktiv

### Test B – Device Token und Managed Policy

**Ergebnis: BESTANDEN**

- Testsystem: Debian GNU/Linux 13
- Testgerät: `wsittc-debian`
- Enrollment erfolgreich
- individuelles Device Token erhalten
- Ingestion erfolgreich
- zentrale Policy erkannt und Policy v1 geladen
- Hash validiert und Policy angewendet
- Policy-Status `Aktuell`
- Scheduler nutzt `WS.ITTC Policy v1`
- Doctor: `0 Fehler | 0 Hinweise`

Ein hwmon-Gerät ohne Temperaturkanal ist nur Information und kein Fehler.

## Wiederverwendbare Prüfliste

- [ ] Paket und SHA256 geprüft
- [ ] interne Version korrekt
- [ ] `--doctor`, `--check-config`, `--policy-status` erfolgreich
- [ ] lokale oder Managed-Policy-Quelle korrekt
- [ ] Scheduler `active (waiting)`
- [ ] System- und Datenträgermessung geprüft
- [ ] stabile IDs vorhanden
- [ ] Wartungsmodus geprüft
- [ ] Outbox, Offline-Pufferung und Quarantäne geprüft
- [ ] Device Token mit Modus `0600`
- [ ] Legacy-Migration bei Bedarf geprüft
- [ ] keine lokale fachliche Ampelbewertung

## Release-Bugfix

Paketrevision `v1.0.13.2` enthält den Fix gegen doppelte `[transport]`-Tabellen. Neuinstallation, Upgrade, Idempotenz, Endpoint, Token-Datei, Timeout, Batch-Größe, Inline-Kommentare und CRLF sind automatisiert getestet.
