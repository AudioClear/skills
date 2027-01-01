# AudioClear API — Webhooks & Error Handling

Applies to the AudioClear Developer API (`https://api.audioclear.app`). Official Agent Skills repository: [AudioClear/skills](https://github.com/AudioClear/skills).

## Webhook Verification (HMAC-SHA256)

When `webhook_url` is supplied on a `POST` job submission, AudioClear sends a `POST` JSON payload upon completion or failure:

- `X-AudioClear-Event`: `job.completed` or `job.failed`
- `X-AudioClear-Job-Id`: Job identifier (`job_...`)
- `X-AudioClear-Event-Id`: Stable event identifier across retries (`<job_id>.<event>`)
- `X-AudioClear-Delivery-Attempt`: 1-based delivery attempt number (`1`–`5`)
- `X-AudioClear-Signature`: `t=<unix_seconds>,v1=<hex_hmac>` (during 24-hour secret rotation, multiple `v1=` signatures may be present; accept if **any** matches).

Verify the signature over the raw request bytes before parsing JSON. The payload shape is `{ event, created_at, data: Job }`; read `data.id`, `data.output`, or `data.error`, and deduplicate atomically by verified `(data.id, event)`. Console test deliveries are opt-in and signed with `test: true` — verify and acknowledge them with `2xx` without running business logic (test events are sent once). A completed job may have `data.output.expired: true`, so check for a usable link before downloading.

Acknowledge quickly with any `2xx` status within 10 seconds. Redirects (`3xx`) are not followed and are treated as non-retryable failures. Automatic retries on network errors, `429`, and `5xx` use up to 5 total attempts with backoff delays of `30s`, `120s`, `600s`, and `1800s` (a `Retry-After` header on `429` or `5xx` may extend the delay up to 1 hour). After fixing a failed endpoint, failed deliveries can be manually resent from the Console to the original URL up to 3 times (at least 60 seconds apart) within 3 days of completion while results remain available. Manual resends do not rerun the job or trigger automatic retries.

Signed payload: `"${t}."` concatenated with the exact raw request body bytes, signed with your webhook secret (`whsec_...`) from the Developer Console (`/developers/console`).

### Node.js Verification

```js
import crypto from "node:crypto";

export function verifyAudioClearWebhook(rawBody, signatureHeader, secret, maxSkewSec = 300) {
  const isBytes =
    rawBody instanceof Uint8Array ||
    (ArrayBuffer.isView(rawBody) &&
      Object.prototype.toString.call(rawBody) === "[object Uint8Array]");
  if (typeof rawBody !== "string" && !isBytes) return false;
  if (typeof signatureHeader !== "string" || !signatureHeader) return false;
  if (typeof maxSkewSec !== "number" || !Number.isFinite(maxSkewSec) || maxSkewSec < 0) {
    return false;
  }
  const secrets = (Array.isArray(secret) ? secret : [secret]).filter(
    (s) => typeof s === "string" && s.length > 0,
  );
  if (secrets.length === 0) return false;

  const timestamps = [];
  const signatures = [];
  for (const part of signatureHeader.split(",")) {
    const idx = part.indexOf("=");
    if (idx === -1) continue;
    const k = part.slice(0, idx).trim();
    const v = part.slice(idx + 1).trim();
    if (k === "t") timestamps.push(v);
    else if (k === "v1" && /^[0-9a-f]{64}$/i.test(v)) signatures.push(v.toLowerCase());
  }

  if (timestamps.length !== 1 || !/^\d+$/.test(timestamps[0]) || signatures.length === 0) {
    return false;
  }
  const timestamp = timestamps[0];
  const ts = Number(timestamp);
  if (!Number.isSafeInteger(ts) || Math.abs(Math.floor(Date.now() / 1000) - ts) > maxSkewSec) {
    return false;
  }

  return secrets.some((s) => {
    const expected = crypto
      .createHmac("sha256", s)
      .update(`${timestamp}.`)
      .update(rawBody)
      .digest();
    return signatures.some((sig) =>
      crypto.timingSafeEqual(expected, Buffer.from(sig, "hex")),
    );
  });
}

// Pass raw request bytes before JSON parsing.
// enqueueOnce must atomically deduplicate by (jobId, event) and resolve on duplicates.
export async function handleAudioClearWebhook(rawBody, signatureHeader, secret, enqueueOnce) {
  if (!verifyAudioClearWebhook(rawBody, signatureHeader, secret)) return 401;
  const payload = JSON.parse(
    typeof rawBody === "string" ? rawBody : Buffer.from(rawBody).toString("utf8"),
  );
  if (payload?.test === true) return 204;
  if (!payload?.data?.id || !["job.completed", "job.failed"].includes(payload?.event)) {
    return 400;
  }
  try {
    await enqueueOnce(payload.data.id, payload.event, payload.data);
    return 204;
  } catch {
    return 503;
  }
}
```

### Python Verification

```python
import hashlib
import hmac
import time
from collections.abc import Iterable, Mapping


def verify_audioclear_webhook(
    raw_body: bytes | bytearray,
    signature_header: str,
    secret: str | Iterable[str],
    max_skew_sec: int = 300,
) -> bool:
    if not isinstance(raw_body, (bytes, bytearray)):
        return False
    if not isinstance(signature_header, str) or not signature_header:
        return False
    if (
        isinstance(max_skew_sec, bool)
        or not isinstance(max_skew_sec, (int, float))
        or not (0 <= max_skew_sec < float("inf"))
    ):
        return False
    if isinstance(secret, str):
        raw_secrets = [secret]
    elif isinstance(secret, Iterable) and not isinstance(secret, (bytes, bytearray, Mapping)):
        raw_secrets = list(secret)
    else:
        return False
    secrets = [s for s in raw_secrets if isinstance(s, str) and s]
    if not secrets:
        return False

    timestamps: list[str] = []
    signatures: list[str] = []
    for part in signature_header.split(","):
        if "=" not in part:
            continue
        k, v = (p.strip() for p in part.split("=", 1))
        if k == "t":
            timestamps.append(v)
        elif k == "v1" and len(v) == 64 and all(c in "0123456789abcdefABCDEF" for c in v):
            signatures.append(v.lower())

    if len(timestamps) != 1 or not signatures:
        return False
    timestamp = timestamps[0]
    if not (1 <= len(timestamp) <= 15) or not timestamp.isascii() or not timestamp.isdigit():
        return False
    if abs(int(time.time()) - int(timestamp)) > max_skew_sec:
        return False

    signed_payload = f"{timestamp}.".encode("utf-8") + bytes(raw_body)
    for s in secrets:
        expected = hmac.new(s.encode("utf-8"), signed_payload, hashlib.sha256).hexdigest()
        if any(hmac.compare_digest(expected, sig) for sig in signatures):
            return True
    return False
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

- Always branch on `error.code`, job `status`, and `error.details.retry_action` before `error.retryable`. Persist one unique `Idempotency-Key` per logical job before submitting, and reuse it for an identical retry if the response was lost or `retry_action` is `"retry_same_request"`.
- `stage` is **optional**; when present, it is one of `auth`, `validation`, `billing`, `rate_limit`, `input`, `processing`, or `service`. `details` is optional and included when structured validation, billing, scope, or concurrency metadata applies.
- When `error.details.retry_action` is `"new_operation_after_failure"`, the job is terminal and its hold was released. Confirm failure and obtain user approval before starting a new job with a fresh `Idempotency-Key`.

## Scopes, Uploads, Deletion & Auto-Reload Notes

- `POST /v1/uploads` returns `201 Created`. Never send `Authorization` or `X-API-Key` headers to `upload_url`.
- `GET /v1/jobs/{job_id}`, `GET /v1/jobs`, and `DELETE /v1/jobs/{job_id}/files` enforce endpoint scopes; use the same scoped key that created an upload to submit or delete it.
- `DELETE /v1/uploads/{upload_id}` and `DELETE /v1/jobs/{job_id}/files` are idempotent.
- Pass `X-AudioClear-Include: missing_files` on `GET /v1/jobs/{job_id}` to inspect missing optional output roles.
- Optional Auto-Reload triggers when `balance + reserved < threshold`.

## HTTP Status & Retry Policy

| HTTP Status | Typical `error.code` | Retryable | Recommended Agent Action |
|---|---|---|---|
| `400` | `invalid_json` | No | Fix malformed JSON body or request size (max 256 KiB). |
| `401` | `unauthorized`, `invalid_api_key`, `api_key_revoked` | No | Verify `AUDIOCLEAR_API_KEY` (`ac_live_...`) is active and not revoked. |
| `402` | `insufficient_balance`, `api_key_monthly_limit_exceeded` | No | Pass `X-AudioClear-Billing-Details: 1` on submission to receive extended budget fields (`required_usd`, `available_usd`, `monthly_remaining_usd`, `max_seconds`, `reservation_basis`, `reservation_seconds`). Top up from $10 in `/developers/billing` or adjust the key's monthly limit. With user approval, submit a shorter clip (`end_time <= start_time + max_seconds`) when the endpoint supports clipping using a fresh `Idempotency-Key`. No clip can lower the 60-second minimum. |
| `403` | `lossless_tier_required` | No | No job was created. Request `"mp3"` or unlock WAV and FLAC with $20 in cumulative valid API top-ups (`details.required_lifetime_topup_usd`). |
| `403` | `insufficient_scope`, `wallet_suspended`, `account_disabled`, `api_key_disabled` | No | Enable the required endpoint scope (`audio-to-midi`, `audio-to-sheet-music`, `chord-finder`, `audio-enhancer`, `noise-reducer`, or `reverb-remover`), use the same scoped key that created an upload, or check wallet/account status. |
| `404` | `not_found`, `job_not_found`, `upload_not_found`, `file_not_found` | No | Confirm the route path and that the ID exists, has not expired or been purged, and belongs to the authenticated account. |
| `405` | `method_not_allowed` | No | Use the documented HTTP method for the route (e.g. `POST /v1/uploads`, `GET /v1/jobs`, `DELETE /v1/uploads/{upload_id}`). |
| `409` | `idempotency_key_conflict`, `job_not_finished` | No | For `idempotency_key_conflict`, recover the original request (endpoint, URL query, upload, webhook, and options must match) or use a fresh key only for a confirmed new job. For `job_not_finished` on `DELETE /v1/jobs/{job_id}/files`, wait until the job reaches `completed` or `failed`. |
| `410` | `file_link_expired_or_invalid` | No | Signed output download URL is invalid or expired. Re-fetch `GET /v1/jobs/{job_id}` once for a fresh signed URL within the 3-day retention window; stop if `output.expired` is `true`. |
| `416` | _(empty or plain `Content-Range` response)_ | No | Unsatisfiable byte `Range` header on a signed output download URL. Retry without `Range` or within the `Content-Range: bytes */<size>` file length. |
| `422` | `invalid_request`, `invalid_audio_url`, `invalid_input_media`, `input_too_large`, `input_duration_exceeded`, `input_source_unreachable`, `upload_not_found`, `upload_not_completed` | See `retryable` | Fix invalid/unsupported parameters (e.g. unknown keys, invalid clip bounds, unknown instruments with `suggestions`, `strength`/`start_time`/`end_time` on `audio-enhancer` `"clarity"` mode). For `input_source_unreachable`, supply a direct unauthenticated public URL or use `upload_id`. For `invalid_input_media`, check the source file itself. |
| `429` | `concurrency_limit_exceeded`, `rate_limit_exceeded`, `upload_quota_exceeded` | See `retry_action` | Honor `Retry-After` and `X-RateLimit-*` / `X-RateLimit-Account-*` headers (60 submits/min & 120 reads/min per key; 180 submits/min & 600 reads/min per account). For `retry_same_request`, wait and repeat the same request and key. For `new_operation_after_failure`, confirm the prior job failed before starting a new run. Deleting uploads does not reset upload rate limits. |
| `200` (async job) | `insufficient_balance`, `api_key_monthly_limit_exceeded`, `no_notes_detected`, `no_audio_track`, `input_too_short`, `input_too_large`, `input_duration_exceeded`, `invalid_audio_url`, `input_source_unreachable`, `invalid_input_media`, `silent_audio`, `upload_not_found`, `output_too_large`, `job_cancelled`, `processing_timeout`, `processing_failed`, `rate_limit_exceeded`, `service_unavailable`, `account_disabled`, `api_key_disabled`, `api_key_revoked`, `insufficient_scope`, `wallet_suspended` | No (check `retry_action`) | The failed job is terminal and releases its entire hold to the API wallet. Inspect `error.code` and `error.details`. Only start a new job with a fresh `Idempotency-Key` after confirming failure and user approval. |
| `500` / `502` / `503` | `internal_error` (`500`), `processing_uncertain` (`502`), `service_unavailable` (`502` / `503`) | See `retry_action` | On `502 processing_uncertain` or `poll_existing`, poll `GET /v1/jobs/{job_id}` using `error.details.job_id`. On retryable `500`/`502`/`503` without a job ID, wait for `Retry-After` and retry with exponential backoff using the original `Idempotency-Key`. |
