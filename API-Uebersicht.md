# API-Übersicht

Die folgenden Endpunkte sind im aktuellen Serverrouter vorhanden.

## Betrieb und Geräte

```text
GET /health
GET /api/health
GET /api/v1/devices
GET /api/v1/devices/{device_id}
GET /api/v1/devices/{device_id}/health/current
GET /api/v1/devices/{device_id}/health/history
GET /api/v1/dashboard/summary
GET /api/v1/dashboard/systems
```

## Agent und Enrollment

```text
POST /api/v1/agent/messages
POST /api/v1/enrollment
GET  /api/v1/agent/policy
POST /api/v1/agent/policy/report
```

Bei erfolgreicher Device-Token-Ingestion kann der Server folgende Policy-Hinweise zurückgeben:

```text
X-WSITTC-Desired-Policy-Version
X-WSITTC-Policy-ETag
```

Legacy-Agenten erhalten diese Hinweise nicht.

## Einstellungen

```text
GET  /api/v1/settings/monitoring-policy
GET  /api/v1/settings/monitoring-policy/rollout
GET  /api/v1/settings/retention
GET  /api/v1/settings/capacity-baseline
POST /api/v1/settings/capacity-estimate
```

Die API befindet sich in aktiver Entwicklung. Diese Übersicht beschreibt nur nachweislich im Router vorhandene Endpunkte und keine geplanten Verwaltungs-APIs.
