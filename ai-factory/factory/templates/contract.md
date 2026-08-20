# Contract: <feature slug>

Status: DRAFT

<!-- The machine-checkable interface boundary. Exact shapes — a consumer implemented from this file alone must work. Update requires spec revision + re-approval. -->

## Endpoint / Interface: <METHOD /path or module.function>

- Auth: <required role / token; or "public" stated explicitly>
- Request: exact shape (fields, types, required/optional, validation rules)
- Response (success): exact shape + status
- Response (errors): every error case — status, shape, when it occurs
- Idempotency / retries:
- Tenancy: <how tenant scoping applies>
