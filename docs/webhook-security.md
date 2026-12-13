# Webhook Signature Verification

## Header Validation
Every outgoing webhook event includes two verification headers:
- `X-Webhook-Timestamp` - Unix epoch timestamp in seconds.
- `X-Webhook-Signature`- Hex-encoded HMAC-SHA256 digest.

## Replay Attack Prevention
1. Parse `X-Webhook-Timestamp` and reject payloads older than 300 seconds.
2. Recompute the signature using your workspace signing secret.
3. Compare digests using a constant-time string comparison.
