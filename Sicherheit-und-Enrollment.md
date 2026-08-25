# Sicherheit und Enrollment

## Tokenarten

Die gemeinsame Legacy-Authentifizierung wird schrittweise durch individuelle Credentials ersetzt.

- Enrollment Token: `enr_EXAMPLE`
- Device Token: `devtok_EXAMPLE`

Token werden serverseitig nicht im Klartext gespeichert. Gespeichert werden SHA-256-Hashes und ein ungefährlicher Prefix zur Zuordnung.

Enrollment Tokens können Ablaufzeit, maximale Verwendungen, Widerruf, Beschreibung, Usage Counter und letzte Verwendung besitzen.

Device Credentials sind an ein Gerät gebunden, einzeln widerrufbar und enthalten Prefix, Erstellungszeit, `last_used` und optional Beschreibung. Mehrere Credentials pro Gerät sind möglich.

## Enrollment

```text
POST /api/v1/enrollment
```

Nach gültigem Enrollment erhält das Gerät ein individuelles Device Credential. Der Agent speichert es unter:

```text
/etc/wsittc-agent/agent.token
```

Die Datei muss Modus `0600` besitzen. Token gehören weder in Konfiguration, Logs, Outbox noch Dokumentationsbeispiele.

## Legacy-Kompatibilität

Der Server kann Legacy-Authentifizierung vorübergehend aktivieren:

```text
WSITTC_LEGACY_AGENT_TOKEN_ENABLED=true
```

Bestehende Geräte funktionieren weiter und können einzeln migriert werden. Es gibt keine erzwungene gleichzeitige Migration. Langfristiges Ziel sind individuelle Device Tokens. Nur Device-Token-Geräte erhalten Managed-Policy-Hinweise.

## Transport

Externe unverschlüsselte HTTP-Endpunkte werden abgelehnt. Für externe Server ist HTTPS erforderlich. HTTP ist ausschließlich für localhost-Entwicklung erlaubt, zum Beispiel:

```text
http://127.0.0.1:8080/api/v1/agent/messages
```

Dies ist keine Empfehlung für produktive Remote-Installationen.

## Geplanter Installationsablauf

Ein späteres Zielbild ist:

```bash
curl https://example.invalid/installer | sudo bash -s -- \
  --server https://wsittc.example \
  --enrollment-token enr_EXAMPLE
```

Dieser Einzeiler wird aktuell noch nicht vollständig unterstützt. Künftig soll der Installer Paket und Signatur beziehungsweise Prüfsumme prüfen, installieren, systemd konfigurieren, eine stabile Device ID verwenden, Enrollment durchführen, das Device Token mit `0600` speichern und anschließend Scheduler sowie initiale Übertragung starten.
