# API Versioning & Sunset Schedule 

## Supported Version
- v2 (Current): Actively maintained with full webhook and rate-limit headers.
- v1 (Deprecated): Scheduled for sunset on June 30, 2027.

## Migration Guidance
Clients still calling `/v1/`routes receive a `Deprecation: true` response header and should migrate to `/v2/`endpoints.
