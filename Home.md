# WS.ITTC | IT Health Monitor – Linux Agent

Der IT Health Monitor ist ein Bestandteil des entstehenden **WS.ITTC – IT Team Cockpit**. Dieses Wiki dokumentiert ausschließlich Installation, Konfiguration und Betrieb des Linux Agents `wsittc-agent`.

Der Agent erfasst technische Rohdaten, führt eine lokale Historie, puffert Nachrichten offlinefähig und überträgt sie optional an WS.ITTC. Eine fachliche Grün-/Orange-/Rot-Bewertung findet nicht im Agenten statt.

## Aktueller Stand

- Interne Programmversion: **1.0.13**
- Basis: v1.0.12.1
- Paketrevision: `wsittc-linux-agent-v1.0.13.2.zip`
- Projektordner im Archiv: `wsittc-linux-agent-v1.0.13`
- Plattformen: Debian, Ubuntu und Linux Mint auf AMD64 und ARM64

Agent v1.0.13 ergänzt insbesondere Device-Token-Unterstützung, den Managed Policy Client, Policy-Hash-Prüfung, ETag/`If-None-Match`, persistenten Policy State, Effective Config, `--policy-status`, einen erweiterten Doctor und den Installer-Bugfix gegen doppelte `[transport]`-Tabellen.

> Hinweis: v1.0.13 befindet sich im finalen Release-Test auf dem Feature-Branch. Das aktuell veröffentlichte GitHub-Release bleibt v1.0.12.1, bis v1.0.13 gemergt, getaggt und veröffentlicht wurde.

## Wichtige Kommandos

```bash
sudo wsittc-agent --doctor
sudo wsittc-agent --check-config
sudo wsittc-agent --policy-status
sudo wsittc-agent --schedule-status
sudo wsittc-agent --outbox-status
```

## Wichtige Pfade

```text
/etc/wsittc-agent/config.toml
/etc/wsittc-agent/agent.token
/var/lib/wsittc-agent/history/
/var/lib/wsittc-agent/outbox/
/var/lib/wsittc-agent/policy/
```

Nutze die Sidebar für Installation, Betrieb, Messwerte, Enrollment, Managed Policy, Transport, Sicherheit und Fehlersuche.
