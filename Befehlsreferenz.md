# Vollständige Befehlsreferenz

| Befehl | Zweck |
|---|---|
| `wsittc-agent` | manueller menschenlesbarer Snapshot |
| `wsittc-agent --help` | Hilfe anzeigen |
| `wsittc-agent --version` | Version anzeigen |
| `wsittc-agent --doctor` | Betriebsprüfung |
| `wsittc-agent --check-config` | Konfiguration prüfen |
| `wsittc-agent --schedule-status` | Modus und Intervalle anzeigen |
| `wsittc-agent --maintenance 2m` | Wartung 2 Minuten |
| `wsittc-agent --maintenance default` | Wartungsstandard |
| `wsittc-agent --maintenance 24h` | Wartung 24 Stunden |
| `wsittc-agent --maintenance-off` | Wartung beenden |
| `wsittc-agent --identity` | stabile IDs anzeigen |
| `wsittc-agent --technical` | technische Zusatzdetails |
| `wsittc-agent --json` | kompletter WS.ITTC-JSON-Snapshot |
| `wsittc-agent --json-system` | System-JSON |
| `wsittc-agent --json-disk` | Datenträger-JSON |
| `wsittc-agent --json-inventory` | Inventar-JSON |
| `wsittc-agent --legacy-json` | altes Kompatibilitätsformat |
| `wsittc-agent --record-fast` | Systemhistorie schreiben |
| `wsittc-agent --record-health` | SMART/NVMe-Historie schreiben |
| `wsittc-agent --record` | Alias für `--record-health` |
| `wsittc-agent --history-24h` | 24h-Zusammenfassung |
| `wsittc-agent --run-scheduled` | Scheduler manuell ausführen |
| `wsittc-agent --outbox-status` | Outbox prüfen |
| `wsittc-agent --queue-inventory` | Inventar puffern |
| `wsittc-agent --sync-now` | Outbox synchronisieren |
| `--config <Pfad>` | alternative Konfiguration |
| `--history-dir <Pfad>` | alternatives Historienverzeichnis |
| `--outbox-dir <Pfad>` | alternatives Outboxverzeichnis |
| `--state-dir <Pfad>` | alternatives Statusverzeichnis |

Nur eine JSON-Ausgabeoption gleichzeitig verwenden.
