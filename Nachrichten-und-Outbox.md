# Nachrichten und Outbox

Die Outbox ist die lokale Warteschlange für noch nicht bestätigte WS.ITTC-Nachrichten.

Standardpfad:

```text
/var/lib/wsittc-agent/outbox/
```

## Outbox-Status

```bash
sudo wsittc-agent --outbox-status
```

## Nachrichten auflisten

```bash
sudo find /var/lib/wsittc-agent/outbox -maxdepth 1 -type f -name '*.json' -printf '%f\n' | sort
```

## Neueste Nachricht anzeigen

```bash
latest="$(sudo find /var/lib/wsittc-agent/outbox -maxdepth 1 -type f -name '*.json' | sort | tail -n 1)" && sudo jq . "$latest"
```

## Kerndaten der neuesten Nachricht

```bash
latest="$(sudo find /var/lib/wsittc-agent/outbox -maxdepth 1 -type f -name '*.json' | sort | tail -n 1)" && sudo jq '{message_type, collected_at, mode, detail_level, message_id}' "$latest"
```

## Inventar manuell puffern

```bash
sudo wsittc-agent --queue-inventory
```

## Outbox synchronisieren

```bash
sudo wsittc-agent --sync-now
```

Bei deaktiviertem oder fehlgeschlagenem Transport bleiben Nachrichten lokal erhalten. Erfolgreich bestätigte Nachrichten dürfen erst nach HTTP `2xx` entfernt werden.

## Quarantäne beschädigter Nachrichten

Pfad:

```text
/var/lib/wsittc-agent/outbox/failed/
```

Anzeigen:

```bash
sudo ls -lah /var/lib/wsittc-agent/outbox/failed/
```

Beschädigte Nachrichten sollen gültige Outbox-Nachrichten nicht blockieren.
