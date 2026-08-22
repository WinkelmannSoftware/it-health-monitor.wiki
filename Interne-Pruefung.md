# Interne Prüfung / MVP-Abnahme

Diese Seite ist als **wiederverwendbare interne Prüfschablone** gedacht. Konkrete Hostnamen, Tester-Namen oder interne Systemdaten sollten nicht in das öffentliche Wiki übernommen werden.

## Prüfprotokoll

| Feld | Eintrag |
|---|---|
| Prüfer | |
| Datum | |
| Hostname | |
| Betriebssystem | |
| Kernel | |
| Architektur | |
| Testversion | `v1.0.12.1` |
| Ergebnis | ☐ bestanden ☐ mit Hinweis ☐ nicht bestanden |

## Kernprüfung

- [ ] Basiswerkzeuge installiert/geprüft
- [ ] GitHub-Installation erfolgreich
- [ ] SHA256-Prüfung erfolgreich
- [ ] Branding korrekt
- [ ] Version korrekt
- [ ] Doctor ohne Fehler
- [ ] Konfiguration gültig
- [ ] Normalbetrieb 5m / 120m
- [ ] systemd-Timer aktiv
- [ ] Systemdaten vorhanden
- [ ] Datenträger-/SMART-/NVMe-Daten vorhanden
- [ ] stabile IDs vorhanden
- [ ] Wartung 2m getestet
- [ ] Wartung `default` getestet
- [ ] Wartung 24h aktivierbar
- [ ] automatisches Wartungsende funktioniert
- [ ] manuelles Wartungsende funktioniert
- [ ] Outbox funktioniert
- [ ] Offline-Pufferung funktioniert
- [ ] beschädigte Outbox-Nachrichten werden quarantänisiert
- [ ] Historie funktioniert
- [ ] Scheduler läuft bei Transportfehler weiter
- [ ] Deinstallation funktioniert
- [ ] Betriebsdaten bleiben bei normaler Deinstallation erhalten
- [ ] Wiederinstallation funktioniert
- [ ] keine lokale fachliche Ampel-/Grenzwertbewertung

## Ergebnis

- [ ] **BESTANDEN**
- [ ] **BESTANDEN MIT HINWEISEN**
- [ ] **NICHT BESTANDEN**

### Festgestellte Fehler

```text

```

### Hinweise / Verbesserungen

```text

```

### Freigabe

| Feld | Eintrag |
|---|---|
| Freigegeben durch | |
| Datum | |
| Version | `v1.0.12.1` |
| Zielsystem | |
| Bemerkung | |
