# Creator Skill System — Free to All

I built this because I got tired of doing the same work again and again.

I run a few anime pages from my phone. Posters, short videos, captions, SEO,
research — every day, the same steps. So I started writing down how each job
should be done, one skill at a time. After a few months there were 375 of them.

Then I added agents on top. An agent is like a team lead: the planner plans,
the reviewer checks, the marketing agent thinks about reach. The skills do the
actual work underneath. 72 agents, 375 skills, one system.

This repo is that system, cleaned up so anyone can use it.

## What is inside

- `SKILL.md` — the main skill. Start here.
- `skills-index.txt` — all 375 skills, grouped by the kind of work they do.
- `agents-index.txt` — the 72 agents and what each one is responsible for.
- `docs/how-it-works.md` — how a job flows through the system.
- `docs/bring-your-own-api.md` — how to plug in your own AI provider.

## Bring your own API

There are no API keys in this repo. None. You bring your own, from whichever
provider you already use:

- Google Gemini
- Anthropic Claude
- OpenAI (ChatGPT)
- xAI Grok
- OpenRouter (one key, many models)
- NVIDIA NIM
- Groq

Free tiers work fine for most of this. I run my own pages mostly on free
tokens, rotating between providers so nothing stops when one hits a limit.

See `docs/bring-your-own-api.md` for the setup. It takes two minutes.

## How I use it

1. I give one topic, like "Goku vs Saitama".
2. The marketing agent picks the angle — not "who wins", but a rule people
   can argue about in one line.
3. The planner turns it into a poster idea and a 25-second video structure.
4. The skills build it: real artwork, clean layout, captions, hashtags.
5. I approve, then it posts.

The rule I never break: original work only. Take the topic, never the copy.

## Who this is for

- Creators running pages who want a system, not random posts
- Anyone building with AI agents who wants skills that actually ship work
- People on a phone, with no budget, who still want professional output

## License

MIT. Use it, change it, make it yours. If it helps you grow, star the repo —
that is how other creators find it.

Built on a phone, mostly at night.

## Star this repo

If this saves you even one hour a week, tap the star button at the top.
Stars are how GitHub decides what shows up in people's feeds and trending
pages — your one tap is how other creators find this.

## Credit

Created by [@tabishchoudhary_0](https://instagram.com/tabishchoudhary_0) on Instagram.

## Setup

Works in Claude Code, OpenCode, Cursor, Gemini CLI, and any agent that
reads a markdown skill. Step-by-step guide: `docs/setup-guide.md`.

## Sponsor

Want to sponsor this project or work together?
DM on Instagram: [@tabishchoudhary_0](https://instagram.com/tabishchoudhary_0)
