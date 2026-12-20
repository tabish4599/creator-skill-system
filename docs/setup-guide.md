# Setup guide

Pick your AI tool. The setup is the same idea everywhere:
give the agent this skill, give it your own API key, start working.

## Claude Code

```bash
git clone https://github.com/tabish4599/creator-skill-system
mkdir -p ~/.claude/skills
cp creator-skill-system/SKILL.md ~/.claude/skills/creator-skill-system.md
claude
```

Then ask: "Use the creator skill system. Topic: Goku vs Saitama."

## OpenCode

```bash
git clone https://github.com/tabish4599/creator-skill-system
mkdir -p ~/.config/opencode/skills
cp creator-skill-system/SKILL.md ~/.config/opencode/skills/
opencode
```

OpenCode works with OpenRouter, NVIDIA, Groq and other providers —
add your key in its config as an environment variable reference,
never paste the key itself into a file you share.

## Cursor

1. Clone the repo into your project, or copy `SKILL.md` into `.cursor/rules/`
2. Open Cursor settings and add your API key (OpenAI, Anthropic, or your own)
3. Ask the agent to follow the skill for your topic

## Gemini CLI / ChatGPT / Grok

1. Open `SKILL.md` and paste it as the system instruction / custom instruction
2. Give one topic
3. The model follows the same flow: angle, plan, build, check

## Any other agent

If your tool reads a markdown skill or rules file, drop `SKILL.md` in.
If it only takes a prompt, paste the skill as the first message.
That is the whole trick — the skill is plain text on purpose.

## API key reminder

No keys are included here. Bring your own from Gemini, Claude, ChatGPT,
Grok, OpenRouter, NVIDIA, or Groq. Free tiers work.
See `bring-your-own-api.md`.
