---
name: audioclear-api
description: Integrate and call the AudioClear Enterprise Audio API (`https://api.audioclear.app`) for polyphonic Audio to MIDI, Audio to Sheet Music (MusicXML), Chord Finder, Audio Enhancer, Noise Reducer, and Reverb Remover. Use whenever a user asks to transcribe audio or video to MIDI/sheet music, detect chords, enhance or restore audio, remove background noise or room reverb via API, write AudioClear API client code, verify AudioClear webhooks, handle AudioClear job polling or error envelopes, or check API wallet balance and concurrency limits.
---

# AudioClear Enterprise Audio API

Asynchronous audio transcription, chord recognition, audio enhancement, noise reduction, and reverb removal API backed by an isolated pay-as-you-go USD balance.

## Prerequisites & Authentication

- **Production Base URL**: `https://api.audioclear.app`
- **OpenAPI 3.1 Spec**: `https://www.audioclear.app/api/developers/openapi.json`
- **API Balance Required**: Activate your API wallet at `https://www.audioclear.app/developers/billing` ($2.00 free trial credit on a $0 non-prepaid card check, or top up from $5). Both job submissions and `POST /v1/uploads` require an available balance greater than `$0.00`.
- **Auth Header** (either form is accepted):
  - `Authorization: Bearer ac_live_...`
  - `X-API-Key: ac_live_...`
- **Recommended Env Vars**: `AUDIOCLEAR_API_KEY` (and `AUDIOCLEAR_WEBHOOK_SECRET` if verifying webhooks); never hardcode secrets in source code.
- **Idempotency**: Pass `Idempotency-Key: <unique-id>` (`^[A-Za-z0-9_.:-]{1,128}$`) on `POST` submissions so network retries never create duplicate jobs or double-charge.

## Endpoint Decision Matrix

Choose the exact endpoint matching the user's goal. All submission endpoints are `POST` and return `202 Accepted` with a job object containing `id` (`"job_..."`). Poll `GET /v1/jobs/{job_id}` using that `id`.

| Goal | Method & Path | Price | Extra Parameters | Primary Outputs |
|---|---|---|---|---|
| Transcribe audio/video to multi-track MIDI | `POST /v1/audio-to-midi` | $0.03 / min | Optional `instruments` (array of slugs), `instrument_previews` (`boolean`, default `false`) | `performance_midi`, `quantized_midi`, `preview_synth`, `preview_mix`, `instruments`, `loudness` (plus `instrument_previews` when enabled) |
| Transcribe audio/video to MusicXML sheet music + MIDI | `POST /v1/audio-to-sheet-music` | $0.04 / min | Optional `instruments` (array of slugs), `instrument_previews` (`boolean`, default `false`) | `musicxml`, `performance_midi`, `quantized_midi`, `preview_synth`, `preview_mix`, `instruments`, `loudness` (plus `instrument_previews` when enabled) |
| Detect beat-locked chords, key, tempo, chord sheet | `POST /v1/chord-finder` | $0.01 / min | None | `musicxml` (no MIDI) |
| Enhance clarity, clean noisy recordings, or fix voice & speech | `POST /v1/audio-enhancer` | $0.02 / min | Optional `mode` (`"clarity"` \| `"clean_recording"` \| `"voice"`), `target`, `strength` | `audio` |
| Remove background hiss, hum, and ambient noise | `POST /v1/noise-reducer` | $0.02 / min | Optional `strength`: `"gentle"` (default) or `"deep_clean"` | `audio` |
| Remove room echo and reverb | `POST /v1/reverb-remover` | $0.02 / min | Optional `mode`: `"full"` (default) or `"vocals"` | `audio` |
| Request pre-signed local file upload (max 1 GB) | `POST /v1/uploads` | Free (balance > $0) | `filename`, `size_bytes`, optional `content_type` | `upload_id`, `upload_url`, `upload_headers` |
| Delete temporary uploaded source file | `DELETE /v1/uploads/{upload_id}` | Free | Path param `upload_id` | `{ upload_id, deleted, purged_at }` |
| Poll a job's status and download URLs | `GET /v1/jobs/{job_id}` | Free | Path param `job_id` | Job object (`queued` / `processing` / `completed` / `failed`) |
| Immediately erase hosted output files | `DELETE /v1/jobs/{job_id}/files` | Free | Path param `job_id` | `{ id, deleted_files, purged_at }` |
| List recent account jobs | `GET /v1/jobs` | Free | Query: `limit` (1–100), `endpoint`, `status` | `{ data: Job[] }` |
| Inspect wallet balance & concurrency tier | `GET /v1/account/balance` | Free | None | Balance, reserved USD, active jobs, tier limit |

## Request Parameters & Strict Guardrails

All six `POST` endpoints accept JSON (`Content-Type: application/json`, max 256 KiB):

### Common Parameters (all 6 `POST` endpoints)

- `audio_url` **or** `upload_id` (**exactly one required**):
  - `audio_url` (string): Public `http://` or `https://` URL to the source audio or video file (max 61 minutes / 3660s, max 1.5 GiB). Private IPs and localhost are rejected.
  - `upload_id` (string, `upl_...`): Request `POST /v1/uploads`, then `PUT` the raw binary file to `upload_url` **forwarding `upload_headers` (`Content-Type` and `Content-Length`) verbatim** (required by the 15-minute pre-signed PUT URL; max **1 GB**, max 50 active uploads per account, requires available API balance `> $0.00`, auto-purged after 24 hours). Never send base64 audio in JSON.
- `audio_format` (optional, `"mp3" | "wav" | "wav-16" | "wav-32" | "flac"`, default `"mp3"`): Output audio encoding for cleaned audio or previews. `"mp3"` is recommended for universal web/mobile playback, `"wav-16"` returns standard **16-bit integer PCM WAV (`pcm_s16le`)** compatible with Python stdlib `wave` and all mobile players, `"wav"` / `"wav-32"` returns uncompressed **32-bit IEEE float WAV (`pcm_f32le`)** for DAW/mastering headroom, and `"flac"` returns compact lossless FLAC. All WAV variants export with a `.wav` extension.
- `start_time` / `end_time` (optional, non-negative numbers in seconds): Clip window to process. Must satisfy `end_time - start_time >= 1` and `<= 3660`. When clipping is used, completed responses also include `output.source_audio` and `output.clip`.
- `webhook_url` (optional, string): Public `https://` URL to receive `job.completed` or `job.failed` callbacks.

### Endpoint-Specific Parameters

- **`/v1/audio-to-midi` & `/v1/audio-to-sheet-music`**:
  - `instruments` (optional, `string[]`, max 16): Omit for automatic instrument detection. When provided, use the canonical slugs listed in `references/instruments.md`.
  - `instrument_previews` (optional, `boolean`, default `false`): Set to `true` to synthesize and return per-instrument audio preview URLs under `output.instrument_previews`. Leave at the default `false` when you do not need isolated per-instrument audio tracks so jobs return results faster.
- **`/v1/audio-enhancer`**:
  - `mode` (optional, `"clarity" | "clean_recording" | "voice"`, default `"clarity"`):
    - `"clarity"` (*Restore clarity*): Restore clarity on dull or low-bitrate mixes while keeping reverb intact. Accepts `target: "whole_song" | "vocals"` (default `"whole_song"`). Does not accept `start_time`/`end_time` or `strength`.
    - `"clean_recording"` (*Clean noisy recording*): Clean background noise and room echo from live/phone/vintage music recordings. Accepts `strength: "gentle" | "deep_clean"` (default `"gentle"`).
    - `"voice"` (*Fix voice & speech*): Repair rough speech, podcast, and vocal recordings. Accepts `strength: "gentle" | "strong"` (default `"gentle"`).
- **`/v1/noise-reducer`**:
  - `strength` (optional, `"gentle" | "deep_clean"`, default `"gentle"`): Use `"gentle"` to keep more of the original tone, or `"deep_clean"` to remove heavier noise.
- **`/v1/reverb-remover`**:
  - `mode` (optional, `"full" | "vocals"`, default `"full"`): Use `"full"` for full audio and instruments, or `"vocals"` for vocals and speech only.

### Strict Parameter Rules (Do Not Violate)

- **Strict parameters**: Unknown or unsupported parameters are rejected with `422 invalid_request`. Only pass documented parameters for each endpoint.
- **Never** pass `instruments` or `instrument_previews` to `/v1/chord-finder`, `/v1/audio-enhancer`, `/v1/noise-reducer`, or `/v1/reverb-remover`.
- **Never** pass `mode` to `/v1/noise-reducer` or transcription endpoints, and never pass `target` with `mode="clean_recording"|"voice"` or `strength`/`start_time`/`end_time` with `mode="clarity"`.

## Standard Workflow (Submit -> Poll or Webhook -> Download)

1. **Submit** a `POST` request with `Idempotency-Key`. Expect `202 Accepted`:
   ```json
   {
     "id": "job_0196f8a2b3c4d5e6f7a8b9c0",
     "endpoint": "audio-to-sheet-music",
     "status": "queued",
     "created_at": "2026-12-07T10:00:00.000Z"
   }
   ```
2. **Wait for completion**:
   - **Preferred (production)**: Supply `webhook_url` and verify `X-AudioClear-Signature` (see `references/webhooks-and-errors.md`).
   - **Polling (scripts / CLI)**: Poll `GET /v1/jobs/{job_id}` every 3–5 seconds until `status` is `"completed"` or `"failed"`.
3. **Download outputs promptly**:
   - Completed jobs return AudioClear-hosted signed download URLs under `output` with `output.expires_at`.
   - Hosted result URLs expire after **3 days** and are permanently purged. Download and store outputs in your own storage if long-term retention is required.

## Billing, Free Trial & Account-Level Concurrency Tiers

- **Free Trial Credit**: New accounts receive **$2.00 in free API trial credit** after completing a $0 credit or debit card verification check at `https://www.audioclear.app/developers/billing` (non-prepaid cards only; one claim per card and account; trial credit is excluded from concurrency tier totals).
- **Billing & Auto-Reload**: Billed per second of effective processed audio (10-second minimum). Reserved upfront and reconciled to exact duration on completion; failed jobs are refunded automatically. Balances never expire and support manual top-ups from $5 or optional threshold-based Auto-Reload (up to 5 reloads per 24 hours).
- **Concurrency** (shared across all API keys on the same account, based on lifetime valid USD top-ups):
  - `< $50` → **1** concurrent in-flight job
  - `$50+` → **3** concurrent in-flight jobs
  - `$200+` → **5** concurrent in-flight jobs
  - `$500+` → **10** concurrent in-flight jobs
- Every `202` and `429` response includes `X-Concurrency-Limit`, `X-Concurrency-Active`, and `X-Concurrency-Tier` headers. On `429 concurrency_limit_exceeded`, respect `Retry-After` and back off.

## Minimal Examples

### cURL (Audio to Sheet Music)

```bash
curl -X POST "https://api.audioclear.app/v1/audio-to-sheet-music" \
  -H "Authorization: Bearer $AUDIOCLEAR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: track-2026-001" \
  -d '{
    "audio_url": "https://example.com/tracks/piano-demo.mp3",
    "audio_format": "mp3"
  }'
```

### Node.js (Submit & Poll)

```js
const headers = {
  Authorization: `Bearer ${process.env.AUDIOCLEAR_API_KEY}`,
  "Content-Type": "application/json",
};

const submitRes = await fetch("https://api.audioclear.app/v1/reverb-remover", {
  method: "POST",
  headers: { ...headers, "Idempotency-Key": "clip-001" },
  body: JSON.stringify({
    audio_url: "https://example.com/interview.wav",
    mode: "vocals",
    audio_format: "wav",
  }),
});
const { id } = await submitRes.json();

while (true) {
  const job = await (await fetch(`https://api.audioclear.app/v1/jobs/${id}`, { headers })).json();
  if (job.status === "completed") {
    console.log("Download:", job.output.audio);
    break;
  }
  if (job.status === "failed") throw new Error(`${job.error.code}: ${job.error.message}`);
  await new Promise((r) => setTimeout(r, 3000));
}
```

## Detailed References

- Full list of valid instrument slugs: read `references/instruments.md` before populating `instruments`.
- Webhook HMAC-SHA256 verification & error envelope handling: read `references/webhooks-and-errors.md`.
