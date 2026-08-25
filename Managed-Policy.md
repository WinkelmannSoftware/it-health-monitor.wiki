# Managed Policy

Der Policy Client ist neu in Agent v1.0.13. Die Version befindet sich am 25.08.2026 im finalen Release-Test auf dem Feature-Branch und ist noch kein veröffentlichtes GitHub-Release.

## Implementierter Ablauf

Der Agent kann:

- Policy-Hinweise aus erfolgreichen Ingestion-Antworten erkennen
- gewünschte Policy-Version und ETag verarbeiten
- die Policy vom Server laden
- `If-None-Match` senden und HTTP `304 Not Modified` verarbeiten
- den kanonischen Policy-Hash validieren
- Policy und Status atomar und persistent speichern
- `active`, `previous` und `state` verwalten
- angewendete, abgelehnte oder fehlerhafte Policies melden
- bei Serverfehlern die letzte gültige Policy weiterverwenden

Lokaler Pfad:

```text
/var/lib/wsittc-agent/policy/
```

Status:

```bash
sudo wsittc-agent --policy-status
sudo wsittc-agent --schedule-status
```

## Effective Configuration

Die Managed Policy ersetzt nicht die gesamte lokale Konfiguration:

```text
lokale config.toml + gültige Managed Policy = Effective Configuration
```

Transport, Server-Endpunkt, Token-Datei und Geräteidentität bleiben lokal. v1.0.13 übernimmt aktuell System-, Datenträger- und Wartungsintervalle sowie die Wartungsdauer aus Policy v1.

Aktuelle Laufzeitwerte:

- System: 5 Minuten
- Datenträger/SMART: 2 Stunden
- Wartung: System 1 Minute, Datenträger 10 Minuten, Standarddauer 2 Stunden

Ein erfolgreicher Test zeigte `Konfigurationsquelle: WS.ITTC Policy v1`.

## Default Policy Schema 1.0

| Bereich | Wert |
|---|---|
| Heartbeat | 300 Sekunden |
| Mini Health | 300 Sekunden |
| Mini-Health-Metriken | `cpu_percent`, `ram_percent`, `cpu_temperature_c`, `filesystem_used_percent`, `disk_temperature_c`, `load_1m` |
| Detailed Health | 43200 Sekunden |
| Disk / SMART | 7200 Sekunden |
| Inventory | 86400 Sekunden |
| Jitter | bis etwa 30 Sekunden |
| Maintenance System | 60 Sekunden |
| Maintenance Disk | 600 Sekunden |
| Maintenance max/default duration | 7200 Sekunden |

## Vorbereitet, aber noch nicht vollständig runtime-aktiv

- 🟡 separates Heartbeat-Verhalten
- 🟡 neues Mini-Health-Payload
- 🟡 Detailed Health Policy
- 🟡 Inventory Policy als eigener neuer Laufzeitpfad
- 🟡 Immediate Events
- 🟡 Diagnostic Mode
- 🟡 dynamische Metric Selection
- 🟡 vollständige Jitter-Ausführung

Diese Felder sind im Schema vorhanden und validierbar, stellen aber noch keine vollständig aktiven neuen Telemetriepfade dar.

## Beispiel eines erfolgreichen Zustands

```text
Quelle: Managed Policy
Schema: 1.0
Gewünscht: Version 1
Angewendet: Version 1
Status: Aktuell
Hash: sha256:32e663fe772f147541be1854fb287e7b118ca9cfbaff183fec33744be1b542ef
ETag: "policy-1-32e663fe772f1475"
```

## Praktischer Rollouttest

```text
policy_version: 1
total_devices: 2
device_token_devices: 1
legacy_devices: 1
current: 1
pending: 0
error: 0
```

Damit wurde die schrittweise Migration mit einem Device-Token-Gerät und einem Legacy-Gerät erfolgreich geprüft.
