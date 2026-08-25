# Nachrichten und Outbox

Der Agent arbeitet offlinefähig. Jede fällige Nachricht wird zunächst atomar unter `/var/lib/wsittc-agent/outbox/` gepuffert.

```bash
sudo wsittc-agent --outbox-status
sudo wsittc-agent --queue-inventory
sudo wsittc-agent --sync-now
```

Nachrichten anzeigen:

```bash
sudo find /var/lib/wsittc-agent/outbox -maxdepth 1 -type f -name '*.json' -printf '%f\n' | sort
```

Erst eine erfolgreiche HTTP-`2xx`-Antwort bestätigt eine Nachricht und erlaubt ihre Entfernung. Bei deaktiviertem Transport, Netzwerkfehler oder Serverstörung bleibt sie erhalten.

Dadurch gehen bei kurzfristigen Netzwerk- oder Serverausfällen keine bereits gepufferten Messungen verloren.

## Quarantäne

Ungültige Nachrichten werden nach `/var/lib/wsittc-agent/outbox/failed/` verschoben, damit sie gültige Nachrichten nicht blockieren:

```bash
sudo ls -lah /var/lib/wsittc-agent/outbox/failed/
```

Agent- und Enrollment-Token werden niemals in die Outbox geschrieben.

Bei Device-Token-Ingestion kann eine erfolgreiche Antwort zusätzlich Policy-Version und ETag ankündigen. Diese Metadaten ändern nichts an der `2xx`-Bestätigung der übertragenen Nachricht.
