# Entwicklungsstatus und Roadmap

WS.ITTC wird in zwei Stufen entwickelt. Offene Funktionen sind ausdrücklich keine bereits verfügbaren Zusagen.

## 1. WS.ITTC Community MVP

Community ist als voll funktionsfähige Selfhosted-Installation für eine Organisation vorgesehen. Die erste Zielgröße liegt bei ungefähr 100 überwachten Systemen; die Architektur soll ohne grundlegenden Neubau deutlich darüber hinauswachsen können.

### Implementiert oder in finalem Test

- ✅ IT - Health - Monitor mit zentraler Geräteübersicht und Gerätehistorie
- ✅ serverseitige Health-Auswertung
- ✅ Linux-Agent mit offlinefähiger Outbox
- ✅ Device Enrollment und individuelle Device Tokens
- ✅ zentrale Monitoring Policy und Rolloutstatus
- ✅ zentrale Retention-Grundlage
- ✅ Capacity Calculator V2

### Für Community noch offen

- ⬜ einfache DB-basierte Benutzeranmeldung
- ⬜ Rollen `admin` und `viewer`
- ⬜ E-Mail-Benachrichtigungen
- ⬜ Agent Auto-Update
- 🟡 weitere Warnungs- und Administrationsoberflächen

Geplant sind die Tabellen:

- `users`: `id`, `username`, `password_hash`, `role`, `is_active`, `created_at`, `updated_at`, `last_login_at`
- `user_sessions`: `id`, `user_id`, `session_hash`, `created_at`, `expires_at`, `last_seen_at`, `revoked_at`

Passwörter sollen mit Argon2id oder einem gleichwertigen Verfahren gespeichert werden. Es wird kein unsicheres Standardkonto wie `admin/admin` geben.

Ein Administrator soll später Monitoring Policy, Retention, Enrollment, SMTP/Notifications, Agent Updates sowie Maintenance-/Diagnostic-Einstellungen ändern dürfen. Viewer bleiben read-only.

Benachrichtigungen sollen mindestens neue kritische Warnungen, optional Orange/Check sowie behobene Probleme per E-Mail melden. Deduplication verhindert wiederholte identische Nachrichten in jedem Messintervall. Empfänger, SMTP und eine Test-E-Mail gehören zum Community-Ziel. Quiet Hours, Eskalationen, Teams, Slack und Webhooks sind spätere Erweiterungen.

Agent Auto-Update ist von Policy Updates getrennt. Das Zielbild lautet:

```text
Release → Signatur/Checksums → Desired Version → kontrollierter Rollout
→ Download → Prüfung → Binary sichern → Installation → Health Check → Report
```

Bei Fehlern ist ein Rollback erforderlich. Auto-Update wird kein Remote-Shell-System und führt keine beliebigen Befehle aus.

## 2. WS.ITTC Enterprise Version

Enterprise baut später auf Community auf. Geplant sind:

- mehrere Organisationen beziehungsweise Mandanten
- Organizations, Memberships, Locations und Groups
- Policy-Vererbung: `Global → Organization → Site → Group → Device`
- erweitertes RBAC und Audit Log
- Enrollment, Retention und Notifications pro Organisation
- erweitertes Benutzermanagement
- später MFA und SSO

Diese Funktionen sind eine spätere Entwicklungsstufe und gehören nicht zum aktuellen Community-Implementierungsstand.
