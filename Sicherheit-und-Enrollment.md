# Device Enrollment und Sicherheit

Device Enrollment registriert einen Agenten bei WS.ITTC und ersetzt schrittweise gemeinsam verwendete Legacy Tokens durch individuelle Geräte-Credentials.

## Tokenarten

- Enrollment Token: `enr_EXAMPLE`
- Device Token: `devtok_EXAMPLE`

Das Enrollment Token dient nur zur Registrierung. Nach erfolgreichem Enrollment erhält das Gerät ein individuelles Device Token. Dieses authentifiziert genau diesen Agenten bei späteren Übertragungen und Policy-Abfragen.

## Token-Datei

```text
/etc/wsittc-agent/agent.token
```

Erforderliche Dateirechte:

```bash
sudo chmod 0600 /etc/wsittc-agent/agent.token
```

Prüfen, ohne den Inhalt auszugeben:

```bash
sudo stat -c '%a %U:%G %n' /etc/wsittc-agent/agent.token
```

Token dürfen nicht in `config.toml`, Shell-Historie, Logs, Screenshots oder Supportausgaben kopiert werden. Dieses Wiki verwendet ausschließlich Platzhalter.

## Legacy-Kompatibilität

Bestehende Legacy-Geräte können vorübergehend weiterarbeiten. Die Migration kann Gerät für Gerät erfolgen. Legacy Tokens ermöglichen keine Managed Policy; langfristiges Ziel sind individuelle Device Tokens.

## Transportabsicherung

Für externe WS.ITTC-Endpunkte ist HTTPS erforderlich. Unverschlüsseltes HTTP ist nur für localhost-Entwicklung zulässig. Weitere Details stehen unter [Transport und HTTPS](Transport-und-HTTPS).
