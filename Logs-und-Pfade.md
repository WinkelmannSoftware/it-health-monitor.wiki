# Logs und wichtige Pfade

## Scheduler-Logs der letzten 10 Minuten

```bash
sudo journalctl -u wsittc-agent-scheduler.service --since "10 minutes ago" --no-pager
```

## Logs live verfolgen

```bash
sudo journalctl -u wsittc-agent-scheduler.service -f
```

## Timer-Journal

```bash
sudo journalctl -u wsittc-agent-scheduler.timer --no-pager
```

## Wartungsereignisse

```bash
sudo journalctl --since "24 hours ago" --no-pager | grep -i wartung
```

## Wichtige Pfade

| Zweck | Pfad |
|---|---|
| Binary | `/usr/local/bin/wsittc-agent` |
| Konfiguration | `/etc/wsittc-agent/config.toml` |
| Agent-Token | `/etc/wsittc-agent/agent.token` |
| Status | `/var/lib/wsittc-agent/` |
| Historie | `/var/lib/wsittc-agent/history/` |
| Outbox | `/var/lib/wsittc-agent/outbox/` |
| Quarantäne | `/var/lib/wsittc-agent/outbox/failed/` |
| systemd-Timer | `/etc/systemd/system/wsittc-agent-scheduler.timer` |
| systemd-Service | `/etc/systemd/system/wsittc-agent-scheduler.service` |
