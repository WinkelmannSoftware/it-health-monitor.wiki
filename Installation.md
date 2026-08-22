# Installation

## Installation direkt von GitHub

Den folgenden Befehl als **eine Zeile** ausführen:

```bash
curl -fsSL https://raw.githubusercontent.com/WinkelmannSoftware/it-health-monitor/main/install-from-github.sh -o /tmp/install-it-health-monitor.sh && sudo bash /tmp/install-it-health-monitor.sh
```

Der Installer:

1. prüft bzw. installiert die Basiswerkzeuge,
2. ermittelt die freigegebene Version,
3. lädt das Release-ZIP,
4. lädt die SHA256-Prüfsumme,
5. prüft die Paketintegrität,
6. entpackt das Release,
7. führt `install.sh` aus,
8. aktiviert den systemd-Scheduler,
9. übernimmt eine vorhandene Konfiguration,
10. puffert das Inventar in der Outbox.

## Benötigte Basiswerkzeuge

| Paket | Werkzeug | Zweck |
|---|---|---|
| `smartmontools` | `smartctl` | SMART, HDD, SATA-SSD, NVMe-Rohdaten |
| `nvme-cli` | `nvme` | zusätzliche NVMe-Diagnose und Rohdaten |
| `pciutils` | `lspci` | PCI-Geräte, GPU, Hardwareerkennung |
| `dmidecode` | `dmidecode` | BIOS, Mainboard, RAM/DIMM |
| `util-linux` | `lsblk` | Datenträger und Blockgeräte |
| `lm-sensors` | `sensors` | Temperaturdiagnose |
| `jq` | `jq` | JSON-Ausgaben lesbar darstellen |
| `curl` | `curl` | GitHub-Download |
| `unzip` | `unzip` | Release entpacken |
| `ca-certificates` | – | HTTPS-Verbindungen |

Zusätzlich werden `systemctl`, `journalctl`, `sha256sum`, `find` und `awk` benötigt.

### Basiswerkzeuge manuell installieren

```bash
sudo apt update && sudo apt install -y ca-certificates curl unzip jq smartmontools nvme-cli pciutils dmidecode util-linux lm-sensors
```

## Installation prüfen

```bash
sudo wsittc-agent --version
sudo wsittc-agent --doctor
sudo wsittc-agent --check-config
sudo wsittc-agent --schedule-status
systemctl status wsittc-agent-scheduler.timer --no-pager
```

Erwartete Versionsausgabe:

```text
WS.ITTC | IT - Health - Monitor v1.0.12.1
```
