# API Authentication Specification 

## Bearer Token Headers
All requests to `/v2/*` endpoints must include an `Authorization: Bearer <token>` header.

## Token Scopes
- `read:metrics` - Read-only access to usage telemetry.
- `write:webhooks`- Create and rotate webhook endpointss.
