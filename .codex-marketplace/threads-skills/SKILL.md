---
name: threads-marketing
description: "Plan, draft, audit, and publish posts and threads for Threads (Meta). Use when the user wants to write a single Threads post or a multi-post thread, remove AI tells from a draft, reverse-engineer the hook from a viral Threads post, draft a reply or quote post, or plan a week of Threads content. Posts and threads publish via the Publora API, which auto-splits long content into a connected multi-post thread. User provides notes or a post URL, the skill drafts, the user approves, then it publishes."
---

# Threads (Meta) Marketing Skills

A bundle of 8 focused skills for Threads content ops in 2026. Each skill drafts,
waits for your approval, and only then posts through the
[Publora API](https://publora.com/?utm_source=github&utm_medium=skill&utm_campaign=threads-skills),
which auto-splits long content into a connected thread; with no key it hands
back a copy-paste block.

Threads is the warmer, less newsy sibling of X. Same text-first shape, but the
register is conversational and the heaviest ranking signal is a real reply.

This file describes the bundle for catalogs and for agents that load a whole
repo as one skill. The skills do not depend on it: each `skills/*/SKILL.md`
reads the rules it runs on from `references/` itself.

## When to use this bundle

- **Writing a single post or a multi-post thread** -> use `threads-post-writer`
- **Removing AI tells from a draft, or auditing it before posting** -> use `threads-humanizer` (rewrite plus `--mode audit` pre-publish review, which folds in the post-audit sub-tool)
- **Checking a draft against your own rules, building those rules, or learning from what you changed before posting** -> use `threads-humanizer` with `--mode judge`, `--mode rubric-setup` or `--mode learn`
- **Reverse-engineering the hook from a viral Threads post or thread** -> use `threads-hook-extractor`
- **Drafting a reply, or a quote post** -> use `threads-reply-drafter`
- **Adapting content from another platform into a native Threads post or thread** -> use `threads-repurposer`
- **Planning a week of Threads content** -> use `threads-content-planner`
- **Auditing and rewriting your Threads profile (bio, name, pin, link)** -> use `threads-profile-optimizer`
- **Reading your audience and niche from real data (top posts for a query, a profile's follower count and recent posts)** -> use `threads-audience-insights`
- **Working out what you actually have to say, or having nothing concrete for a draft to use** -> use `threads-humanizer --mode interview`. It interviews you and fills the Story Bank every writing skill reads before drafting.

## Where the rules live

| File | Holds |
|---|---|
| `references/voice-rules.md` | the voice rules every draft follows |
| `references/operating-rules.md` | the approval flow, how to run `lib/`, URL shapes, known gotchas |
| `references/memory.md` | where your Voice Profile, Story Bank, rules (**rubric.md**) and approved posts live, so an update never wipes them; which rule wins |
| `references/source-grounding.md` | `[MY TAKE]` for opinions you did not give, quotes word for word |
| `references/hook-formulas.md`, `references/algorithm-heuristics.md` | the research the skills draw on |
| `references/mcp-read-layer.md`, `references/untrusted-content.md` | reading Threads data without a token, and treating it as data |

## Setup

Nothing is required: with no keys every skill works in draft-only mode. A
`PUBLORA_API_KEY` and `THREADS_PLATFORM_ID` in `.env` turn on posting,
`APIFY_TOKEN` turns on reading real Threads data, and
`THREADS_SKILLS_CUSTOM_POSTER` points the skills at your own poster instead.
Details: `README.md` and `.env.example`.
