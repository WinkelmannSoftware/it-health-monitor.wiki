# Messwerte, Hardware und IDs

## Ausgaben

```bash
sudo wsittc-agent
sudo wsittc-agent --technical
sudo wsittc-agent --json | jq
sudo wsittc-agent --json-system | jq
sudo wsittc-agent --json-disk | jq
sudo wsittc-agent --json-inventory | jq
sudo wsittc-agent --identity
```

Im Normalbetrieb ist das Detaillevel `compact`, im Wartungsmodus `detailed`.

## Hardwaredaten

Je nach System erfasst der Agent Modelle, Seriennummern, Firmware, WWN, SMART-Rohstatus, Temperaturen, Power-On Hours, Power Cycles, ATA-Attribute und NVMe-Werte. Fehlende Sensoren sind zulässig: VMs liefern häufig keine hwmon-Temperatur und kein SMART.

`SMART PASSED/FAILED` darf als vom Laufwerk gelieferter Rohstatus übernommen werden. Der Agent leitet daraus keine eigene grüne, orange oder rote fachliche Bewertung ab.

## Stabile IDs

Device-, Agent-Instance-, Disk-, Netzwerk- und Dateisystem-IDs ermöglichen die Wiedererkennung. Die Device ID bleibt lokal und wird beim Enrollment mit dem individuellen Credential verknüpft.

Das Policy-Schema enthält eine Metrikauswahl. Dynamische Metric Selection ist in v1.0.13 jedoch noch nicht vollständig runtime-aktiv.
