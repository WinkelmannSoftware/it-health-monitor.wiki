# Normalbetrieb und Scheduler

## Zeitplan anzeigen

```bash
sudo wsittc-agent --schedule-status
```

Im Normalbetrieb wird erwartet:

```text
Messmodus: Normalbetrieb
Systemintervall: 5m0s
Datenträgerintervall: 2h0m0s
Wartungsstandard: System 1m0s | Datenträger 10m0s | Dauer 2h0m0s
```

## Scheduler-Timer prüfen

```bash
systemctl status wsittc-agent-scheduler.timer --no-pager
```

Erwartet:

```text
Loaded: loaded (...; enabled; ...)
Active: active (waiting)
```

## Alle WS.ITTC-Timer anzeigen

```bash
systemctl list-timers --all | grep wsittc
```

## Scheduler manuell ausführen

```bash
sudo wsittc-agent --run-scheduled
```

Der Agent prüft dabei, welche Messungen gemäß Zeitplan fällig sind.

## Timer neu starten

```bash
sudo systemctl restart wsittc-agent-scheduler.timer
```

## Timer stoppen

```bash
sudo systemctl stop wsittc-agent-scheduler.timer
```

## Timer starten

```bash
sudo systemctl start wsittc-agent-scheduler.timer
```

## Timer deaktivieren

```bash
sudo systemctl disable --now wsittc-agent-scheduler.timer
```

## Timer aktivieren

```bash
sudo systemctl enable --now wsittc-agent-scheduler.timer
```
