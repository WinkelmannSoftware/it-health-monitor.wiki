# Betriebsprüfung und Konfiguration

## Betriebsprüfung

```bash
sudo wsittc-agent --doctor
```

Der Doctor prüft unter anderem:

- Root-Rechte
- `lsblk`
- `smartctl`
- `lspci`
- `dmidecode`
- `journalctl`
- Konfiguration
- Historienverzeichnis
- Outbox
- Statusverzeichnis
- Scheduler
- hwmon-Temperatursensoren
- Transportstatus

Ein vollständig sauberer Stand endet beispielsweise mit:

```text
Ergebnis: 0 Fehler | 0 Hinweis(e)
```

## Konfiguration prüfen

```bash
sudo wsittc-agent --check-config
```

Standardpfad:

```text
/etc/wsittc-agent/config.toml
```

## Konfiguration anzeigen

```bash
sudo cat /etc/wsittc-agent/config.toml
```

## Konfiguration bearbeiten

```bash
sudo nano /etc/wsittc-agent/config.toml
```

Danach immer prüfen:

```bash
sudo wsittc-agent --check-config
```

## Erwartete Kernkonfiguration

```toml
[intervals]
system = "5m"
disk = "120m"

[maintenance]
system = "1m"
disk = "10m"
default_duration = "2h"

[diagnostics]
journal_lookback = "15m"
journal_max_events = 100

[transport]
enabled = false
endpoint = ""
token_file = "/etc/wsittc-agent/agent.token"
timeout = "15s"
batch_size = 20
```
