# Deinstallation

## Normale Deinstallation

```bash
curl -fsSL https://raw.githubusercontent.com/WinkelmannSoftware/it-health-monitor/main/uninstall.sh -o /tmp/uninstall-it-health-monitor.sh && sudo bash /tmp/uninstall-it-health-monitor.sh
```

Die normale Deinstallation entfernt:

- `/usr/local/bin/wsittc-agent`
- systemd-Service
- systemd-Timer

Erhalten bleiben absichtlich:

- `/etc/wsittc-agent/config.toml`
- `/etc/wsittc-agent/agent.token`
- `/var/lib/wsittc-agent/history/`
- `/var/lib/wsittc-agent/outbox/`

## Deinstallation prüfen

```bash
command -v wsittc-agent || echo "wsittc-agent entfernt"
```

```bash
systemctl status wsittc-agent-scheduler.timer --no-pager
```

Erwartet sinngemäß:

```text
wsittc-agent entfernt
Unit wsittc-agent-scheduler.timer could not be found.
```

## Vollständige Datenlöschung

> **Achtung:** Dieser Schritt löscht auch Konfiguration, Historie, Outbox und Agent-Token.

```bash
sudo rm -rf /etc/wsittc-agent /var/lib/wsittc-agent
```

## Wiederinstallation

```bash
curl -fsSL https://raw.githubusercontent.com/WinkelmannSoftware/it-health-monitor/main/install-from-github.sh -o /tmp/install-it-health-monitor.sh && sudo bash /tmp/install-it-health-monitor.sh
```

Danach:

```bash
sudo wsittc-agent --version
sudo wsittc-agent --doctor
sudo wsittc-agent --schedule-status
```
