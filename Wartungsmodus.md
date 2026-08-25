# Wartungsmodus

Der Wartungsmodus erhöht Messdichte und Detaillevel zeitlich begrenzt.

Aktuelle Standardwerte:

- System: 1 Minute
- Datenträger: 10 Minuten
- Detaillevel: `detailed`
- Standard-/Maximaldauer aus Policy: 2 Stunden

## Aktivieren und prüfen

```bash
sudo wsittc-agent --maintenance 2m
sudo wsittc-agent --schedule-status
sudo wsittc-agent --json-system | jq
```

Ein zweiminütiger Test garantiert keine Datenträgermessung, weil deren Wartungsintervall zehn Minuten beträgt. Manuell prüfen:

```bash
sudo wsittc-agent --json-disk | jq
```

Standarddauer und Ende:

```bash
sudo wsittc-agent --maintenance default
sudo wsittc-agent --maintenance-off
```

Managed Policy v1 kann Intervalle und maximale Dauer vorgeben. Der separate Diagnostic Mode ist im Schema vorbereitet, aber noch kein vollständig runtime-aktiver neuer Telemetriepfad.

Die aktuell wirksamen Wartungswerte zeigt jederzeit:

```bash
sudo wsittc-agent --schedule-status
```
