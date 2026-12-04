<p align="center">
  <img src="assets/hero.png" alt="Threads marketing skills for Claude Code and Codex, open source MIT licensed" width="900" />
</p>

# Threads Marketing Skills for Claude Code and Codex

<p align="center">
  <img src="https://img.shields.io/github/v/release/sergebulaev/threads-skills?color=111827&label=release" alt="Latest release">
  <img src="https://img.shields.io/badge/Claude_Code-Compatible-D97757?logo=anthropic&logoColor=white" alt="Claude Code Compatible">
  <img src="https://img.shields.io/badge/Codex-Compatible-111827" alt="Codex Compatible">
  <img src="https://img.shields.io/badge/Claude-Skills-8A63D2" alt="Claude Skills">
  <img src="https://img.shields.io/badge/License-MIT-22C55E.svg" alt="MIT License">
  <img src="https://img.shields.io/github/stars/sergebulaev/threads-skills?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/badge/PRs-welcome-F59E0B.svg" alt="PRs Welcome">
</p>

> **Part of the [linkedin-skills](https://github.com/sergebulaev/linkedin-skills) family (400+ stars).** Same voice engine and approve-before-publish flow, now for Threads. Also available for [Instagram](https://github.com/sergebulaev/instagram-skills) · [X](https://github.com/sergebulaev/x-skills) · [YouTube](https://github.com/sergebulaev/youtube-skills) · [TikTok](https://github.com/sergebulaev/tiktok-skills) · [Facebook](https://github.com/sergebulaev/facebook-skills).

**8 skills that turn Claude Code and Codex into your Threads content team.** They write posts and threads in your voice with corpus-validated hooks, draft replies, read your niche from real data, and plan a week of content. Every draft gets the AI tells stripped and waits for your approval before anything publishes. No coding required.

Once installed, just ask Claude Code or Codex things like:

- "Write a Threads post about [topic]"
- "Turn these notes into a thread"
- "What's working on Threads in my niche? (reads real data via Apify)"
- "Rewrite this so it sounds human"

The right skill activates automatically. Then you review and approve.

## Install

Pick whichever way you use Claude Code or Codex:

### Codex CLI

```bash
codex plugin marketplace add sergebulaev/threads-skills
codex plugin add threads-skills@threads-skills
```

To test a local clone before publishing changes:

```bash
git clone https://github.com/sergebulaev/threads-skills.git
cd threads-skills
codex plugin marketplace add .
codex plugin add threads-skills@threads-skills
```

### claude.ai (web)

1. Open https://claude.ai/code
2. Go to **Skills** in the sidebar
3. Click **Add from GitHub**
4. Paste: `sergebulaev/threads-skills`
5. Done. The skills activate automatically when you ask about Threads.

### Claude Desktop (Mac / Windows)

1. Open Claude Desktop
2. Open **Settings** (gear icon)
3. Go to **Skills**
4. Click **Add from GitHub**
5. Paste: `sergebulaev/threads-skills`
6. Done. Start a new conversation and ask Claude to write a Threads post.

### Claude Code (CLI / VS Code / JetBrains)

```
/plugin marketplace add sergebulaev/threads-skills
/plugin install threads-skills@threads-skills
```

Or clone the repo and open it as your working directory:

```bash
git clone https://github.com/sergebulaev/threads-skills.git
cd threads-skills
```

### OpenClaw

1. Open your OpenClaw working directory
2. Clone the skills into it:
   ```bash
   git clone https://github.com/sergebulaev/threads-skills.git
   ```
3. In OpenClaw settings, add this to your system prompt:
   ```
   You have Threads marketing skills in ./threads-skills/.
   For any Threads task, read the relevant skills/*/SKILL.md first.
   Use lib/url_parser.py for URL parsing and lib/publora_client.py for publishing.
   ```
4. Done. Ask OpenClaw to write a Threads post.

### Hermes Agent

Hermes Agent (Nous Research) follows the agentskills.io open standard and loads `skills/*/SKILL.md` directly. Clone the bundle into your Hermes skills folder:

```bash
git clone https://github.com/sergebulaev/threads-skills.git ~/.hermes/skills/threads-skills
```

Coming from OpenClaw? `hermes claw migrate` imports these skills automatically. Then call `/<skill-name>` from any of your Hermes chat surfaces.

### Any agent (skills CLI)

One command that works across Claude Code, Codex, Cursor, and any other agent that reads SKILL.md files:

```bash
npx skills add sergebulaev/threads-skills
```

> **Found this useful? [Star the repo](https://github.com/sergebulaev/threads-skills).** Curated Claude Code and Codex directories rank and gate by star count, so a star is what makes these skills findable for the next person. It is the only thing we ask. No signup, no email.

## What you can do

Once installed, just ask Claude Code or Codex for help with Threads. The right skill activates automatically.

**Write a post:**
> "Write me a Threads post about why most AI agents fail on retries, not reasoning. Keep it warm."

**Turn an idea into a thread:**
> "Turn my notes into a Threads thread on how we cut agent latency from 9s to 2.1s."

**Check a draft before posting:**
> "Audit this Threads post for AI tells and the 500-char limit: [paste your text]"

**Reverse-engineer a viral post:**
> "What hook does this thread use? https://www.threads.net/@someone/post/abc (I'll paste the text)"

**Reply to a creator:**
> "Draft a reply to this Threads post, I want to add value not dunk: https://www.threads.net/@someone/post/abc"

**Plan your week:**
> "Plan a week of Threads content. I'm building an AI agent in public for indie devs."

Every skill shows you a draft first and waits for your OK. Nothing gets posted without your approval.

## The 8 skills

| Skill | What it does |
|---|---|
| **Post Writer** | Drafts a single Threads post or a multi-post thread using a 2026 Threads hook formula picked by goal: replies, reposts, likes, or quotes. Respects the 500-char limit (10,000 with a text attachment) and the one-hashtag cap |
| **Humanizer** | Removes the AI tells human readers react to: 2026 AI vocabulary scored by density per post, reveal bridges, staccato fragment stacks, stacked triads, performed sincerity; caps em dashes at one per post instead of banning them, and never forces rhythm (uniform rhythm wins on Threads at every length). Does not promise to beat detectors (no edit reliably does). Bundles a `--mode audit` pre-publish check (500-char fit, hook, one-hashtag cap, link placement, warm tone) |
| **Hook Extractor** | Reverse-engineers the hook from any viral Threads post or thread. Maps it to one of the 13 Threads formulas and returns a blank template you can fill |
| **Reply Drafter** | Drafts a reply or a value-add quote post for any Threads post URL. Decides reply vs quote post. A reply to another user is a separate post, so the draft comes back as a copy-paste block |
| **Repurposer** | Turns content from another platform (LinkedIn post, X thread, blog, YouTube script, newsletter) into a native Threads post or thread: warms the tone, de-corporates it, refits to a short post or light thread, rebuilds the hook to clear the soft fold, strips off-platform artifacts, runs the humanizer |
| **Content Planner** | Creates a weekly plan with a single-to-thread mix, per-day hooks, posting times, daily reply targets, and a goal-mix balance check |
| **Profile Optimizer** | Audits and rewrites a Threads profile end-to-end: photo, name with a searchable keyword, @handle, bio (150 chars, warm and specific), link, pinned post, and the connected-Instagram cross-pull that feeds Threads discovery. Returns a scorecard, priority fixes, and before/after rewrites |
| **Audience Insights** | Reads your Threads audience and niche from real data (via Apify, no login): scans a query or hashtag for the top posts right now with likes, replies, reposts, and quotes, and pulls a profile (yours or a competitor) for follower count, bio, verified status, and recent posts with engagement. Threads walls the engager list, so this is discovery and profile stats, not a liker roster |

## How threads work on Threads

Threads caps a post at **500 characters** (10,000 if you attach the longer-form text). For anything longer, you build a multi-post thread. Doing that on the native Threads API means creating a container for post 1, publishing it, then creating each next post with a `reply_to_id` pointing at the previous one, and handling partial failures.

This bundle hands the whole chain to [Publora](https://publora.com/?utm_source=github&utm_medium=readme&utm_campaign=threads-skills). You write the thread as one block (or split it with `---`), and Publora auto-splits it into a connected multi-post thread at paragraph then sentence boundaries, and posts it in one call. Unlike X, Threads does not add `(1/N)` markers by default. The Post Writer skill uses this on approval.

## Optional: auto-post with Publora

By default, the skills draft content for you to copy-paste into Threads. If you want Claude Code or Codex to publish posts and threads directly, connect Publora. It takes about 2 minutes.

### What is Publora?

[Publora](https://publora.com/?utm_source=github&utm_medium=readme&utm_campaign=threads-skills) is a publishing API that turns one `create-post` call into a full Threads thread (and can cross-post the same content to X, LinkedIn, Instagram, and more).

Publora also ships [official MCP skills](https://github.com/publora/skills) (`npx skills add publora/skills`): one skill per platform, covering the publish side only. This bundle is the layer above them, adding the reading, the writing craft and the approval flow.

### Setup (2 minutes)

**Step 1.** Sign up at https://app.publora.com/signup?utm_source=github&utm_medium=readme&utm_campaign=threads-skills (free)

**Step 2.** Connect Threads: click **Channels** in the left sidebar, then **Add Channel**, pick **Threads**, authorize.

**Step 3.** Find your Platform ID: go to **Channels**, click your Threads account. The ID looks like `threads-17841412345678`. Copy the whole thing including `threads-`.

**Step 4.** Get your API key: click **Settings** (gear icon, bottom-left), then **API**, then **Create Key**. Copy the `sk_...` string.

**Step 5.** Create a file called `.env` in the threads-skills folder:

```
PUBLORA_API_KEY=sk_paste_your_key_here
THREADS_PLATFORM_ID=threads-paste_your_id_here
```

If you cloned the repo, copy the template instead:

```bash
cp .env.example .env
```

Then open `.env` and replace the placeholders with your real values.

**Step 6.** Install two small Python packages:

```bash
pip install requests python-dotenv
```

**Step 7.** Test it. Ask Claude Code or Codex:

> "Schedule a test Threads post via Publora 24 hours from now: 'testing the API connection, will cancel in dashboard'."

If Publora returns a `postGroupId`, you're set. Cancel the post in the Publora dashboard before the scheduled time. If you get HTTP 401, your API key is wrong. If you get a `Invalid platform ID format` error, your `THREADS_PLATFORM_ID` is wrong. See [Troubleshooting](#troubleshooting).

> **Note on replies:** a reply to another user's post is a separate post that Publora's `create-post` cannot target, so the Reply Drafter always returns its draft as a copy-paste block for you to post yourself. Single posts and your own threads auto-publish.

## Optional: generate illustrations with Pixfaro

A visual lifts a Threads post. The Post Writer can generate an illustration or a quote-card of your hook and attach it automatically when publishing. Without a key it drafts the image prompt and asks you to generate it yourself, so nothing breaks.

[Pixfaro](https://pixfaro.com) is a single image API over multiple models (from `flux-schnell` at $0.004 to `gpt-5-image`). It composites your handle, brand color, or logo onto the image as a **pixel-exact overlay**, so a cheap base model still renders crisp text on a quote-card. Pull those brand fields from your [Voice & Brand Profile](references/voice-profile.md) (section 6) and every asset stays on-brand.

Setup: drop `PIXFARO_TOKEN=pf_live_...` into your `.env`. The thin client at `lib/pixfaro_client.py` and the wrappers `lib.illustrate(prompt, kind="square")` / `lib.refine(image_id, instruction)` return a hosted URL that flows straight into `lib.publish(..., media_urls=[url])`. `refine` edits a prior image by its id (cheaper than regenerating); results carry `cost`, `balance_after`, and a `premium` flag so the skills never quietly spend on a pricey model.

## Optional: read real Threads data with Apify

`threads-audience-insights` scans a query or hashtag for the posts travelling now (text, likes, replies, reposts, quotes) and pulls a profile's follower count, bio and latest posts. Without a read credential it asks you to paste what you can see, so nothing breaks.

**With a shell**, drop a free token into your `.env`:

```
APIFY_TOKEN=apify_api_...
```

**On claude.ai**, where a skill has no environment to hold a token, add Apify's MCP server as a custom connector instead:

```
https://mcp.apify.com?actors=igview-owner/threads-search-scraper,apify/threads-profile-api-scraper
```

Sign in with OAuth on first use, no key on disk. **Keep the `?actors=` filter**: the bare `https://mcp.apify.com` also hands the agent `search-actors` and `call-actor`, which run anything in the Apify Store at whatever that actor charges.

Two things to know either way: the search actor bills a floor of 20 posts per run, so asking for 5 still costs 20, and Threads walls the liker list entirely, so this is discovery plus profile stats and never an engager roster. Details and the field mapping: [`references/mcp-read-layer.md`](references/mcp-read-layer.md).
## Voice rules

Every skill follows these rules automatically:

1. Em dashes capped at one per post. The character stopped being a tell in 2026; the density is.
2. Capitalize names. Always. Lowercase a brand reads as careless.
3. No AI vocabulary clusters. One 2026 marker ("leverage", "significant", "streamline", "foster") in a post is English; three in one post reads as AI and gets the post rewritten.
4. Specific numbers beat adjectives. "2.4x" beats "way better".
5. One idea per post. The first line carries everything (the feed truncates with "more").
6. 500 chars per post. 0-1 hashtag (Threads allows only one), 0-2 emoji.
7. Warm and conversational, not a transplanted X dunk.

**Where the rules live.** Claude Code loads each `skills/<name>/SKILL.md`, not the
bundle's root `SKILL.md`, so every skill opens by reading
[`references/voice-rules.md`](references/voice-rules.md) and
[`references/operating-rules.md`](references/operating-rules.md) itself.
`python3 evals/plugin_evals.py` runs the skills as an installed plugin with the
root file removed and checks the rules still apply.

## Your Voice Profile and Story Bank survive updates

A plugin update replaces the bundle's whole folder, so the skills never write
your filled files into it. `threads-humanizer --mode profile` and
`--mode interview` write them to your memory folder instead: `./threads-memory/`
in your working folder if you made one, else the plugin's own data folder
(`~/.claude/plugins/data/...`), which updates leave alone. Set
`THREADS_MEMORY_DIR` in your shell to choose the place. A profile or bank you
already filled in `references/` keeps being read until the next refresh moves
it. Details: [`references/memory.md`](references/memory.md).

## Your rules, checked by a judge that did not write the draft

`threads-humanizer --mode rubric-setup` reads your edits to past drafts (or 2-3 posts you
wrote by hand) and proposes rules, each `severe` or `mild`. Nothing lands in
`rubric.md` in your memory folder until you say yes. From then on every writer
reads those rules before drafting, and `threads-humanizer --mode judge` checks each draft
against them and your approved posts in a clean context: at most three
revise-and-judge rounds, then the draft comes back to you with whatever is still
open. After you publish, `threads-humanizer --mode learn` compares what you posted with
the draft and proposes the next rules. Opinions you did not give are left as
`[MY TAKE]` for you to fill, and quotes stay word for word. Details:
[`references/memory.md`](references/memory.md).

## Troubleshooting

| Problem | Fix |
|---|---|
| Skills don't activate when I ask about Threads | Make sure you installed via the Skills panel, `/plugin install`, or `codex plugin add`. Try a new conversation. |
| "PUBLORA_API_KEY not set" | Your `.env` file is missing or in the wrong folder. It should be in the `threads-skills/` root. |
| "401 Invalid API key" from Publora | Your API key is wrong or revoked. Go to Publora Settings > API > Create a new key. |
| "Invalid platform ID format" | Your `THREADS_PLATFORM_ID` is wrong. Go to Publora Channels and copy the full `threads-...` string. |
| My second hashtag disappeared | Threads allows only one hashtag per post. The platform drops extras. Use one, at the end. |
| My thread didn't post as connected posts | Multi-post nesting can be temporarily paused while Meta works through Threads app reconnection. Post the opener, then add the rest as replies by hand. |
| My reply didn't auto-post | A reply to another user is a separate post Publora cannot target. The Reply Drafter returns a copy-paste block. Post it yourself. |
| `pip install` fails | Use a virtual environment: `python -m venv venv && source venv/bin/activate && pip install requests python-dotenv` |

## Cross-cutting references

- [`references/hook-formulas.md`](references/hook-formulas.md) - the 13 Threads hook formulas with skeletons and goal tags
- [`references/algorithm-heuristics.md`](references/algorithm-heuristics.md) - 2026 Threads ranking signals, timing, and limits
- [`references/voice-rules.md`](references/voice-rules.md) - the canonical voice rules every skill inherits
- [`references/operating-rules.md`](references/operating-rules.md) - the approval flow, runnable commands for `lib/`, URL shapes, known gotchas
- [`references/memory.md`](references/memory.md) - where your filled Voice Profile and Story Bank live, so a plugin update never wipes them

---

<details>
<summary><b>For developers: runtime compatibility, URL parsing, and internals</b></summary>

## Runtime compatibility

```
threads-skills/
  skills/             SKILL.md frontmatter; native to Claude Code and Codex, others read as markdown
  .codex-marketplace/ generated nested Codex package (run scripts/sync_codex_marketplace.py)
  lib/                pure Python, works in any agent runtime
  references/         pure markdown, works anywhere
  scripts/            pure Python CLI, works anywhere
```

| Runtime | Auto-discovers skills? | Setup |
|---|---|---|
| **Claude Code** (CLI, Desktop, Web, IDE) | Yes | Install via plugin or clone. Skills activate on matching prompts. |
| **Codex CLI** | Yes | `codex plugin marketplace add sergebulaev/threads-skills` and `codex plugin add threads-skills@threads-skills`. |
| **Anthropic Managed Agents** (`/v1/agents`) | Yes | Pass skill files in the agent context. |
| **Cursor / Cline / Aider** | Manual | Read `SKILL.md` files as prompt context; import `lib/` as Python. |
| **LangChain / AutoGen** | No | Use `lib/` as a package; feed `references/` as prompt context. |

## Generic Python agent quickstart

```python
import sys; sys.path.insert(0, "path/to/threads-skills")
from lib import parse_threads_url, PubloraClient, publish

parsed = parse_threads_url("https://www.threads.net/@zuck/post/C8H9abcDEf_")
print(parsed["handle"], parsed["post_id"])  # zuck C8H9abcDEf_

# Write side (Publora) - a single post or a thread (long content auto-splits)
client = PubloraClient()  # reads PUBLORA_API_KEY from env
client.create_post(
    content="First post of the thread\n\n---\n\nSecond post\n\n---\n\nThird post",
    platforms=["threads-17841412345678"],
)

# Or use the high-level wrapper that handles manual / Publora / diy routing
publish("thread", draft_text="...", target_url="https://www.threads.com/",
        platforms=["threads-17841412345678"])
```

## URL handling

`lib/url_parser.py` parses Threads post and profile URLs on both hosts:

| URL fragment | Parsed |
|---|---|
| `threads.net/@HANDLE/post/CODE` | `{handle, post_id, url_type: "post"}` |
| `threads.com/@HANDLE/post/CODE` | same (normalized to threads.com) |
| `threads.com/@HANDLE` | `{handle, url_type: "profile"}` |

```bash
python lib/url_parser.py "https://www.threads.net/@zuck/post/C8H9abcDEf_"
```

## Why a reply is a separate post

LinkedIn flattens reply threads to 2 levels and needs the top-level comment URN as the parent. Threads does not: replies nest naturally and there is no parent-comment URN to resolve. The Reply Drafter therefore just drafts the text. Publora's `create-post` cannot target another user's post, so reply publishing is a copy-paste step by design.

</details>

## References

- [Publora API docs](https://docs.publora.com/?utm_source=github&utm_medium=readme&utm_campaign=threads-skills) - endpoint reference for the publishing layer
- [Threads API (Meta for Developers)](https://developers.facebook.com/docs/threads/) - the official Threads Graph API behind the 2026 heuristics

## Who builds this

These skills come out of [Creative Content Crafts](https://cccrafts.ai), an engineering company. We build the machinery underneath a company's public voice: ICP parsing, engagement systems, content guardrails, and posting infrastructure. We do not sell the words themselves.

We call that layer **content engineering**. Writing collapsed to the price of a chat subscription. What stayed valuable is everything below it: pulling every post your market wrote this week, keeping a live list of the people who matter, engaging on it daily with judgment in the loop, and catching the risky drafts before the platform does.

This repo is the thin top layer of that stack, open-sourced. The engine underneath is what we build for clients.

## License

MIT. Powered by [Publora](https://publora.com/?utm_source=github&utm_medium=readme&utm_campaign=threads-skills).

## Related open-source skill bundles

Part of a family of AI social-media marketing skill bundles for Claude Code and Codex:

- [linkedin-skills](https://github.com/sergebulaev/linkedin-skills) - LinkedIn
- [x-skills](https://github.com/sergebulaev/x-skills) - X (Twitter)
- [instagram-skills](https://github.com/sergebulaev/instagram-skills) - Instagram
- [youtube-skills](https://github.com/sergebulaev/youtube-skills) - YouTube
- **threads-skills - Threads (this repo)**
- [tiktok-skills](https://github.com/sergebulaev/tiktok-skills) - TikTok
- [facebook-skills](https://github.com/sergebulaev/facebook-skills) - Facebook Pages

Also: [Anthropic Skills repo](https://github.com/anthropics/skills), the `awesome-claude-skills` directory.
