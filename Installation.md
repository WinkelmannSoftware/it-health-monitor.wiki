# Installation

## Veröffentlichtes Release

Das GitHub-Release `v1.0.12.1` ist weiterhin die öffentlich freigegebene Version. Installation aus `main`:

```bash
curl -fsSL https://raw.githubusercontent.com/WinkelmannSoftware/it-health-monitor/main/install-from-github.sh \
  -o /tmp/install-it-health-monitor.sh
sudo bash /tmp/install-it-health-monitor.sh
```

Der GitHub-Installer ermittelt das Release, lädt ZIP und SHA256-Datei, prüft die Integrität, entpackt das Paket und führt `install.sh` aus.

## Entwicklungskandidat v1.0.13

Agent v1.0.13 befindet sich im finalen Release-Test auf `feature/agent-policy-client-v1.0.13`. Es existiert noch kein entsprechendes GitHub-Release; deshalb darf der normale `main`-Installer nicht als v1.0.13-Installation beschrieben werden.

Aktueller geprüfter Paketkandidat:

| Artefakt | SHA256 |
|---|---|
| `wsittc-linux-agent-v1.0.13.2.zip` | `22d94d3e264c5660e92f822f0e82af0a1768f0173888b20f0580d64dd2a733c7` |
| Linux AMD64 | `712db64d78a9619dfd9ce560450b447dea94cc9d1765aa3416f651c3b10cfb34` |
| Linux ARM64 | `4372b6cc59caf1bd60d2424a4cd55c83aef35e8f798db32f7b1475604eaed56d` |

Die Paketkonvention lautet `wsittc-linux-agent-v1.0.13.1.zip` beziehungsweise `wsittc-linux-agent-v1.0.13.2.zip`. Paketrevisionen ändern nicht die interne Programmversion. Das Archiv `.2` enthält den Projektordner `wsittc-linux-agent-v1.0.13`.

## Zielplattformen und Werkzeuge

Validierte MVP-Familien sind Debian, Ubuntu und Linux Mint auf `amd64` und `arm64`.

```bash
sudo apt update
sudo apt install -y ca-certificates curl unzip jq smartmontools nvme-cli \
  pciutils dmidecode util-linux lm-sensors
```

Der Agent nutzt außerdem Linux-Basiswerkzeuge wie `systemctl`, `journalctl`, `sha256sum`, `find` und `awk`.

## Installation prüfen

```bash
sudo wsittc-agent --version
sudo wsittc-agent --doctor
sudo wsittc-agent --check-config
sudo wsittc-agent --schedule-status
systemctl status wsittc-agent-scheduler.timer --no-pager
```

Eine vorhandene Konfiguration und Token-Datei werden bei Upgrades nicht überschrieben. Paketrevision v1.0.13.2 korrigiert außerdem die Behandlung der `[transport]`-Tabelle bei Installation und Upgrade.
