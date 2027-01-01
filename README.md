# AudioClear Agent Skills

Official Agent Skills for integrating and calling the [AudioClear Developer API](https://www.audioclear.app/developers) from AI coding agents and autonomous workflows.

Compatible with **Claude Code**, **Codex**, **Cursor**, **GitHub Copilot**, **Gemini CLI**, and any agent supporting the open `SKILL.md` specification.

## Quick Install

```bash
npx skills add AudioClear/skills
```

Or install the API skill directly:

```bash
npx skills add AudioClear/skills --skill audioclear-api
```

### Direct Download

```bash
curl -fsSL --create-dirs https://raw.githubusercontent.com/AudioClear/skills/main/skills/audioclear-api/SKILL.md \
  -o .agents/skills/audioclear-api/SKILL.md
curl -fsSL --create-dirs https://raw.githubusercontent.com/AudioClear/skills/main/skills/audioclear-api/references/instruments.md \
  -o .agents/skills/audioclear-api/references/instruments.md
curl -fsSL --create-dirs https://raw.githubusercontent.com/AudioClear/skills/main/skills/audioclear-api/references/webhooks-and-errors.md \
  -o .agents/skills/audioclear-api/references/webhooks-and-errors.md
```

## Available Skills

| Skill | Path | Description |
|---|---|---|
| `audioclear-api` | [`skills/audioclear-api`](skills/audioclear-api/SKILL.md) | Developer API integration for Audio to MIDI (63-instrument polyphonic transcription), Audio to Sheet Music (MusicXML + MIDI), Chord Finder, Audio Enhancer, Noise Reducer, and Reverb Remover, including direct pre-signed uploads, HMAC-SHA256 webhook verification, tiered concurrency, and error handling. |

## Repository Structure

```text
.
├── .claude-plugin/
│   └── marketplace.json
├── skills/
│   └── audioclear-api/
│       ├── SKILL.md
│       └── references/
│           ├── instruments.md
│           └── webhooks-and-errors.md
├── LICENSE
└── README.md
```

## Prerequisites

1. **API Wallet & Billing**: Use your existing API wallet balance or [top up from $10](https://www.audioclear.app/developers/billing) (prepaid USD balance never expires; only optional Auto-Reload requires a saved card). Lossless WAV and FLAC outputs unlock at **$20+** in cumulative valid API top-ups. Audio jobs enforce a 60-second minimum, then bill per started second. Only successful delivery is charged; failed jobs release the full hold. See the [refund policy](https://www.audioclear.app/refund#developer-api).
2. **Uploads & Retention**: Direct uploads are free when your balance covers a minimum job allowed by your key's scope, expire after 24 hours, and can be deleted early via `DELETE /v1/uploads/{upload_id}`. Completed job outputs expire after 3 days and can be erased early via `DELETE /v1/jobs/{job_id}/files`.
3. **API Key**: Create a scoped API key (`ac_live_...`) in the [AudioClear Developer Console](https://www.audioclear.app/developers/console).
4. **Environment Variables**: Export your key in your shell or project environment (plus `AUDIOCLEAR_WEBHOOK_SECRET` if verifying incoming webhooks):

```bash
export AUDIOCLEAR_API_KEY="ac_live_your_key_here"
# Optional: required only when verifying incoming webhook signatures
export AUDIOCLEAR_WEBHOOK_SECRET="whsec_your_webhook_secret"
```

## Links

- Website: https://www.audioclear.app
- GitHub Skills Repository: https://github.com/AudioClear/skills
- Skill Markdown: https://www.audioclear.app/api/developers/skill.md
- Developer Portal: https://www.audioclear.app/developers
- API Base URL: https://api.audioclear.app
- API Reference: https://www.audioclear.app/developers/docs
- OpenAPI 3.1 Spec: https://www.audioclear.app/api/developers/openapi.json

## License

MIT
