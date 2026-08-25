# Transport und HTTPS

Der Transport überträgt bereits gepufferte Agent-Nachrichten an den konfigurierten WS.ITTC-Endpunkt.

```toml
[transport]
enabled = true
endpoint = "https://wsittc.example/api/v1/agent/messages"
token_file = "/etc/wsittc-agent/agent.token"
timeout = "15s"
batch_size = 20
```

## TLS-Regeln

- Externe Server müssen HTTPS verwenden.
- Unverschlüsseltes externes HTTP wird abgelehnt.
- HTTP ist ausschließlich für localhost-Entwicklung erlaubt, beispielsweise `http://127.0.0.1:8080/api/v1/agent/messages`.

Die localhost-Ausnahme ist keine Empfehlung für produktive Remote-Installationen.

## Übertragung testen

```bash
sudo wsittc-agent --check-config
sudo wsittc-agent --sync-now
sudo wsittc-agent --outbox-status
```

Nur eine HTTP-`2xx`-Antwort bestätigt eine Nachricht. Bei Timeout, TLS-, Netzwerk-, Authentifizierungs- oder Serverfehler bleibt sie in der Outbox.

Das Token wird aus der separaten Datei mit Modus `0600` gelesen und nicht in Nachrichten oder Outbox-Dateien geschrieben.
