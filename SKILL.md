---
name: creator-skill-system
description: A creator operating system — 72 agents managing 375 skills for posters, short videos, captions, SEO and research. Bring your own API key from any provider (Gemini, Claude, ChatGPT, Grok, OpenRouter, NVIDIA, Groq).
---

# Creator Skill System — Free to All

One system for running content pages end to end. Agents decide, skills execute,
you approve.

## The idea in one line

Never start from zero. Every job follows the same flow:
**topic → angle → plan → build → check → post.**

## Agents (the managers)

72 agents sit on top. You do not call all of them — the system picks the
right one for the job:

- **planner / architect** — breaks a big job into steps before anything is built
- **marketing-agent** — finds the angle people will comment on, not just watch
- **seo-specialist** — titles, descriptions, tags that search actually picks up
- **code-reviewer / security-reviewer** — checks work before it ships
- **build-error-resolver** — fixes what breaks
- **performance-optimizer** — makes it faster
- plus language and framework specialists (Python, Flutter, Rust, and more)

Full list: `agents-index.txt`.

## Skills (the workers)

375 skills underneath, grouped by work:

- **Design** — posters, thumbnails, banners, logos, photo editing
- **Video** — short-form editing, captions, voiceover, hooks, retention
- **Writing** — captions, scripts, SEO packs, research summaries
- **Marketing** — ad creative, A/B testing, analytics, ASO
- **AI media** — image and video generation workflows
- **Automation** — clipping, scheduling, publishing pipelines

Full list: `skills-index.txt`.

## Rules that keep it working

1. **Original only.** Take the topic, never copy the design, script or footage.
2. **Research first.** Post only what people are already debating today.
3. **Hook in 2 seconds.** First frame is the strongest frame. No intros.
4. **One-line answers.** Ask questions people can answer in one word.
5. **Series, not singles.** People follow a series; they forget a single post.
6. **Show before post.** Nothing goes live without the owner's approval.
7. **Free tokens first.** Rotate providers; pay only when free truly runs out.

## Bring your own API

This skill ships with no keys. Plug in your own from any provider —
Gemini, Claude, ChatGPT, Grok, OpenRouter, NVIDIA NIM, or Groq.
Setup: `docs/bring-your-own-api.md`.

## Example

Topic: "Goku vs Saitama"
- marketing-agent: angle is a rule, not a fight — "1 punch vs 3 minutes,
  who survives?"
- planner: poster first (comments), 25s video second (reach), series Day 1/10
- skills build: real fan art, clean layout, caption asking for one word
- result: debate in the comments, follow for Part 2
## Video production spec (mandatory, no shortcuts)

A video made with this system MUST have all of these. If any one is missing, it is not finished:

1. **Voiceover** — a real spoken voice reading the script, loud and clear (about -14 LUFS). Never a silent video. Never text-only.
2. **Real moving clips** — actual video footage, a new visual every 1-1.5 seconds. NEVER one photo with zoom/pan animation. NEVER a slideshow. If a clip does not move, replace it.
3. **Hook in first 2 seconds** — most shocking line + strongest visual first, no intro, no title card opening.
4. **Length 25-30 seconds**, script 65-80 words. Best fact by 5 seconds.
5. **Captions** — 1-2 words at a time, huge bold white, key words yellow, screen center, synced to the voice.
6. **Music** — copyright-free track, fresh every video, volume LOW under the voice. Sound effects on reveals and twists.
7. **Quality check before delivery** — verify every clip actually moves, faces fully in frame, voice present on the whole video, captions spelled right. Fail = rebuild, do not deliver.

## Poster spec

1080x1350, full-bleed real artwork (never AI-generated pictures), huge character face, centered title on bottom gradient, one red keyword phrase, grey caps subline, brand marks.

## Caption spec

First line mirrors the poster title. Then the debate angle, then a comment question people can answer in one word. Picture credit line. Max 5 hashtags, brand tag last.
