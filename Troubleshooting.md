# Troubleshooting

## Doctor zuerst ausführen

```bash
sudo wsittc-agent --doctor
```

Fehlende hwmon-Temperaturkanäle oder fehlendes SMART in einer VM sind nicht automatisch Fehler. Der Doctor darf dies als Information melden.

## Konfiguration prüfen

```bash
sudo wsittc-agent --check-config
```

Eine TOML-Datei darf jede Tabelle nur einmal enthalten. Bei v1.0.13 wurde ein Installerpfad korrigiert, der unter bestimmten Umständen einen zweiten `[transport]`-Block ergänzen konnte. Ursache waren eine zu strikte textbasierte Erkennung und eine unnötige zusätzliche Prüfung bei Neuinstallationen.

Der Fix verwendet `scripts/ensure-transport-config.sh`. Tests decken Neuinstallation, Upgrade, wiederholtes Upgrade, bestehende Werte, Inline-Kommentare und CRLF ab.

Der alte Installer ergänzte ausschließlich deaktivierte Standardwerte. Ein praktisch beobachteter zweiter aktivierter Block lässt sich daher nicht diesem Append-Inhalt zuordnen und entstand vermutlich in einem anderen oder manuellen Konfigurationsschritt.

## Policy prüfen

```bash
sudo wsittc-agent --policy-status
sudo wsittc-agent --schedule-status
```

Ohne jemals aktivierte Managed Policy ist die lokale `config.toml` die erwartete Quelle. Legacy Tokens erhalten keine Policy-Hinweise.

## Outbox prüfen

```bash
sudo wsittc-agent --outbox-status
sudo wsittc-agent --sync-now
```

Bei Netzwerk- oder Serverfehlern bleiben Nachrichten erhalten. Dateien unter `outbox/failed/` sind quarantänisierte ungültige Nachrichten und sollten technisch geprüft werden.
