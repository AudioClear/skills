# AudioClear Agent Skills

Official Agent Skills for integrating and calling the [AudioClear Enterprise Audio API](https://www.audioclear.app/developers) from AI coding agents and autonomous workflows.

Compatible with **Claude**, **ChatGPT / Codex**, **Gemini**, **Grok**, **DeepSeek**, **Qwen**, **MiniMax**, **Kimi**, **Cursor**, **GitHub Copilot**, and any agent supporting the open `SKILL.md` specification.

## Quick Install

```bash
npx skills add AudioClear/skills
```

Or install a specific skill directly:

```bash
npx skills add AudioClear/skills --skill audioclear-api
```

### Direct Download

```bash
curl -fsSL https://www.audioclear.app/api/developers/skill.md \
  -o .agents/skills/audioclear-api/SKILL.md
```

## Available Skills

| Skill | Path | Description |
|---|---|---|
| `audioclear-api` | [`skills/audioclear-api`](skills/audioclear-api/SKILL.md) | Enterprise Audio API integration for Audio to MIDI, Audio to Sheet Music (MusicXML), Chord Finder, Audio Enhancer, Noise Reducer, and Reverb Remover, including verified instrument slugs, HMAC-SHA256 webhook verification, tiered concurrency, and error handling. |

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

1. Activate your API wallet balance at [Billing & Tiers](https://www.audioclear.app/developers/billing) (claim $2.00 in free trial credit with a $0 non-prepaid card check, or top up from $5). Both processing jobs and local file uploads require an available balance greater than `$0.00`.
2. Create a scoped API key (`ac_live_...`) in the [AudioClear Developer Console](https://www.audioclear.app/developers/console).
3. Export it in your shell or project environment (plus `AUDIOCLEAR_WEBHOOK_SECRET` if verifying incoming webhooks):

```bash
export AUDIOCLEAR_API_KEY="ac_live_your_key_here"
# Optional: required only when verifying incoming webhook signatures
export AUDIOCLEAR_WEBHOOK_SECRET="whsec_your_webhook_secret"
```

## Links

- Website: https://www.audioclear.app
- Developer Platform: https://www.audioclear.app/developers
- API Reference: https://www.audioclear.app/developers/docs
- OpenAPI 3.1 Spec: https://www.audioclear.app/api/developers/openapi.json

## License

MIT
