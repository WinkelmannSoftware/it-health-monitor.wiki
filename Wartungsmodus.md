# Wartungsmodus

Der Wartungsmodus erhöht die Messdichte und das Detaillevel.

## Standardwerte im Wartungsmodus

- System: jede Minute
- Datenträger: alle 10 Minuten
- Detaillevel: `detailed`
- Standarddauer: 2 Stunden

## Wartungsmodus für 2 Minuten

```bash
sudo wsittc-agent --maintenance 2m
```

Status prüfen:

```bash
sudo wsittc-agent --schedule-status
```

Detaillierte Systemmessung:

```bash
sudo wsittc-agent --json-system | jq
```

> Ein 2-Minuten-Test garantiert keine automatisch fällige Datenträgermessung, weil das Wartungsintervall für Datenträger 10 Minuten beträgt.

Datenträger bei Bedarf manuell prüfen:

```bash
sudo wsittc-agent --json-disk | jq
```

## Standarddauer

```bash
sudo wsittc-agent --maintenance default
```

Aktuell entspricht `default` zwei Stunden.

## 24 Stunden

```bash
sudo wsittc-agent --maintenance 24h
```

## Wartungsmodus manuell beenden

```bash
sudo wsittc-agent --maintenance-off
```

Danach prüfen:

```bash
sudo wsittc-agent --schedule-status
```

Soll: `Normalbetrieb`.
