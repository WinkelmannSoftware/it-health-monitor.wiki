# Normalbetrieb und Scheduler

## Zeitplan

```bash
sudo wsittc-agent --schedule-status
```

Aktuelle Standardwerte:

```text
Systemintervall: 5m0s
Datenträgerintervall: 2h0m0s
Wartungsstandard: System 1m0s | Datenträger 10m0s | Dauer 2h0m0s
```

Mit Managed Policy v1.0.13 kann zusätzlich erscheinen:

```text
Konfigurationsquelle: WS.ITTC Policy v1
```

Ohne gültige Managed Policy bleibt die lokale `config.toml` wirksam.

`--schedule-status` zeigt damit nicht nur die Intervalle, sondern auch, ob lokale Konfiguration oder `WS.ITTC Policy vN` die wirksame Quelle ist.

## Scheduler prüfen

```bash
systemctl status wsittc-agent-scheduler.timer --no-pager
systemctl list-timers --all | grep wsittc
sudo wsittc-agent --run-scheduled
```

Der erwartete Timerzustand ist `active (waiting)` mit einem nächsten Trigger. Der minütliche Scheduler entscheidet intern, welche System-, Datenträger- oder Wartungsmessung fällig ist.

## Verwaltung

```bash
sudo systemctl restart wsittc-agent-scheduler.timer
sudo systemctl stop wsittc-agent-scheduler.timer
sudo systemctl start wsittc-agent-scheduler.timer
sudo systemctl disable --now wsittc-agent-scheduler.timer
sudo systemctl enable --now wsittc-agent-scheduler.timer
```
