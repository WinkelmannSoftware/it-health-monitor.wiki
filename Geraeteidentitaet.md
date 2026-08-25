# Geräteidentität

Der Agent erzeugt stabile Identifikatoren, damit dasselbe Gerät und dieselbe Hardware über mehrere Messungen hinweg wiedererkannt werden können.

```bash
sudo wsittc-agent --identity
```

## Identitätsquellen

- Gerät: bevorzugt DMI Product UUID, danach Machine-ID
- Datenträger: primär Seriennummer und Modell; WWN als Zusatz/Fallback
- Netzwerkinterface: primär MAC-Adresse
- Dateisystem: primär UUID
- CPU-, RAM- und GPU-Inventarobjekte: dokumentierte `id_source`

Die stabile Device ID liegt im Agent-Statusverzeichnis und darf bei Updates nicht unnötig ersetzt werden.

Beim Enrollment wird die vorhandene Geräteidentität mit einem individuellen Device Token verknüpft. Das Token ist ein Credential und nicht selbst die Geräte-ID.
