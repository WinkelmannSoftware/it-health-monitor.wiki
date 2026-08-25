# Troubleshooting

## Grundprüfung

```bash
sudo wsittc-agent --doctor
sudo wsittc-agent --check-config
sudo wsittc-agent --schedule-status
sudo wsittc-agent --policy-status
sudo wsittc-agent --outbox-status
```

## Temperatur oder SMART fehlen

Virtuelle Maschinen und manche Hardware liefern keine hwmon-Temperatur oder kein SMART. Das ist nicht automatisch ein Fehler. Entscheidend sind die konkreten Doctor-Ausgaben und technischen Hinweise.

## Konfiguration enthält `[transport]` mehrfach

Eine TOML-Tabelle darf nur einmal vorhanden sein. Agent-Paketrevision v1.0.13.2 korrigiert den Installer, damit Installation oder Upgrade keinen zusätzlichen `[transport]`-Block erzeugen.

Vor einer manuellen Korrektur Sicherung anlegen und vorhandene Werte für Endpoint, `token_file`, Timeout und Batch-Größe erhalten. Danach prüfen:

```bash
sudo wsittc-agent --check-config
```

## Keine Managed Policy aktiv

- Ein individuelles Device Token ist erforderlich.
- Mit Legacy Token bleibt die lokale Konfiguration aktiv.
- Prüfe `--policy-status`, Transport und Outbox.
- Ohne jemals angewendete Policy ist `lokale config.toml` die erwartete Quelle.

## Nachrichten bleiben in der Outbox

```bash
sudo wsittc-agent --sync-now
sudo wsittc-agent --outbox-status
sudo journalctl -u wsittc-agent-scheduler.service --since '15 minutes ago' --no-pager
```

Bei HTTP-Fehlern, Timeout, TLS-, DNS-, Netzwerk- oder Authentifizierungsproblemen bleiben Nachrichten absichtlich erhalten.
