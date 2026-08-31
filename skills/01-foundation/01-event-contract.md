# Canonical Event Contract

Minimum envelope:
```json
{
  "event_name": "subscription_started",
  "event_id": "uuid",
  "occurred_at": "ISO-8601",
  "product_id": "jobs",
  "user_id": "stable-user-id",
  "session_id": "session-id",
  "source": "web|server|app",
  "properties": {}
}
```

Required principles: stable names, explicit source, idempotent financial events, no raw secrets, no sensitive payloads to ad platforms.
