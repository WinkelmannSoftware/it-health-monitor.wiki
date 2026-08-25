# Betriebsprüfung und Konfiguration

## Doctor

```bash
sudo wsittc-agent --doctor
```

Der Doctor prüft unter anderem:

- Root-Rechte
- `lsblk`, `smartctl`, `lspci`, `dmidecode` und `journalctl`
- lokale Konfiguration
- Policy State und Managed Policy
- Effective Configuration
- Transport
- Historie und Outbox
- Statusverzeichnis und Scheduler
- hwmon

Ein erfolgreicher praktischer v1.0.13-Test endete mit `0 Fehler | 0 Hinweise`. Ein hwmon-Gerät ohne Temperaturkanal ist lediglich Information. Virtuelle Maschinen können ohne hwmon-Temperatur und SMART arbeiten; das allein ist kein Fehler.

In v1.0.13 prüft der Doctor zusätzlich Policy State, Managed Policy und Effective Config.

## Konfiguration

```bash
sudo wsittc-agent --check-config
sudo nano /etc/wsittc-agent/config.toml
sudo wsittc-agent --check-config
```

Standardpfad:

```text
/etc/wsittc-agent/config.toml
```

Kernkonfiguration:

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
enabled = true
endpoint = "https://wsittc.example/api/v1/agent/messages"
token_file = "/etc/wsittc-agent/agent.token"
timeout = "15s"
batch_size = 20
```

Extern ist HTTPS Pflicht. Für localhost-Entwicklung ist HTTP erlaubt.

## Lokale und effektive Konfiguration

Transport, Endpoint, Token-Datei und Geräteidentität bleiben lokal. Eine gültige Managed Policy kann Laufzeitintervalle und Wartungswerte überlagern. Die wirksame Quelle zeigt:

```bash
sudo wsittc-agent --schedule-status
```

Der Installer legt bei Neuinstallationen genau eine `[transport]`-Tabelle an. Bei Upgrades bleiben vorhandene Transportwerte erhalten.
