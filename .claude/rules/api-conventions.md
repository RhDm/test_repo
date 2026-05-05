# API Conventions

## URL Structure

- All routes: `/api/v1/<resource>`
- Collections: plural nouns — `/api/v1/slides`, `/api/v1/cases`
- Single resource: `/api/v1/slides/{slide_id}`
- Sub-resources: `/api/v1/cases/{case_id}/slides`
- Actions that aren't CRUD: POST to a verb path — `/api/v1/slides/{slide_id}/process`

## HTTP Methods

| Method | Semantics |
|--------|-----------|
| `GET` | Read — never mutates state |
| `POST` | Create new resource |
| `PATCH` | Partial update (only supplied fields) |
| `PUT` | Full replace (rare — prefer PATCH) |
| `DELETE` | Delete resource |

## Status Codes

| Code | When |
|------|------|
| `200` | Successful GET, PATCH, DELETE |
| `201` | Successful POST (new resource created) |
| `204` | Successful DELETE with no body |
| `400` | Validation error (malformed input) |
| `401` | Missing or invalid authentication |
| `403` | Authenticated but not authorized |
| `404` | Resource not found |
| `409` | Conflict (e.g. duplicate unique field) |
| `422` | Unprocessable entity (FastAPI validation) |
| `500` | Unhandled server error |

## Pagination

All list endpoints support cursor-based pagination:
```json
GET /api/v1/slides?limit=20&cursor=<opaque_cursor>

{
  "items": [...],
  "next_cursor": "<opaque_cursor_or_null>",
  "total": 142
}
```

## Error Response Shape

```json
{
  "detail": "Human-readable message",
  "code": "MACHINE_READABLE_CODE",
  "field": "field_name"   // optional, for validation errors
}
```

- `detail` is safe to show users; never put stack traces or internal paths here
- `code` values are uppercase snake case: `SLIDE_NOT_FOUND`, `INSUFFICIENT_PERMISSIONS`

## Authentication

- `Authorization: Bearer <access_token>` header on all protected routes
- Access tokens expire in 15 minutes; refresh tokens in 7 days
- Refresh endpoint: `POST /api/v1/auth/refresh`

## Naming Conventions

- JSON keys: `snake_case`
- IDs: UUID v4, returned as strings
- Timestamps: ISO 8601 UTC — `"2024-03-15T10:30:00Z"`
- Enums: lowercase strings — `"status": "processing"`
