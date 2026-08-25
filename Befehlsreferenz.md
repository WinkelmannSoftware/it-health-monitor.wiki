# Befehlsreferenz

| Befehl | Zweck |
|---|---|
| `wsittc-agent` | menschenlesbarer Snapshot |
| `wsittc-agent --help` | Hilfe |
| `wsittc-agent --version` | interne Agent-Version |
| `wsittc-agent --doctor` | vollständige Betriebsprüfung |
| `wsittc-agent --check-config` | lokale Konfiguration validieren |
| `wsittc-agent --policy-status` | Managed-Policy-Zustand anzeigen |
| `wsittc-agent --schedule-status` | Modus, Quelle und Intervalle anzeigen |
| `wsittc-agent --maintenance 2m` | kurze Wartung aktivieren |
| `wsittc-agent --maintenance default` | Wartungsstandard aktivieren |
| `wsittc-agent --maintenance-off` | Wartung beenden |
| `wsittc-agent --identity` | stabile IDs anzeigen |
| `wsittc-agent --technical` | technische Zusatzdetails |
| `wsittc-agent --json` | vollständiger JSON-Snapshot |
| `wsittc-agent --json-system` | System-JSON |
| `wsittc-agent --json-disk` | Datenträger-JSON |
| `wsittc-agent --json-inventory` | Inventar-JSON |
| `wsittc-agent --legacy-json` | altes Kompatibilitätsformat |
| `wsittc-agent --record-fast` | Systemhistorie schreiben |
| `wsittc-agent --record-health` | SMART/NVMe-Historie schreiben |
| `wsittc-agent --record` | Alias für `--record-health` |
| `wsittc-agent --history-24h` | lokale 24h-Zusammenfassung |
| `wsittc-agent --run-scheduled` | Scheduler-Lauf ausführen |
| `wsittc-agent --outbox-status` | Outbox prüfen |
| `wsittc-agent --queue-inventory` | Inventar puffern |
| `wsittc-agent --sync-now` | Outbox synchronisieren |

Optionale Pfade: `--config`, `--history-dir`, `--outbox-dir` und `--state-dir`. Nur eine JSON-Ausgabeoption gleichzeitig verwenden.

Die Kommandos `--policy-status`, `--schedule-status` und `--doctor` lösen keine willkürlichen Remote-Befehle aus; sie zeigen beziehungsweise prüfen lokalen Agentzustand.
