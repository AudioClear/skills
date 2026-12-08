# AudioClear API — Webhooks & Error Handling

## Webhook Verification (HMAC-SHA256)

When `webhook_url` is supplied on a `POST` submission, AudioClear sends a `POST` JSON payload upon completion or failure:

- `X-AudioClear-Event`: `job.completed` or `job.failed`
- `X-AudioClear-Delivery`: Unique delivery UUID
- `X-AudioClear-Signature`: `t=<unix_seconds>,v1=<hex_hmac>` (during 24-hour secret rotation, multiple `v1=` signatures are included; accept if **any** matches).

Signed payload string: `` `${t}.${rawBody}` `` using your account webhook secret (`whsec_...`) from the Developer Console.

### Node.js Verification

```js
import crypto from "node:crypto";

export function verifyAudioClearWebhook(rawBody, signatureHeader, secret, maxSkewSec = 300) {
  const parts = signatureHeader.split(",").map((kv) => kv.split("="));
  const timestamp = parts.find(([k]) => k === "t")?.[1];
  const signatures = parts.filter(([k]) => k === "v1").map(([, v]) => v);

  if (!timestamp || signatures.length === 0) return false;
  if (Math.abs(Math.floor(Date.now() / 1000) - Number(timestamp)) > maxSkewSec) return false;

  const expected = crypto
    .createHmac("sha256", secret)
    .update(`${timestamp}.${rawBody}`)
    .digest("hex");

  return signatures.some((sig) => {
    if (sig.length !== expected.length) return false;
    return crypto.timingSafeEqual(Buffer.from(sig, "utf8"), Buffer.from(expected, "utf8"));
  });
}
```

### Python Verification

```python
import hashlib
import hmac
import time


def verify_audioclear_webhook(raw_body: bytes, signature_header: str, secret: str, max_skew_sec: int = 300) -> bool:
    parts = [kv.split("=", 1) for kv in signature_header.split(",") if "=" in kv]
    timestamp = next((v for k, v in parts if k == "t"), None)
    signatures = [v for k, v in parts if k == "v1"]

    if not timestamp or not signatures:
        return False
    if abs(int(time.time()) - int(timestamp)) > max_skew_sec:
        return False

    expected = hmac.new(
        secret.encode("utf-8"),
        f"{timestamp}.".encode("utf-8") + raw_body,
        hashlib.sha256,
    ).hexdigest()

    return any(hmac.compare_digest(sig, expected) for sig in signatures)
```

## Unified Error Envelope

Both synchronous HTTP errors and asynchronous job failures (`job.status === "failed"`) return the same structured envelope:

```json
{
  "error": {
    "code": "no_notes_detected",
    "message": "No notes were detected in the audio",
    "retryable": false,
    "stage": "processing",
    "upstream_codes": ["NO_NOTES_DETECTED"],
    "details": {}
  }
}
```

- Always branch on `error.code` and `error.retryable`.
- Unknown future upstream codes and stages are forwarded intact (with only internal credentials and hostnames redacted), so log `error.code`, `error.stage`, and `error.upstream_codes` for diagnostics.

## HTTP Status & Retry Policy

| HTTP Status | Typical `error.code` | Retryable | Recommended Agent Action |
|---|---|---|---|
| `400` | `invalid_json` | No | Fix malformed JSON body. |
| `401` | `unauthorized` | No | Verify `AUDIOCLEAR_API_KEY` is active and not revoked. |
| `402` | `insufficient_balance`, `api_key_monthly_limit_exceeded` | No | Top up API USD wallet or raise per-key monthly cap in Console. |
| `403` | `scope_forbidden`, `wallet_suspended` | No | Enable the endpoint scope on the API key or check account status. |
| `409` | `idempotency_conflict` | No | Same `Idempotency-Key` reused with a different request body; use a new key. |
| `422` | `invalid_parameter`, `source_too_long`, `source_too_large` | No | Fix invalid parameter values (check `details` for suggestions). |
| `429` | `concurrency_limit_exceeded` | Yes | Wait `Retry-After` seconds and retry once an active job finishes. |
| `502` / `503` | `upstream_unavailable` | `503` only | Retry `503` with the same `Idempotency-Key`; on `502`, check `GET /v1/jobs` before resubmitting. |
