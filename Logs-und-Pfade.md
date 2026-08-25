# Logs und wichtige Pfade

## Journal

```bash
sudo journalctl -u wsittc-agent-scheduler.service --since "10 minutes ago" --no-pager
sudo journalctl -u wsittc-agent-scheduler.service -f
sudo journalctl -u wsittc-agent-scheduler.timer --no-pager
```

Wartungsereignisse:

```bash
sudo journalctl --since "24 hours ago" --no-pager | grep -i wartung
```

Tokenwerte dürfen nicht in Logs kopiert oder bei Supportanfragen veröffentlicht werden.

## Pfade

| Zweck | Pfad |
|---|---|
| Binary | `/usr/local/bin/wsittc-agent` |
| lokale Konfiguration | `/etc/wsittc-agent/config.toml` |
| Device-/Legacy-Token | `/etc/wsittc-agent/agent.token` (`0600`) |
| Status und stabile Device ID | `/var/lib/wsittc-agent/` |
| Managed Policy | `/var/lib/wsittc-agent/policy/` |
| Historie | `/var/lib/wsittc-agent/history/` |
| Outbox | `/var/lib/wsittc-agent/outbox/` |
| Quarantäne | `/var/lib/wsittc-agent/outbox/failed/` |
| systemd-Timer | `/etc/systemd/system/wsittc-agent-scheduler.timer` |
| systemd-Service | `/etc/systemd/system/wsittc-agent-scheduler.service` |

Policy-Zustand sollte über `sudo wsittc-agent --policy-status` statt durch manuelles Ändern der Dateien geprüft werden.
