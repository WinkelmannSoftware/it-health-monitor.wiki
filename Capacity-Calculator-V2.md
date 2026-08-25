# Capacity Calculator V2

Der Capacity Calculator V2 lernt aus den real empfangenen Agent-Nachrichten einer Installation. Eine feste Annahme von 2 KB pro Nachricht ist nur noch der Startwert bei unzureichender Datenbasis.

## Datenbasis

- rollierendes Fenster: 30 Tage
- aktuelle Baseline: `capacity_baselines`
- monatliche Historie: `capacity_baseline_history`
- Neuberechnung höchstens alle 24 Stunden
- ab 50 Nachrichten: `source = observed`
- unter 50 Nachrichten: `source = fallback`
- Fallback: `2048` Bytes pro Payload und Datenbanknachricht

Eine aktuelle praktische Messung umfasste ungefähr 438 Nachrichten: durchschnittlich etwa 1836 Bytes Payload, mindestens 1093 und höchstens 2558 Bytes. Diese Werte sind eine Momentaufnahme der Entwicklungsinstallation, keine feste Produktkonstante.

## Traffic und PostgreSQL-Speicher

Traffic wird mit der beobachteten durchschnittlichen Payloadgröße berechnet. Der PostgreSQL-Bedarf wird getrennt anhand der realen Relation ermittelt:

```text
effective DB bytes per message
= ceil(pg_total_relation_size('agent_messages') / Anzahl Nachrichten)
```

Damit werden Relation, TOAST-Daten und Indizes berücksichtigt. Die Speicherschätzung gilt für `agent_messages`, nicht pauschal für jede gegenwärtige oder zukünftige WS.ITTC-Tabelle.

## Bedienung

Das Frontend übernimmt zunächst die tatsächlich erkannte Systemzahl. Bei zwei vorhandenen Systemen startet der Rechner daher mit `2`. Für Szenarien kann der Benutzer beispielsweise `25`, `100` oder `700` einsetzen.

Die Nachrichtenhäufigkeit wird nur aus aktuell implementierten periodischen Streams abgeleitet. Noch nicht runtime-aktive Heartbeat-, Detailed-Health-, Event-, Maintenance- oder Diagnostic-Streams werden nicht als Phantomlast eingerechnet.
