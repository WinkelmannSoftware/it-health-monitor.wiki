# Managed Policy und Effective Config

Agent v1.0.13 kann zentrale Monitoring-Einstellungen empfangen und als Managed Policy verwenden. Diese Funktion setzt ein individuelles Device Token voraus.

## Ablauf aus Sicht des Agents

Der Agent kann:

- Policy-Hinweise in einer erfolgreichen Ingestion-Antwort erkennen
- die gewünschte Policy-Version erkennen
- die Policy abrufen
- den Policy-Hash validieren
- ETag und `If-None-Match` verwenden
- HTTP `304 Not Modified` verarbeiten
- Policy-Dateien atomar lokal speichern
- gewünschten und angewendeten Stand persistent verwalten
- Applied, Rejected oder Error an WS.ITTC melden
- zentrale Schedulerwerte verwenden

## Lokaler Policy-Pfad

```text
/var/lib/wsittc-agent/policy/
```

Der Agent verwaltet dort unter anderem aktiven, vorherigen und persistenten Policy-Zustand. Die Dateien sollten nicht manuell editiert werden.

## Effective Config

Die Managed Policy ersetzt nicht die gesamte lokale Konfiguration:

```text
lokale config.toml + gültige Managed Policy = Effective Config
```

Lokal bleiben insbesondere:

- Transportaktivierung
- Server-Endpunkt
- Token-Datei
- Timeout und Batch-Größe
- Geräteidentität

Policy v1.0.13 kann aktuell Systemintervall, Datenträgerintervall, Wartungsintervalle und Wartungsdauer für den Scheduler übernehmen.

## Status prüfen

```bash
sudo wsittc-agent --policy-status
sudo wsittc-agent --schedule-status
sudo wsittc-agent --doctor
```

Ein erfolgreicher Zustand kann beispielsweise zeigen:

```text
Quelle: Managed Policy
Schema: 1.0
Gewünscht: Version 1
Angewendet: Version 1
Status: Aktuell
```

`--schedule-status` zeigt bei aktiver Policy beispielsweise:

```text
Konfigurationsquelle: WS.ITTC Policy v1
```

## Fehler- und Offlineverhalten

Bei einem vorübergehenden Server- oder Netzwerkfehler verwendet der Agent die letzte gültig aktivierte Policy weiter. Wurde noch nie eine Policy angewendet, bleibt die lokale `config.toml` wirksam.

Legacy Tokens erhalten keine Managed-Policy-Hinweise. Messung, Historie und Outbox funktionieren dabei weiterhin mit lokaler Konfiguration.

## Noch nicht vollständig runtime-aktiv

Im Schema vorhandene Felder für separates Heartbeat, neue Mini-/Detailed-Health-Payloads, Inventory Policy, Immediate Events, Diagnostic Mode, dynamische Metrikauswahl und vollständige Jitter-Ausführung sind in v1.0.13 noch keine vollständig aktiven neuen Telemetriepfade.
