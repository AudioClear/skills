# AudioClear API — Webhooks & Error Handling

## Webhook Verification (HMAC-SHA256)

When `webhook_url` is supplied on a `POST` submission, AudioClear sends a `POST` JSON payload upon completion or failure:

- `X-AudioClear-Event`: `job.completed` or `job.failed`
- `X-AudioClear-Job-Id`: Public job identifier (`job_...`) — deduplicate webhook deliveries by `(X-AudioClear-Job-Id, X-AudioClear-Event)`
- `X-AudioClear-Delivery-Attempt`: 1-based delivery attempt number (`1`–`5`)
- `X-AudioClear-Signature`: `t=<unix_seconds>,v1=<hex_hmac>` (during 24-hour secret rotation, multiple `v1=` signatures are included; accept if **any** matches).

Delivery behavior: 10-second timeout per attempt, up to 5 attempts with exponential backoff (`30s`, `120s`, `600s`, `1800s`); HTTP `3xx` redirects are not followed.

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
    "message": "No pitched notes or chords were detected in the audio.",
    "retryable": false,
    "stage": "processing"
  }
}
```

- Always branch on `error.code` and `error.retryable`.
- `stage` is one of `auth`, `validation`, `billing`, `rate_limit`, `input`, `processing`, or `service`. `details` is only present when structured validation, billing, scope, or concurrency metadata applies.

## HTTP Status & Retry Policy

| HTTP Status | Typical `error.code` | Retryable | Recommended Agent Action |
|---|---|---|---|
| `400` | `invalid_json` | No | Fix malformed JSON body. |
| `401` | `unauthorized`, `invalid_api_key` | No | Verify `AUDIOCLEAR_API_KEY` is active and not revoked. |
| `402` | `insufficient_balance`, `api_key_monthly_limit_exceeded` | No | Top up API USD wallet or raise per-key monthly cap in Console. |
| `403` | `insufficient_scope`, `wallet_suspended` | No | Enable the endpoint scope on the API key or check account status. |
| `409` | `idempotency_key_conflict` | No | Same `Idempotency-Key` reused on a different endpoint; use a new key. |
| `422` | `invalid_request`, `input_duration_exceeded`, `input_source_unreachable` | No | Fix invalid parameter values or source media (check `details` for suggestions). |
| `429` | `concurrency_limit_exceeded`, `rate_limit_exceeded`, `upload_quota_exceeded` | Yes | Wait `Retry-After` seconds and retry once capacity is free (for `upload_quota_exceeded`, delete unused uploads via `DELETE /v1/uploads/{upload_id}`). |
| `200` (async job) | `no_notes_detected`, `invalid_input_media`, `processing_timeout`, `job_cancelled`, `processing_failed` | See `retryable` | Asynchronous job failure (`job.status === "failed"`) with automatic full refund of reserved funds. |
| `502` / `503` | `processing_uncertain`, `service_unavailable` | `503` only | Retry `503` with the same `Idempotency-Key`; on `502`, check `GET /v1/jobs` before resubmitting. |
