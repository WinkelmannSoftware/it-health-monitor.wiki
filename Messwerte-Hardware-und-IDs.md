# Messwerte, Hardware und IDs

## Menschenlesbare Ausgabe

```bash
sudo wsittc-agent
```

## Technische Zusatzdetails

```bash
sudo wsittc-agent --technical
```

## Vollständiger WS.ITTC-Snapshot als JSON

```bash
sudo wsittc-agent --json | jq
```

## Systemmessung

```bash
sudo wsittc-agent --json-system | jq
```

Im Normalbetrieb ist das Detaillevel `compact`, im Wartungsmodus `detailed`.

## Datenträger-, SMART- und NVMe-Daten

```bash
sudo wsittc-agent --json-disk | jq
```

Je nach Laufwerk werden unter anderem erfasst:

- Modell
- Seriennummer
- Firmware
- WWN, soweit vorhanden
- SMART-Zustand
- Temperatur
- Power-On Hours
- Power Cycles
- ATA-SMART-Rohattribute
- NVMe Percentage Used
- NVMe Available Spare
- NVMe Available Spare Threshold
- Host Read Commands
- Host Write Commands
- Controller Busy Time
- NVMe-Temperatursensoren

`SMART PASSED/FAILED` darf als vom Laufwerk gelieferter Rohstatus übernommen werden. Eine eigene Grün/Orange/Rot-Bewertung findet im Agenten nicht statt.

## Hardware-Inventar

```bash
sudo wsittc-agent --json-inventory | jq
```

## Stabile IDs

```bash
sudo wsittc-agent --identity
```

Dazu gehören je nach Hardware:

- Device-ID
- Agent-Instance-ID
- Disk-IDs
- Netzwerk-IDs
- Dateisystem-IDs

Die IDs dienen zur Wiedererkennung derselben Hardware über mehrere Messungen hinweg.
