# Deinstallation

## Normale Deinstallation

Für das veröffentlichte Release aus `main`:

```bash
curl -fsSL https://raw.githubusercontent.com/WinkelmannSoftware/it-health-monitor/main/uninstall.sh \
  -o /tmp/uninstall-it-health-monitor.sh
sudo bash /tmp/uninstall-it-health-monitor.sh
```

Entfernt werden Binary sowie systemd-Service und -Timer. Erhalten bleiben absichtlich:

- `/etc/wsittc-agent/config.toml`
- `/etc/wsittc-agent/agent.token`
- `/var/lib/wsittc-agent/history/`
- `/var/lib/wsittc-agent/outbox/`
- `/var/lib/wsittc-agent/policy/`
- stabile Geräte- und Statusdaten unter `/var/lib/wsittc-agent/`

## Prüfung

```bash
command -v wsittc-agent || echo "wsittc-agent entfernt"
systemctl status wsittc-agent-scheduler.timer --no-pager
```

## Vollständige Datenlöschung

> Achtung: Eine vollständige Löschung entfernt auch Device Token, Geräteidentität, Managed Policy, Historie und ungesendete Outbox-Nachrichten. Sie ist nicht Bestandteil der normalen Deinstallation und muss bewusst anhand der eigenen Sicherungs- und Enrollment-Strategie erfolgen.

Für eine spätere Wiederinstallation zuerst die passende veröffentlichte Paketversion und deren Prüfsumme kontrollieren.
