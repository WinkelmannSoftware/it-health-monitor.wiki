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

`fast` enthält Systemmessungen, `health` Datenträger-/SMART-/NVMe-Rohdaten. Die lokale Agenthistorie arbeitet unabhängig von der optionalen zentralen Übertragung.

## Anzeigen

```bash
sudo ls -lah /var/lib/wsittc-agent/history/
sudo tail -n 5 /var/lib/wsittc-agent/history/fast-$(date +%F).jsonl | jq
sudo tail -n 5 /var/lib/wsittc-agent/history/health-$(date +%F).jsonl | jq
sudo wsittc-agent --history-24h
```

## Manuell schreiben

```bash
sudo wsittc-agent --record-fast
sudo wsittc-agent --record-health
```

`--record` bleibt Kompatibilitätsalias für `--record-health`. Fehlende Compact-Felder werden in der 24h-Auswertung nicht als künstliche Nullwerte interpretiert.
