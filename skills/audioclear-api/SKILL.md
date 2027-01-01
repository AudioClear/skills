---
name: audioclear-api
description: Integrate the AudioClear Developer API for Audio to MIDI, Audio to Sheet Music (MusicXML), Chord Finder, Audio Enhancer, Noise Reducer, and Reverb Remover. Use when transcribing audio or video to MIDI or MusicXML, detecting chords, enhancing or restoring audio, removing noise or reverb, uploading local media, polling jobs, verifying webhooks, or checking API balance.
license: MIT
metadata:
  author: AudioClear
  version: "1.1"
---

# AudioClear Developer API

Asynchronous REST API for Audio to MIDI, Audio to Sheet Music (MusicXML), Chord Finder, Audio Enhancer, Noise Reducer, and Reverb Remover backed by an isolated pay-as-you-go USD wallet.

## Prerequisites & Authentication

- **Base URL**: `https://api.audioclear.app` · **Portal**: `https://www.audioclear.app/developers` · **OpenAPI 3.1**: `https://www.audioclear.app/api/developers/openapi.json` (append `?strict=1` for strict input and enhancement mode constraints)
- **Funding**: Use your existing API wallet balance or [top up from $10](https://www.audioclear.app/developers/billing). Only optional Auto-Reload requires a saved card. Direct uploads are free when your balance covers the cheapest minimum job allowed by your key's scope ($0.03 for cleanup/chord endpoints, $0.05 for Audio to MIDI, $0.06 for Audio to Sheet Music).
- **Auth Header** (either accepted): `Authorization: Bearer ac_live_...` or `X-API-Key: ac_live_...`
- **Secrets**: Read from `AUDIOCLEAR_API_KEY` (and `AUDIOCLEAR_WEBHOOK_SECRET` for webhooks); never hardcode secrets.
- **Idempotency**: Pass `Idempotency-Key: <unique-id>` (`^[A-Za-z0-9_.:-]{1,128}$`) on `POST` job submissions. Persist one unique key per logical job in your job state before sending; reuse it only with the identical endpoint, input URL (including query parameters), and options.

## Workflow & Endpoints

1. Verify credentials and wallet status for free via `GET /v1/account/balance`.
2. Submit via `POST` -> `202 Accepted` (or `200` on terminal replay). Save `id` before polling `Location` (`GET /v1/jobs/{job_id}` on the same API origin) with the same auth header, or pass `webhook_url`.
3. Honor `Retry-After` and `X-RateLimit-*` / `X-RateLimit-Account-*` headers on polls and `429` responses; stagger polling across concurrent jobs and back off for longer files.
4. Always inspect `status` even on HTTP `200`. On `completed`, check `output.expired` (pass `X-AudioClear-Include: missing_files` on lookup to inspect optional missing roles), then download present signed URLs without forwarding API credentials. On `failed`, inspect `error` and never silently resubmit.

| Capability | Method & Path | Price | Primary Outputs |
|---|---|---|---|
| Audio/video to MIDI | `POST /v1/audio-to-midi` | $0.05 / min | `performance_midi`, `quantized_midi`, `preview_synth`, `preview_mix`, `instruments`, `loudness` |
| Audio/video to MusicXML | `POST /v1/audio-to-sheet-music` | $0.06 / min | `musicxml`, `performance_midi`, `quantized_midi`, `preview_synth`, `preview_mix`, `instruments`, `loudness` |
| Beat-locked chord sheet | `POST /v1/chord-finder` | $0.03 / min | `musicxml` (chord sheet with `<harmony>` symbols; no MIDI) |
| Enhance clarity / restore audio | `POST /v1/audio-enhancer` | $0.03 / min | `audio`, `audio_format` |
| Remove background noise | `POST /v1/noise-reducer` | $0.03 / min | `audio`, `audio_format` |
| Remove room reverb | `POST /v1/reverb-remover` | $0.03 / min | `audio`, `audio_format` |
| Pre-signed upload | `POST /v1/uploads` | Free (`201 Created`) | `upload_id`, `upload_url`, `upload_headers` |
| Delete temp upload | `DELETE /v1/uploads/{upload_id}` | Free (idempotent) | `{ upload_id, deleted, purged_at }` |
| Poll job status | `GET /v1/jobs/{job_id}` | Free | Job object (`queued` / `processing` / `completed` / `failed`) |
| Erase job outputs early | `DELETE /v1/jobs/{job_id}/files` | Free (idempotent) | `{ id, deleted_files, purged_at }` |
| List jobs | `GET /v1/jobs` | Free | `{ data: Job[] }` (pagination cursor via `X-Next-Cursor` header) |
| Wallet balance & tier | `GET /v1/account/balance` | Free | Balance, reserved funds, active jobs, concurrency tier |

- **Pagination & Scopes**: Pass the `X-Next-Cursor` response header as `cursor` with the same key and filters (`endpoint`, `status`, `limit` 1–100). Job reads, listing, and file erasure enforce endpoint scopes.
- **Rate Limits**: Per-key limits allow **60 submissions/min** (`POST` jobs and `POST /v1/uploads`) and **120 reads/min** (`GET` and `DELETE`), with account-wide limits of **180 submissions/min** and **600 reads/min**. Track `X-RateLimit-*` / `X-RateLimit-Account-*` and honor `Retry-After` on any `429`.

## Request Parameters & Guardrails

All `POST` bodies must be JSON (`Content-Type: application/json`, max 256 KiB). **Unknown or unsupported parameters return `422 invalid_request`.** URLs must be public `http://` or `https://` (`https://` for `webhook_url`), returning the file directly without authentication or private/localhost redirects.

- **Shared audio options** (all 6 job endpoints):
  - `audio_url` **or** `upload_id` (**exactly one required**):
    - `audio_url`: public URL (max 61 min / 3660s, max 1.5 GiB).
    - `upload_id`: `upl_...` ID from `POST /v1/uploads` (max 1 GiB).
  - `audio_format`: `"mp3"` (default), `"wav-16"` (PCM16), `"wav"` / `"wav-32"` (Float32), or `"flac"`. Lossless WAV and FLAC outputs unlock at **$20+** in cumulative valid API top-ups (`"mp3"`, MIDI, and MusicXML are available immediately from $10).
  - `start_time` / `end_time` (optional seconds, `end_time - start_time >= 1`, max 3660s): when clipping is used, completed responses also include `output.source_audio` and `output.clip`. Not supported on `/v1/audio-enhancer` when `mode` is `"clarity"`.
  - `webhook_url`: optional public `https://` URL.

### 1. Direct File Upload (`POST /v1/uploads`)

- Send `{ "filename": "song.mp3", "size_bytes": 1234567 }` (optional `content_type`). Returns `201 Created`.
- Supported extensions (`mp3`, `wav`, `flac`, `m4a`, `mp4`, `mov`, `mkv`, `webm`), max **1 GiB**.
- `PUT` raw bytes to `upload_url` within 15 minutes, forwarding `upload_headers` (`Content-Type` and `Content-Length`) verbatim. **Do not send your API key (`Authorization` or `X-API-Key`) to `upload_url`.** Never send base64 in JSON.
- Wait for `PUT` to finish before submitting. Use the same scoped key for upload creation and job submission.
- Uploads expire after **24 hours**; `DELETE /v1/uploads/{upload_id}` is idempotent and blocks new uses immediately. On `429 upload_quota_exceeded`, process existing uploads or wait for `Retry-After` (deleting uploads does not reset this limit).

### 2. Audio to MIDI (`POST /v1/audio-to-midi`) & Audio to Sheet Music (`POST /v1/audio-to-sheet-music`)

- `instruments` (optional `string[]`, 1–16 unique canonical `snake_case` slugs): omit for automatic detection; read `references/instruments.md` first.
- `instrument_previews` (default `false`): set `true` to return isolated per-instrument audio URLs under `output.instrument_previews`. Leave `false` when not needed for faster turnaround.

### 3. Chord Finder (`POST /v1/chord-finder`)

- Returns a beat-locked MusicXML 4.0 chord sheet under `output.musicxml` (with `<harmony>` symbols) and does **not** emit MIDI fields. Does not accept `instruments` or `instrument_previews`.

### 4. Audio Enhancer (`POST /v1/audio-enhancer`)

- `mode` (optional, default `"clarity"`):
  - `"clarity"` (*Restore clarity*): restores dull or low-bitrate mixes; accepts `target: "whole_song" | "vocals"` (default `"whole_song"`). Does **not** accept `strength`, `start_time`, or `end_time`.
  - `"clean_recording"` (*Clean noisy recording*): cleans background noise and room echo from live/music recordings; accepts `strength: "gentle" | "deep_clean"` (default `"gentle"`). Does **not** accept `target`.
  - `"voice"` (*Fix voice & speech*): repairs rough speech, podcast, and vocal recordings; accepts `strength: "gentle" | "strong"` (default `"gentle"`). Does **not** accept `target`.

### 5. Noise Reducer (`POST /v1/noise-reducer`) & Reverb Remover (`POST /v1/reverb-remover`)

- `/v1/noise-reducer`: optional `strength` (`"gentle"` default, or `"deep_clean"`). Does not accept `mode`.
- `/v1/reverb-remover`: optional `mode` (`"full"` default for full audio/instruments, or `"vocals"` for vocals/speech only). Does not accept `strength`.

## Webhooks

- Payload: `{ event, created_at, data: Job }`. Verify first, then read `data.id` and `data.output` (or `data.error`). Console test pings include `test: true` — verify and acknowledge with `2xx` without running business logic.
- Verify `X-AudioClear-Signature` (`t=<unix_sec>,v1=<hex_hmac>`) via `HMAC-SHA256(secret, "${t}.${rawBody}")` over raw bytes with constant-time comparison, a 5-minute window, and multi-`v1=` support during 24-hour rotation.
- Acknowledge with `2xx` within 10 seconds (no redirects followed) and deduplicate atomically by verified `(data.id, event)`. Full retry/resend rules and hardened Node.js/Python verifiers are in `references/webhooks-and-errors.md`.

## Billing, Concurrency & Retention

- Top-ups are generally non-refundable in cash; statutory rights apply and unusual charges can be reviewed. See the [refund policy](https://www.audioclear.app/refund#developer-api) and [terms](https://www.audioclear.app/terms).
- **Reservations & verification**: Processing starts only after input duration is verified and wallet balance plus key monthly allowance cover the full selection; audio is never shortened automatically. Send `X-AudioClear-Billing-Details: 1` on `POST` submission to opt into extended budget fields (`required_usd`, `available_usd`, `monthly_remaining_usd`, `max_seconds`, `reservation_basis`, `reservation_seconds`) on `402` responses.
- **Settlement & Auto-Reload**: All endpoints ($0.05/min Audio to MIDI, $0.06/min Audio to Sheet Music, $0.03/min Chord Finder / Audio Enhancer / Noise Reducer / Reverb Remover) bill a 60s minimum, then per started second. Unused holds release on completion; failed jobs release the full hold. Balances never expire. Optional Auto-Reload charges the saved card when `balance + reserved < threshold` ($2–$500 threshold, $10–$1,000 reload, max 5 per rolling 24h; disable any time in Billing).
- **Concurrency Tiers** (account-wide, by lifetime valid top-ups): `< $50` -> **1**, `$50+` -> **3**, `$250+` -> **5**, `$1,000+` -> **10** concurrent jobs.
- **Retention & Erasure**: Signed download URLs expire after **3 days** and are purged automatically. Erase early with idempotent `DELETE /v1/jobs/{job_id}/files` once finished (`409 job_not_finished` while in flight). Never auto-resubmit when `output.expired` is `true`; on `410`, refresh `GET /v1/jobs/{job_id}` once before failing.

## Error Handling Summary

- Sync and async failures share `{ error: { code, message, retryable, stage?, details? } }`. Always check `error.code`, `status`, and `error.details.retry_action` before retrying.
- For `retry_action: "retry_same_request"` (or a lost response on a retryable `429`/`503`), honor `Retry-After` and repeat the identical request with the same `Idempotency-Key`.
- For `retry_action: "poll_existing"` or `502 processing_uncertain`, poll `GET /v1/jobs/{job_id}` using `error.details.job_id`; do not resubmit.
- For `retry_action: "new_operation_after_failure"`, confirm the prior job reached `failed` (hold released) and obtain user approval before starting a new job with a fresh `Idempotency-Key`.
- On `402` or async `insufficient_balance` / `api_key_monthly_limit_exceeded`, inspect `error.details` (`required_usd`, `available_usd`, `monthly_remaining_usd`, `max_seconds`). Only with user approval, submit a shorter clip (`end_time <= start_time + max_seconds`) using a fresh `Idempotency-Key`.

## Detailed References

- Supported 63 canonical instrument slugs: `references/instruments.md`.
- Hardened Node.js & Python webhook verifiers and complete HTTP/async error catalog: `references/webhooks-and-errors.md`.
