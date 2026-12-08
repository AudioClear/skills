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

1. Create an API key (`ac_live_...`) in the [AudioClear Developer Console](https://www.audioclear.app/developers/console).
2. Export it in your shell or project environment:

```bash
export AUDIOCLEAR_API_KEY="ac_live_your_key_here"
```

## Links

- Website: https://www.audioclear.app
- Developer Platform: https://www.audioclear.app/developers
- API Reference: https://www.audioclear.app/developers/docs
- OpenAPI 3.1 Spec: https://www.audioclear.app/api/developers/openapi.json

## License

MIT
