# Health und Freshness

Die Gesundheitsbewertung findet serverseitig statt. Mögliche Zustände sind `green`, `orange`, `red` und `unknown`.

## Aktuelle Standardgrenzen

| Messwert | Green | Orange | Red |
|---|---:|---:|---:|
| RAM | `< 80 %` | `80–<95 %` | `>= 95 %` |
| Filesystem | `< 80 %` | `80–<90 %` | `>= 90 %` |
| CPU | unter Grenzwert | `>= 90 %` in 3 Messungen | `>= 98 %` in 3 Messungen |
| Temperatur | `< 80 °C` | `80–<90 °C` | `>= 90 °C` |

Fehlende Temperatur- oder SMART-Werte ergeben `unknown`, nicht automatisch einen Fehler. Das ist insbesondere bei virtuellen Maschinen normal.

Der Overall-Health ist der schlechteste bewertbare Zustand. `red` hat Vorrang vor `orange`, `orange` vor `green`; ausschließlich unbekannte Werte ergeben `unknown`.

## Freshness

Freshness beschreibt das Alter der Daten getrennt vom Health-Zustand:

| Alter | Freshness |
|---|---|
| bis einschließlich 15 Minuten | `fresh` |
| über 15 bis einschließlich 30 Minuten | `stale` |
| über 30 Minuten oder kein Zeitstempel | keine aktuellen Daten |

Ein vorhandener roter Health-Zustand bleibt rot und darf durch fehlende Aktualität nicht versteckt werden.
