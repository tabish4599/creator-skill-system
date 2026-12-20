# Bring your own API

No keys are included in this repo, and you should never commit yours.
Pick whichever provider you already have. Free tiers are enough to start.

## Options

| Provider | Where to get a key | Notes |
|---|---|---|
| Google Gemini | aistudio.google.com | Generous free tier, good voice/TTS |
| Anthropic Claude | console.anthropic.com | Best for long writing and code |
| OpenAI (ChatGPT) | platform.openai.com | Widest tool support |
| xAI Grok | console.x.ai | Fast, good at trends |
| OpenRouter | openrouter.ai | One key, 400+ models, several free |
| NVIDIA NIM | build.nvidia.com | Free trial credits, many open models |
| Groq | console.groq.com | Very fast, free tier |

## Setup

1. Get a key from any provider above.
2. Save it as an environment variable, never in code:

```bash
export AI_API_KEY="your-key-here"
export AI_BASE_URL="https://your-provider-endpoint/v1"
export AI_MODEL="your-model-name"
```

3. Most providers speak the OpenAI-compatible format, so the same code
   works when you switch. Change the three variables, nothing else.

## Rotating free tokens

If you use free tiers, one provider will hit its limit mid-job.
Keep two or three keys from different providers and rotate:
when one returns a rate-limit error, fall through to the next.
That is how this system runs daily without paying.

## Safety

- Never paste a key into chat, issues, or commits.
- If a key ever leaks, revoke it immediately and make a new one.
- Keep keys in environment variables or a secret manager only.
