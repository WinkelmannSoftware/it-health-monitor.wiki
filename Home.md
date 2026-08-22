# WS.ITTC | IT ‐ Health ‐ Monitor
Willkommen im GitHub-Wiki des **WS.ITTC | IT - Health - Monitor**.

**Aktuelle Linux-Agent-Version:** `v1.0.12.1`  
**Binary:** `wsittc-agent`  
**Repository:** `WinkelmannSoftware/it-health-monitor`  
**MVP-Zielsysteme:** Debian, Ubuntu und Linux Mint auf `amd64` und `arm64`

> **Grundprinzip:** Der Linux-Agent sammelt Rohdaten, speichert Historie, puffert Nachrichten und überträgt sie optional an WS.ITTC. Fachliche Ampeln, Grenzwerte und Handlungsempfehlungen werden zentral in WS.ITTC ausgewertet.

> **Hinweis:** Die Installation ist nur der IT Health Monitor, das WS.ITTC wird noch entwickelt. Der Produktname ist WS.ITTC | IT + Heath + Monitor. Das Produkt ist ein MVP Minimum Viable Product. Es wird in unserer lokalen Umgebung für Debian 12 und 13 sowie Ubuntu ab der Version 12.04 LTS getestet.

## Schnellstart

### Benötigte Programme

Für den WS.ITTC | IT - Health - Monitor Linux Agent werden folgende Programme benötigt:

- `smartmontools` → `smartctl` für SMART-, HDD-, SSD- und NVMe-Daten
- `nvme-cli` → `nvme` für zusätzliche NVMe-Diagnose
- `pciutils` → `lspci` für PCI- und Hardwareinformationen
- `dmidecode` → BIOS-, Mainboard- und RAM-Informationen
- `util-linux` → `lsblk` für Datenträger und Blockgeräte
- `lm-sensors` → `sensors` für Temperaturdiagnose
- `jq` → lesbare JSON-Ausgaben
- `curl` → Download von GitHub
- `unzip` → Entpacken des Releases
- `ca-certificates` → sichere HTTPS-Verbindungen

Zusätzlich werden die Linux-Basiswerkzeuge `systemctl`, `journalctl`, `sha256sum`, `find` und `awk` benötigt.

### Benötigte Programme installieren

```bash
sudo apt update && sudo apt install -y ca-certificates curl unzip jq smartmontools nvme-cli pciutils dmidecode util-linux lm-sensors
```
### Installation vom WS.ITTC | IT - Health - Monitor

```bash
curl -fsSL https://raw.githubusercontent.com/WinkelmannSoftware/it-health-monitor/main/install-from-github.sh -o /tmp/install-it-health-monitor.sh && sudo bash /tmp/install-it-health-monitor.sh
```

### Version prüfen

```bash
sudo wsittc-agent --version
```

Erwartet:

```text
WS.ITTC | IT - Health - Monitor v1.0.12.1
```

### Betriebsprüfung

```bash
sudo wsittc-agent --doctor
```

### Zeitplan prüfen

```bash
sudo wsittc-agent --schedule-status
```

### Wartungsmodus für 2 Minuten

```bash
sudo wsittc-agent --maintenance 2m
```

### Deinstallation

```bash
curl -fsSL https://raw.githubusercontent.com/WinkelmannSoftware/it-health-monitor/main/uninstall.sh -o /tmp/uninstall-it-health-monitor.sh && sudo bash /tmp/uninstall-it-health-monitor.sh
```

## Wiki-Inhalt

Nutze die Navigation in der Sidebar für Installation, Betrieb, Wartungsmodus, Messwerte, Outbox, Historie, Logs, Konfiguration und die vollständige Befehlsreferenz.

---

**Merksatz:** Der Agent misst. WS.ITTC bewertet.
