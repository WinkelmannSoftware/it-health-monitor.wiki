# Unterstützte Linux-Systeme

Der Installer ist für Debian-/APT-basierte Systeme ausgelegt. Praktisch vorgesehene Zielsysteme sind:

- Debian
- Ubuntu
- Linux Mint
- AMD64/x86-64
- ARM64/AArch64

Agent v1.0.13 wurde unter anderem erfolgreich auf Debian GNU/Linux 13 getestet.

Andere Linux-Distributionen können technisch funktionieren, sind aber keine validierten MVP-Zielplattformen. Der Installer weist bei einer nicht erkannten Plattform darauf hin.

## Benötigte Werkzeuge

```bash
sudo apt update
sudo apt install -y ca-certificates curl unzip jq smartmontools nvme-cli \
  pciutils dmidecode util-linux lm-sensors
```

Je nach Hardware können einzelne Quellen fehlen. Virtuelle Maschinen liefern häufig keine hwmon-Temperatur und kein SMART; das ist nicht automatisch ein Agentfehler.
