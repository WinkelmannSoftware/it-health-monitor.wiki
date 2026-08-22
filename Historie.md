# Lokale Historie

Standardpfad:

```text
/var/lib/wsittc-agent/history/
```

Tagesdateien:

```text
fast-YYYY-MM-DD.jsonl
health-YYYY-MM-DD.jsonl
```

`fast` enthält Systemmessungen.  
`health` enthält Datenträger-/SMART-/NVMe-Rohdaten.

## Historienverzeichnis anzeigen

```bash
sudo ls -lah /var/lib/wsittc-agent/history/
```

## Systemhistorie des heutigen Tages

```bash
sudo tail -n 5 /var/lib/wsittc-agent/history/fast-$(date +%F).jsonl | jq
```

## Datenträgerhistorie des heutigen Tages

```bash
sudo tail -n 5 /var/lib/wsittc-agent/history/health-$(date +%F).jsonl | jq
```

## 24-Stunden-Auswertung

```bash
sudo wsittc-agent --history-24h
```

## Systemmessung manuell schreiben

```bash
sudo wsittc-agent --record-fast
```

## Datenträgermessung manuell schreiben

```bash
sudo wsittc-agent --record-health
```

Kompatibilitätsalias:

```bash
sudo wsittc-agent --record
```

Fehlende Compact-Felder werden in der 24h-Auswertung nicht als künstliche Nullwerte interpretiert.
