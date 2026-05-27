---
name: carousel-creator
description: "Create high-impact Instagram carousel posts with AI-generated branded slides. Use when: (1) user says /carousel or 'create a carousel', (2) user provides a topic, YouTube transcript, or lead magnet and wants it turned into a carousel, (3) user wants to generate branded carousel slides for Instagram, (4) user has existing video clips and wants a video carousel with branded text overlays, (5) user says 'top repos this week/month' or 'trending GitHub repos' or provides a github.com repo URL. Handles: content writing, GitHub trending/repo analysis, image generation via Nano Banana Pro, text overlay rendering, video overlay burning via FFmpeg, and final slide output."
allowed-tools: Bash, Read, Write, Edit, WebSearch, WebFetch, Glob, Grep, Task
metadata:
  argument-hint: "topic, YouTube transcript, lead magnet reference, GitHub repo URL, or 'top repos this week'"
  user-invocable: true
---

# Carousel Creator

Create branded Instagram carousel posts from topics, YouTube transcripts, or lead magnets.

## Workflow

1. **Parse input** — identify source type and extract content
2. **Select style** — photo overlay or alternating solid
3. **Select framework** — choose carousel blueprint
4. **Write slides** — slide-by-slide copy following the rules
5. **Generate carousel JSON** — structured spec for the renderer
6. **Render slides** — run appropriate renderer
7. **Present results** — show URLs, ask for review

## Step 1: Parse Input

Determine input type:

- **Topic/idea**: Short phrase → research with WebSearch first
- **YouTube video URL**: Fetch transcript, then analyze → see "YouTube Transcript Extraction" below
- **YouTube transcript** (pasted): Long text → extract key insights, story, framework
- **Lead magnet**: User references an existing lead magnet → carousel promotes it
- **GitHub trending** ("top repos this week", "top 5 repos", "trending AI repos"): Fetch GitHub trending → see "GitHub Source Mode" below
- **GitHub repo URL** (`github.com/owner/repo`): Analyze a specific repo → see "GitHub Source Mode" below

### YouTube Transcript Extraction

If user provides a YouTube URL, fetch the transcript:

```bash
pip install -q youtube-transcript-api 2>/dev/null
python3 -c "
from youtube_transcript_api import YouTubeTranscriptApi
transcript = YouTubeTranscriptApi.get_transcript('VIDEO_ID')
print(' '.join([t['text'] for t in transcript]))
"
```

No API key needed. If captions are disabled, ask user to paste the transcript.

### GitHub Source Mode

Triggers when: user says "top repos this week/month/day", "trending AI repos", "top 5 GitHub repos", or provides a `github.com/owner/repo` URL.

#### Mode A: GitHub Claude/Anthropic Repos (top N)

**Default source: GitHub topic search for Claude-specific repos** — not general GitHub trending. Duncan's ICP uses Claude as a tool; they want to feel ahead on Claude specifically, not track general dev activity.

**Primary fetch — Claude topic search (newest + most-starred):**

```python
import urllib.request, json

def fetch_github_topic(topic, sort="updated"):
    url = f"https://api.github.com/search/repositories?q=topic:{topic}&sort={sort}&order=desc&per_page=30"
    req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0", "Accept": "application/vnd.github+json"})
    return json.loads(urllib.request.urlopen(req).read().decode())

# Fetch from multiple Claude-related topics and deduplicate
claude_results = fetch_github_topic("claude-code")
anthropic_results = fetch_github_topic("anthropic")
claude_skills = fetch_github_topic("claude-skill")
```

If firecrawl MCP is available, prefer scraping these pages for richer descriptions:
- `firecrawl_scrape("https://github.com/topics/claude-code")`
- `firecrawl_scrape("https://github.com/topics/anthropic")`
- `firecrawl_scrape("https://github.com/topics/claude-skill")`

**Filter criteria — include repos that are:**
- Claude Code skills, plugins, utilities, or integrations
- MCP servers for Claude
- Tools built *with* or *for* Claude that a non-developer could use or appreciate
- Pushed/created within the last 7 days (for "this week" framing)

**Exclude:**
- Raw ML/research repos (training, fine-tuning, weights)
- Enterprise infra repos (monitoring, deployment pipelines)
- Repos with zero stars and no meaningful description
- Anthropic's own official repos (already known)

Pick top 5 by stars-in-last-7-days or recency. If topic search yields fewer than 5 strong picks, fall back to `github.com/trending?since=weekly` filtered to Claude/AI tools.

**Fallback — general GitHub trending (only if topic search thin):**
```python
url = "https://github.com/trending?since=weekly&spoken_language_code=en"
req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
html = urllib.request.urlopen(req).read().decode()
# Filter to Claude/Anthropic/AI-tool repos only
```

**Store repo data immediately after parsing** — you'll need it later for the ManyChat DM:
```python
repos = [
    {"rank": 5, "name": "repo-name", "owner": "owner", "url": "https://github.com/owner/repo", "description": "..."},
    # ... one entry per repo, ranked #5 down to #1
]
```

**Carousel structure for trending repos:**

| Slide | Content |
|-------|---------|
| 1 (cover) | Title hook — category + time frame. Photo bg via gen_cover.py. |
| 2 | Intro — "I track Claude Code repos so you don't have to. Here's what dropped this week." |
| 3-7 | One slide per repo (numbered #5 down to #1 — save the best for last) |
| 8 (CTA) | Lead magnet CTA — "Comment [KEYWORD] and I'll send you all [N] links" |

**Per-repo slide format:**
```
headline: "#3 — REPO NAME"
body: "What it does in one sentence.

Why it matters: one insight about why this changes something for Claude users.

Stars this week: 2,400"
accent_phrase: "repo name" (or the key capability)
```

**Hook formulas for Claude-specific repos:**
- "5 Claude Code tools that dropped this week"
- "I checked GitHub for Claude repos every day this week. These 5 are worth your time."
- "5 Claude tools people are building right now (most people missed #1)"
- "The Claude community just shipped these 5 things. Here's what they do."

Pick the hook that matches the actual repos found. If a single repo dominates, lead with it.

**Cover slide `topic_label`:** Always "CLAUDE CODE THIS WEEK" or "GITHUB THIS WEEK" — keep it specific.

#### Mode B: Single Repo Breakdown

**Step 1 — Fetch repo data:**

```python
import urllib.request

def fetch_page(url):
    req = urllib.request.Request(url, headers={'User-Agent': 'Mozilla/5.0'})
    return urllib.request.urlopen(req).read().decode('utf-8')

# Fetch repo main page
repo_html = fetch_page("https://github.com/OWNER/REPO")

# Fetch README
try:
    readme = fetch_page("https://raw.githubusercontent.com/OWNER/REPO/main/README.md")
except:
    try:
        readme = fetch_page("https://raw.githubusercontent.com/OWNER/REPO/master/README.md")
    except:
        readme = ""
```

If firecrawl MCP is available: `firecrawl_scrape("https://github.com/OWNER/REPO")` + `firecrawl_scrape("https://github.com/OWNER/REPO/blob/main/README.md")`.

Extract:
- **What it does** (from description + README intro)
- **Key features / capabilities** (3-5 bullets from README)
- **Who it's for** (developer tool? No-code? Any technical requirements?)
- **How to use it** (install command, basic usage)
- **Stars + forks + recent activity**
- **Any screenshots, demo GIFs, or live demo URLs** in the README (note each)

**Step 2 — Take screenshots BEFORE writing copy:**

Screenshots must be taken before slide copy is written. A slide with an image gets max 2 short sentences — decide the image assignment first, then write to fit.

Priority order (highest to lowest):
1. **Live demo URL** (e.g. `demo.tool.io`, `vercel.app`, `netlify.app`) — navigate and screenshot the actual product UI. **Dismiss any modals, welcome overlays, or empty states first** — if what you see is a modal or landing screen rather than the actual tool interface, interact past it or skip and use option 2 instead.
2. **Demo GIF/screenshot from README** — parse README for `![` tags; ignore badges (shields.io); download the most visually informative image
3. **GitHub repo page** — always take as credibility screenshot for slide 2

Before any screenshot: `mcp__playwright__browser_resize(width=700, height=500)` — landscape viewport (700×500) collapses GitHub's sidebar AND produces a wide-format image that fills the card width in the rendered slide. Portrait screenshots get height-constrained and appear narrow. Always use landscape ratio for GitHub repo screenshots.

Save all to: `output/screenshots/repo_NAME_[type].jpg`

**Assign screenshots to slides:**
- GitHub page screenshot → slide 2 (star count visible = credibility)
- Live demo UI screenshot → slide 4 (show the actual product in action)
- README diagram/architecture → slide 4 if no live demo available

**Step 3 — Write slide copy:**

Write copy AFTER screenshots are assigned. The copy pattern for every slide:

- **Headline**: Mixed case (sentence case), not ALL CAPS. State what it does or what changed — a verb phrase, not a label. "How Ruflo fixes it" not "HOW IT WORKS".
- **Body**: Max 2 short sentences on image slides. Up to 3-4 lines on text-only slides. Present tense, active voice. Name the outcome, not the feature. "Your context window never fills up" not "Ruflo manages context limits".
- **`bottom_summary`**: Required on every image slide and the final text slide before the CTA. One bold sentence stating the concrete outcome or tension. "They share memory. They coordinate. You just watch." Chase uses this on every slide — it's what makes the bottom feel punchy. The renderer positions it automatically below the image card with no overlap.
- **No external CTAs**: Never direct viewers to the repo's own site, install commands, or any third-party product within the carousel body. The carousel builds desire. The Build Room CTA converts it. The only action you ask for is our CTA on slide 8.
- **ICP language**: Speak to the pain — context windows filling up, restarting sessions, shipping slower than you want. Don't describe features; describe what stops being a problem.

**Carousel structure for single repo:**

Use the **Teardown** framework:

| Slide | Content | Image? | `bottom_summary`? |
|-------|---------|--------|-------------------|
| 1 (cover) | Hook — mixed_headline. The problem this repo solves or the tension it creates. | cover_image_path | no |
| 2 | "What is [Repo Name]?" — 2 sentences. Stat + one-line what it is. | GitHub page screenshot | yes — why it matters |
| 3 | The problem before — the bottleneck developers were hitting. | bg_text "1" (no image) | optional |
| 4 | How it fixes it — the key mechanism. 2 sentences max. | Live demo screenshot | yes — the concrete outcome |
| 5 | What actually changes — 3 outcome statements for the viewer. NOT features, NOT install steps. | bg_text "3" (no image) | optional |
| 6 | Who it's for / who it's NOT for. YES: / NO: format. | bg_text "?" (no image) | optional |
| 7 | The shift — "The developers using this are [outcome]." Paint the picture of the winner, not instructions. | no image | yes — forward-looking tension line |
| 8 (CTA) | Build Room CTA | — | no |

**Hook formulas for single repo:**
- "[RepoName] just made [painful task] irrelevant"
- "This open-source tool does what I used to pay $[X]/month for"
- "I spent 2 hours with [RepoName]. Here's what it actually does."
- "[RepoName] went from 0 to [N]K stars in [X] days. Here's why."
- "The [repo category] tool everyone is talking about — actually explained"

The hook must name the repo AND the outcome or tension. Never just name the repo alone.

#### GitHub Carousel Cover Slide

The cover slide uses a **photo background** generated by Nano Banana Pro. Run `gen_cover.py` to randomly pick a prompt and generate the image, then set `cover_image_path` on slide 1.

**Generate the cover image first (before writing the spec):**

```bash
cd /Users/YOUR_USERNAME/Desktop/The\ Build\ Room/Agentic\ Workflows/OpenClaw/CarouselCreator/output
cover_path=$(python3 gen_cover.py)
echo "Cover: $cover_path"
```

This randomly selects from the prompt library in `cover_prompts.json` and saves the image to `cover_options/`. The path printed to stdout is what goes in the spec.

**Mascot reference:** All prompts use a 3D photorealistic render of the Claude pixel-art mascot — terracotta/orange-brown, wide rectangular boxy body (wider than tall), two square black eye cutouts, small square side-ear appendages, two short rectangular legs. Always described as a solid physical 3D object with real material texture. Reference image: `~/.claude/skills/carousel-creator/references/claude-mascot-reference.png`.

**Context-aware prompt selection:** Don't always pick randomly. Match the prompt to the repo/topic:

| Context | Recommended prompts |
|---------|-------------------|
| Dev tools / coding (e.g. Ruflo, Claude Code) | `claude_human_desk`, `starburst_cityscape`, `claude_mascot_desk` |
| Lifestyle / personal brand | `claude_human_cafe`, `claude_human_street`, `claude_human_beach` |
| Launch / big announcement | `claude_human_rooftop`, `hand_starburst_rooftop`, `starburst_single_hero` |
| Aspirational / freedom | `claude_human_beach`, `hand_starburst_beach`, `claude_mascot_beach` |
| Abstract / any topic | `starburst_abstract`, `starburst_multi_dynamic`, `hand_starburst` |

To use a specific prompt:
```bash
python3 gen_cover.py claude_human_desk      # robot head at coding desk
python3 gen_cover.py starburst_abstract     # scattered starbursts, blue sky
python3 gen_cover.py hand_starburst_rooftop # hand + starburst, golden hour
python3 gen_cover.py --list                 # see all options
```

**Cover slide spec format:**
```json
{
  "number": 1,
  "bg_mode": "light_pop",
  "cover_image_path": "/path/to/generated/cover.jpg",
  "show_logo": false,
  "show_bookmark": true,
  "topic_label": "GITHUB THIS WEEK",
  "headline": "5 AI repos\nthat dropped\nthis week",
  "body": "",
  "accent_phrase": "this week"
}
```

**Renderer behavior when `cover_image_path` is set:**
- Photo fills the canvas full-bleed, cropped to center
- Dark overlay at 60 opacity for text legibility (keeps the photo bright)
- Headline renders in white with drop shadow
- `topic_label` renders in black, inline with the bookmark icon (not below it)
- "THE BUILD ROOM" logo is suppressed automatically
- Ghost `bg_text` is suppressed automatically
- No other changes needed — all other fields work normally

**Hook formula for cover:**
The cover hook names the category and the payoff. Sentence case, 3 lines max, no body text.

- "5 AI repos that dropped this week"
- "The most-starred AI repos this month"
- "I checked GitHub every day this week. Here's what's worth your time."
- "5 open-source tools that are quietly changing how people build with AI"

**Body slide format (per repo, trending mode):**

Each repo gets ONE slide:
- `bg_mode: "light_pop"`
- `show_bookmark: true`
- `headline`: `"#N: Repo Name"` — use `accent_phrase: "Repo Name"` to color the name orange
- `body`: What it does (1 sentence) + a concrete outcome or time-saved stat if applicable
- `bottom_summary`: The punchy one-liner about why it matters
- `image_path`: Screenshot of the repo page (take via Playwright MCP if available)
- `github_card`: `{"owner": "owner", "name": "repo-name", "description": "...", "language": "Python", "language_color": "#3572A5", "stars": "2.4k"}`

#### Layout Rules (Non-Negotiable)

These rules apply to ALL GitHub carousels — both Mode A (multi-repo) and Mode B (single repo). Violating these will break the rendered layout.

**`github_card` placement:**
- ONLY on slides with a `#N:` headline (e.g. "#3: ruflo"). The renderer's `_render_github_repo_layout` is hardcoded for short `#N:` titles.
- NEVER on intro slides ("What is X?"), body slides with 3+ sentences, or CTA slides. The card's fixed zone will collide with body text and overflow.

**Images + body text:**
- A slide with an `image_path` must have SHORT body text — max 2 short sentences. Any more and the image card pushes down over the text.
- If a slide needs 3+ sentences of body copy, remove `image_path` entirely and use `bg_text` for visual depth instead.
- Landscape screenshots (wider than tall) scale too large as image cards. Before screenshotting, resize the Playwright viewport to near-portrait (900×1100): `mcp__playwright__browser_resize(width=900, height=1100)` — then take the screenshot.

**`bottom_summary` + `image_path` on the same slide:**
- This is the standard pattern for image slides. Use both together — the renderer automatically reserves space below the image card for the summary. No overlap.
- `bottom_summary` renders as bold text + orange `>` arrow just above the progress bar.
- When `bottom_summary` is set on a slide with `image_path`, the image card shrinks to leave a 140px zone at the bottom for the summary. This is handled automatically — no spec changes needed.
- `bottom_summary` on text-only slides (no `image_path`) renders at the same position. Use it freely on any slide where a punchy one-liner adds impact.

**Single-repo vs multi-repo visual consistency:**
- Both modes use `light_pop` for all slides and `cover_image_path` on the cover.
- Both modes use `bg_text` ghost numbers/symbols for visual depth on text-only body slides.
- `github_card` is ONLY for the `#N:` per-repo slides in Mode A. Mode B (teardown) never uses `github_card`.
- `bottom_summary` is ONLY for Mode A per-repo slides. Mode B uses standard `body` prose.
- The cover slide in both modes uses `mixed_headline` with Chase-style hierarchy: label line (small), main word (large), italic value prop line (medium, orange `#FF6600`).

#### Screenshot Assets for Repo Carousels

**Priority order — use the highest-quality visual available:**

1. **Live demo / web UI** — if the README links to a live demo URL (e.g. `flo.ruv.io`, `vercel.app`, `netlify.app`, `demo.*`), navigate there via Playwright and screenshot the actual product. This is the strongest visual.

2. **Demo GIF or screenshot from README** — parse the README for `![` markdown image tags and `<img src=...>` tags. Ignore badge images (shields.io, img.shields.io) and logos. Pick the most visually informative image — usually a demo GIF, UI screenshot, or architecture diagram. Download it to `output/screenshots/repo_NAME_demo.jpg`.

3. **GitHub repo page** — always take as a fallback or for the "credibility" slide (star count, activity). Navigate and screenshot:
```
mcp__playwright__browser_navigate("https://github.com/OWNER/REPO")
mcp__playwright__browser_take_screenshot() → save to output/screenshots/repo_NAME.jpg
```

**Assign screenshots to slides by content match (standard pattern):**
- **Slide 2 ("What is X?")** → README hero/banner screenshot. Navigate to `github.com/OWNER/REPO#readme` and screenshot the top of the README — this captures the project banner image, star badge, and tagline. Much more visually compelling than the raw repo page.
- **Slide 4 ("How it works")** → Repo file structure screenshot. Navigate to `github.com/OWNER/REPO` (main code tab) and screenshot the file tree. Shows the architecture at a glance — agents, plugins, config folders communicate complexity without explaining it.
- Demo UI / live demo → use only if the app UI is genuinely compelling (not an empty state or modal). If it's a blank screen, skip it.
- README diagram / architecture → use as a fallback for slide 4 if the file tree isn't interesting.

**Save all screenshots to:** `output/screenshots/repo_NAME_[type].jpg`

**If Playwright MCP is not available:** use `image_path` with a direct image URL from the README instead (Pillow can fetch remote URLs), or omit `image_path` and rely on the `github_card` overlay alone.

### Content Analysis (for transcripts)

Extract from the transcript before writing slides:
1. **Main thesis** — single big idea (1 sentence)
2. **2-3 distinct angles** — different carousel topics, each a standalone teaching moment
3. **3-6 quotable moments per angle** — short, punchy phrases for slides
4. **Target audience pain point** — what problem does this solve?
5. **Emotional hook per angle** — the tension or feeling

**Present angles to user for approval before writing slides.** Ask which angle to use (or if they want multiple carousels).

Determine CTA mode:
- **GitHub trending/repo carousel** → CTA = lead magnet — "Comment [KEYWORD] and I'll send you all [N] links" (NOT Build Room — paid community doesn't fit the moment)
- **Lead magnet** → CTA = "Comment [KEYWORD] and I'll DM you [the thing]"
- **Everything else** → CTA = drive to Build Room (skool.com/buildroom)

**For GitHub carousels — pick a unique keyword:**
Read `~/.claude/skills/manychat/funnel-log.md` — this is the single shared keyword registry across ALL skills (carousel, LinkedIn, ManyChat). Extract every keyword in the Keyword column. Your chosen keyword must not appear anywhere in that list.

Pick a **random, memorable, unrelated word** — NOT a generic descriptor of the content. The word should be:
- Completely unrelated to the post topic (e.g. `WAFFLE`, `TORCH`, `MARBLE`, `SUMMIT`, `DELTA`)
- Easy to type in a comment
- One word, uppercase
- Not already in `funnel-log.md`

**Do NOT use** topic-adjacent words like `REPOS`, `TOOLS`, `CODE`, `GITHUB`, `AI` — these feel generic, get reused across posts, and cause ManyChat conflicts. Random words are unique by definition.

**The keyword does NOT go on the CTA slide.** GitHub carousels always use `cta_style: "save_share_follow"` on the final slide — the Chase-style save/share/follow layout. The keyword CTA lives in the caption only.

Display:
```
Carousel: {summary}
Style: {alternating_solid / photo_overlay}
Framework: {chosen framework}
CTA: {buildroom / lead_magnet — KEYWORD}
Slides: {count}
Est. cost: $0.00 (solid) or ${count * 0.13:.2f} (photo)
```

If `--count N` was specified: generate N independent slide copy sets on the same topic, each using a different hook angle and framework. Present all N sets for approval before rendering any. Label them "Option 1", "Option 2", etc.

## Step 2: Select Style

Two visual styles available:

| Style | Renderer | Cost | Best For |
|-------|----------|------|----------|
| **Photo overlay** | `scripts/generate_carousel.py` | ~$0.13/slide | Storytelling, personal brand, emotional impact |
| **Alternating solid** | `output/render_solid.py` | $0.00 | How-to guides, step-by-steps, informational, quick turnaround |
| **Video clips** | `scripts/generate_video_carousel.py` | $0.00 | User has existing video clips — burns branded text overlay onto each clip via FFmpeg |

**Alternating solid** uses bold Gotham typography on dark backgrounds (`#0A0A0A`/`#1A1A1A`/`#141414` variants) with neon green accent. No image generation needed. See `references/brand-style.md` for full color scheme and spec format.

**Photo overlay** uses AI-generated backgrounds with branded text overlays. Higher cost but more visual depth.

**Video clips** uses the user's existing MP4/MOV footage as the background. Same brand overlay (gradient + Gotham + neon green accent) burned onto each clip. No image generation cost. Requires `ffmpeg` (`brew install ffmpeg`).

Default to **alternating solid** for how-to/educational content. Use **photo overlay** for storytelling or when user specifically requests photos. Use **video clips** when the user provides existing footage.

**GitHub source carousels**: Default to **alternating solid** with a **photo cover** (generated via `gen_cover.py`). Run gen_cover.py first, capture the output path, and set it as `cover_image_path` on slide 1. Body slides use `light_pop`. The renderer handles overlay, white text, and drop shadow automatically — no extra fields needed.

## Step 3: Select Framework

Read references/carousel-frameworks.md for detailed blueprints. Choose ONE:

| Framework | Best For |
|-----------|----------|
| Checklist/Audit | Actionable lists, "X things you need" |
| Myth vs Fact | Challenging beliefs, contrarian takes |
| Before/After (Reframe) | Transformations, "generic vs specific" |
| Step-by-step | How-to guides, processes, systems |
| Teardown | Analyzing what works/doesn't, case studies |

## Step 4: Write Slides

### Hook First (Always)

Before writing any slides, lock the slide 1 hook. Read the hook vault:
```
/Users/YOUR_USERNAME/Documents/Obsidian Vault/05-Content/hook-swipe-file.md
```

Pick the pattern that fits the topic. Then write the hook using this formula:

**Mechanism + Outcome in one line.** The mechanism is the tool or system (Claude Code, the skill, the command). The outcome is the result or tension. Both must appear on slide 1 — not one or the other.

- Bad: "Your AI marketing team starts here" — no mechanism, no outcome
- Bad: "One Claude Code command" — mechanism only, no outcome or tension
- Good: "I went from 3 hours per post to 60 seconds with one Claude Code command" — transformation + mechanism, tells them exactly what they're getting by swiping

The hook tells the viewer what they will learn or get by swiping through. It is not a teaser. It is not a mystery. It names the result and the tool that delivers it.

**Hook is locked before body slides are written.** If the hook is weak, the carousel is dead regardless of slide quality.

---

Write **5-10 slides** depending on content depth. Read references/carousel-frameworks.md for slide-by-slide structure per framework.

- **Minimum 5** (cover + 3 body + CTA) — punchy takes, spicy reframes
- **Sweet spot 7-8** — most carousels land here
- **Maximum 10** — deep educational content, checklists, step-by-steps
- **Every slide earns its place or gets cut.** Never pad for length.

### Non-Negotiable Content Rules

1. **Hook (slide 1)**: ONE sentence, under 12 words. Names the mechanism (tool/system) AND the outcome or tension. Tells the viewer exactly what they get by swiping. No em dashes.
2. **Slide 2**: Credibility + roadmap. Preview structure. This slide matters almost as much as slide 1 (Instagram re-shows carousels from slide 2).
3. **Body slides**: ONE point per slide. Introduce problem → amplify pain → invalidate old method → give answer. Use "BUT" for tension.
4. **Second-to-last slide**: Recap or soft CTA ("Save this for later").
5. **Final slide**: Hard CTA based on mode.

### Writing Rules

- 6th grade reading level — Instagram rewards clarity, not complexity
- Specific > generic — not "AI tips" but "The 3-agent system that replaced my $4K/month VA"
- Speak from experience, not at people
- Short lines, one thought per line, no paragraphs
- **Double line break (`\n\n`) between every sentence in body copy** — no single `\n` between sentences, only between continuation lines within the same sentence
- Every word earns its place
- Mark ONE key phrase per slide for accent highlighting
  - Photo overlay: `{green}phrase{/green}` markers
  - Alternating solid: `accent_phrase` field in JSON spec
- Wrap italic lines in `*...*` markers (renders in Gotham Bold Italic)
- Use emoji (e.g., 👉) instead of unicode arrows — Gotham doesn't have arrow glyphs
- **For step-by-step or checklist content, use numbered lines**: prefix body lines with "1." "2." etc. — Claude should write checklist slides as numbered items, not prose paragraphs. Numbered items are more scannable on mobile and visually distinct.
- **Limit body text**: max 4-5 lines of body per slide. If you have more content, split into an additional slide. Dense prose paragraphs are the enemy of carousel readability.

### Copy Rules (Non-Negotiable)

- **"The Build Room"** — always capitalize the T. Never "the Build Room".
- **The Build Room is NOT free.** Never say "free community" or "join free."
- **The Build Room has 2,500+ members.** Use this number for social proof.
- **CTA slide says "Link in bio"** — never put the raw URL (skool.com/buildroom) on the slide itself.
- **Lead magnet CTA** → "Comment [KEYWORD] and I'll send it to you" (on slide + first line of caption)
- **Build Room CTA** → "Link in bio" on slide. URL goes in caption only, at the end (soft close, not a hook).
- **Build Room taglines** — pick ONE based on carousel context:
  - **"Whatever I build, you get."** — default. Universal, works for any topic. Insider access feel.
  - **"The exact systems to get 200K+ followers and turn them into buyers."** — use for growth/marketing/audience-building carousels.
  - **"The fastest way to build a highly profitable personal brand using AI."** — use for AI/automation/personal brand carousels.

## Step 5: Generate Carousel JSON

Create JSON at `/Users/YOUR_USERNAME/Desktop/The Build Room/Agentic Workflows/OpenClaw/CarouselCreator/output/carousel_spec.json`:

```json
{
  "title": "Internal reference title",
  "cta_mode": "buildroom",
  "cta_keyword": null,
  "cta_offer": null,
  "slides": [
    {
      "number": 1,
      "type": "cover",
      "shot_type": "establishing",
      "headline": "Hook under 10 words",
      "body": "",
      "green_accent": "key phrase",
      "library_image": "establishing/07_architecture_converging.jpg",
      "image_prompt": null
    },
    {
      "number": 2,
      "type": "body",
      "shot_type": "detail",
      "headline": "Slide headline",
      "body": "Body line 1\nBody line 2",
      "green_accent": "key phrase",
      "library_image": null,
      "image_prompt": "4:5. Detailed prompt for new generation..."
    },
    {
      "number": 7,
      "type": "cta",
      "shot_type": "character",
      "headline": "Want the full system?",
      "body": "Join the Build Room\nskool.com/buildroom",
      "green_accent": "skool.com/buildroom",
      "library_image": null,
      "image_prompt": "4:5. Character shot prompt..."
    }
  ]
}
```

- Set `library_image` to pull from library (free), `image_prompt` to generate new ($0.13)
- For `cta_mode: "lead_magnet"`, set `cta_keyword` and `cta_offer`

### Video Carousel JSON Spec

For video-background carousels, use `clip_path` instead of `library_image`/`image_prompt`. Save to `${SKILL_ROOT}/../output/video_carousel_spec.json`:

```json
{
  "title": "Internal reference title",
  "cta_mode": "buildroom",
  "cta_keyword": null,
  "cta_offer": null,
  "slides": [
    {
      "number": 1,
      "type": "cover",
      "clip_path": "/absolute/path/to/clip1.mp4",
      "headline": "Hook under 10 words",
      "body": "One-line payoff or sub-caption — always include, never leave empty",
      "green_accent": "key phrase"
    },
    {
      "number": 2,
      "type": "body",
      "clip_path": "/absolute/path/to/clip2.mp4",
      "headline": "Slide headline",
      "body": "Body line 1\nBody line 2",
      "green_accent": "key phrase"
    }
  ]
}
```

- `clip_path` can be a bare filename (e.g. `03_desk_working.mp4`) — the script resolves it from the B-roll library automatically. Absolute paths also work.
- **`body` is required on every slide, including the cover** — a single-line overlay looks thin. Use body for a sub-caption, payoff line, or supporting detail. Never leave body empty.
- Same text rules apply: headline ALL CAPS, body sentence case, one `green_accent` per slide
- Pre-trim clips before running — the script uses the full clip duration as-is
- The same clip can appear on multiple slides (different text per slide)
- No `shot_type`, `library_image`, or `image_prompt` fields needed
- Audio is always stripped — carousels play silent

### B-Roll Library

All clips live at:
```
/Users/YOUR_USERNAME/Desktop/The Build Room/Agentic Workflows/OpenClaw/b-roll/videos/
```

Always pick from this library for video carousels. Match clip mood to slide content:

| Mood / Context | Clips |
|---|---|
| Morning / indoor light | `01_morning_window.mp4`, `17_silhouette_window.mp4`, `84_reading_by_window.mp4` |
| Desk / laptop work | `03_desk_working.mp4`, `20_back_of_head_desk.mp4`, `22_laptop_hands_cafe.mp4`, `66_airport_gate_laptop.mp4`, `107_overhead_desk_working.mp4`, `114_hotel_suite_working.mp4` |
| Overhead / high angle | `107_overhead_desk_working.mp4`, `108_overhead_walking_street.mp4`, `109_high_angle_cafe_table.mp4`, `140_overhead_walking_marble.mp4`, `141_overhead_rooftop_pool.mp4` |
| Coffee / café | `04_coffee_shop_sitting.mp4`, `09_hand_coffee.mp4`, `70_making_coffee_kitchen.mp4`, `99_macro_coffee_texture.mp4`, `32_outdoor_cafe_terrace.mp4`, `59_wide_coffee_shop.mp4`, `139_cliffside_restaurant_terrace.mp4` |
| Phone / scrolling | `10_hand_phone_scroll.mp4`, `61_phone_call_walking.mp4`, `62_phone_call_sitting.mp4` |
| Writing / notebook | `11_hands_notebook.mp4`, `82_couch_reading.mp4` |
| Watch / time | `13_watch_wrist.mp4` |
| Leaning / relaxed | `06_leaning_wall.mp4`, `18_sitting_stairs.mp4`, `35_sitting_on_rocks.mp4` |
| City / urban streets | `46_wide_city_street_walking.mp4`, `47_wide_crosswalk.mp4`, `48_wide_plaza.mp4`, `78_evening_street_walk.mp4`, `15_shoulder_city_view.mp4`, `93_tele_street_approaching.mp4`, `144_low_wide_city_plaza_converging.mp4` |
| Architecture / cinematic wide | `148_reflection_glass_building.mp4`, `149_through_arch_wide.mp4`, `144_low_wide_city_plaza_converging.mp4`, `97_ultrawide_museum.mp4` |
| Rooftop / skyline | `49_wide_rooftop_city.mp4`, `79_rooftop_bar_evening.mp4`, `131_helicopter_pad_city.mp4` |
| Nature / outdoors | `26_coastal_path_walk.mp4`, `29_feet_sand.mp4`, `30_hillside_overlook.mp4`, `31_walking_trail_trees.mp4`, `33_standing_beach.mp4`, `37_shadow_pavement_sun.mp4`, `38_walking_into_sun.mp4`, `53_wide_open_field.mp4`, `54_wide_forest_path.mp4`, `85_morning_run_path.mp4` |
| Beach / coast | `51_wide_beach_walking.mp4`, `52_wide_coastal_cliff.mp4`, `57_wide_sunrise_silhouette.mp4`, `143_low_wide_beach_horizon.mp4`, `145_drone_beach_overhead.mp4`, `146_drone_coastal_cliff_behind.mp4`, `134_private_beach.mp4` |
| Luxury / aspirational | `113_hotel_suite_window.mp4`, `114_hotel_suite_working.mp4`, `116_pool_villa.mp4`, `117_first_class_seat.mp4`, `118_private_terminal.mp4`, `119_luxury_car_interior.mp4`, `128_yacht_bow_wide.mp4`, `130_private_jet_tarmac.mp4`, `136_infinity_pool_jungle.mp4`, `138_private_island_sunset.mp4` |
| Travel / airport | `65_airport_terminal_walk.mp4`, `67_plane_window_view.mp4`, `69_taxi_window.mp4`, `41_steering_wheel.mp4`, `137_coastal_drive_convertible.mp4` |
| Boardroom / professional | `122_boardroom.mp4`, `90_tele_conference_room.mp4`, `98_ultrawide_presentation.mp4`, `95_ultrawide_coworking.mp4` |
| Restaurant / bar / social | `74_restaurant_table.mp4`, `80_bar_sitting.mp4`, `110_fine_dining_table.mp4`, `112_cocktail_bar.mp4`, `129_gallery_opening.mp4` |
| Casual / everyday | `42_tying_sneaker.mp4`, `60_wide_staircase.mp4`, `88_post_workout_water.mp4`, `104_low_walking_boardwalk.mp4`, `106_low_getting_out_car.mp4` |
| Hotel / lobby | `89_tele_hotel_lobby.mp4`, `115_hotel_lobby_walking.mp4`, `96_ultrawide_hotel_room.mp4` |
| Market / street life | `91_tele_market_walk.mp4` |
| Cooking | `94_ultrawide_cooking_kitchen.mp4` |

**Strategy:** vary clips across slides for visual rhythm. Don't repeat the same clip on back-to-back slides. Use wider/atmospheric clips for cover and CTA slides; closer detail clips for body slides.

### Shot Type Per Slide Position

| Position | Shot Type | Notes |
|----------|-----------|-------|
| Slide 1 (cover) | `establishing` or `detail` | Dark, atmospheric, text-dominant. NOT a character shot by default. Use character only for personal story carousels. |
| Body slides | `establishing` or `detail` | Alternate for visual rhythm. No person. |
| Final CTA | `character` | Duncan's face — "here's who just taught you something." Uses Duncan.png reference. |

### Image Library System

**Before generating new images, check the library first.** Raw (no overlay) images are saved by shot type:

```
CarouselCreator/Reference/
├── character/       # Duncan portrait shots
├── establishing/    # Architecture, urban, atmospheric
├── detail/          # Close-ups, textures, objects
└── library.json     # Index with metadata (shot_type, mood, tags)
```

Each slide in the JSON spec can use either:
- `"image_prompt": "4:5. ..."` — generate a new image (costs $0.13)
- `"library_image": "establishing/07_architecture_converging.jpg"` — reuse from library (free)

**Strategy:**
- **Always generate fresh** for the CTA character shot (or pick from `character/` library if a good one exists)
- **Pull from library first** for body slides — establishing/detail shots are atmosphere, not content
- **Generate new** only when nothing in the library fits the carousel's mood

After generation, the script automatically saves raw (no overlay) images to the library for future reuse.

### Image Prompt Rules

Read references/brand-style.md for complete visual system. Key rules:
- Always prefix `4:5.`
- Dark, cinematic, moody — never bright or corporate
- `character`: describe pose, expression, lighting. Always include "man in his early 30s"
- `establishing`: architecture, urban, atmospheric — no people
- `detail`: close-up objects, textures, screens — shallow DoF
- Specify negative space for text: "negative space in [upper/center/lower] third"
- See references/brand-style.md for prompt templates per shot type

## Step 6: Render Slides

### Video Clips Style

No cost — $0.00. Requires `ffmpeg` (check with `which ffmpeg`; install via `brew install ffmpeg` if missing).

```bash
PROJECT_ROOT="/Users/YOUR_USERNAME/Desktop/The Build Room/Agentic Workflows/OpenClaw" \
CAROUSEL_ROOT="/Users/YOUR_USERNAME/Desktop/The Build Room/Agentic Workflows/OpenClaw/CarouselCreator" \
python3 "${SKILL_ROOT}/scripts/generate_video_carousel.py" "${SKILL_ROOT}/../output/video_carousel_spec.json"
```

The script:
1. Probes each clip's dimensions via `ffmpeg -i` stderr parsing (no ffprobe needed)
2. Generates a transparent text overlay PNG with multi-layer drop shadow for readability
3. Burns the overlay onto each clip via FFmpeg with: 0.9 brightness + vignette (edge darkening) + text composited on top
4. Saves processed MP4s to `output/video_slides/slide_XX.mp4` — audio stripped
5. Writes a manifest with local paths and file sizes to `output/video_slides/manifest.json`

**Visual treatment (locked in):**
- **0.9 brightness** — subtle dimming, not noticeable but takes the edge off highlights
- **Vignette (`angle=PI/4`)** — edges darken naturally, centre stays full brightness. Cinematic feel.
- **Drop shadow** — multi-layer (1–4px offset) behind all text. No backing band or gradient. Text floats cleanly on the footage.
- No full-frame gradient, no dark bands.

**Note:** The script saves locally only — Blotato upload happens in Step 8.

### Alternating Solid Style

No cost estimate needed — $0.00. Run:

```bash
cd "/Users/YOUR_USERNAME/Desktop/The Build Room/Agentic Workflows/OpenClaw/CarouselCreator/output"
PROJECT_ROOT="/Users/YOUR_USERNAME/Desktop/The Build Room/Agentic Workflows/OpenClaw" python3 render_solid.py carousel_spec.json
```

The `PROJECT_ROOT` env var is required so `render_solid.py` can find the upload module.

**Progress bar and swipe chevron are automatic** — baked into every slide. No JSON fields needed. Last slide gets no chevron (signals end). Progress bar shows `N/total` counter.

**Optional solid slide fields:**

| Field | Values | Effect |
|-------|--------|--------|
| `bg_mode` | `"dark"` \| `"light"` \| `"cover"` \| `"gradient"` | Background style. `"dark"` = `#0A0A0A`. `"light"` = `#1A1A1A` subtle variation. `"cover"` = `#141414` for first slide. `"gradient"` = subtle dark gradient, CTA slide with orange accent + pill button. |
| `show_logo` | `true` \| `false` | Draws THE BUILD ROOM brand lockup at top-left. Use on first and last slides. |
| `step_label` | `"STEP 1"` etc. | Small uppercase label above the headline. Works as a category tag too (e.g. `"FRAMEWORK"`, `"THE PROBLEM"`). |
| `cta_button` | `"Join The Build Room"` etc. | Renders an orange pill button below body text. Use on CTA slides (`gradient` bg_mode). |
| `topic_label` | `"INSTAGRAM GROWTH"` etc. | Small accent-colored category label above the headline. Use on cover slides only. |
| `stat_value` | `"127K"`, `"$4K"`, `"10 hrs"` | Triggers stat slide — renders as a massive centered number. Replaces headline/body. |
| `stat_label` | `"followers in 90 days"` | Sub-label below the stat value. Only used when `stat_value` is set. |
| `cta_button` | `"Join The Build Room"` | Renders an orange pill button on the slide. Use on CTA slide only. |

**GitHub carousel fields (new):**

| Field | Values | Effect |
|-------|--------|--------|
| `show_bookmark` | `true` | Orange bookmark icon top-left — Chase-inspired, encourages saves. Use on all light_pop slides in a GitHub carousel. |
| `github_card` | `{"owner": "...", "name": "...", "description": "...", "language": "...", "language_color": "#hex", "stars": "2.4k"}` | Floating white GitHub info card overlay on the screenshot. Mirrors how GitHub repo cards look. |
| `bottom_summary` | string | Bold one-liner + arrow just above the progress bar. Use for transformation hooks (time saved, cost replaced, star velocity). This is separate from `body` text. |
| `image_path` | file path | Screenshot of the repo page as a rounded card. Take via Playwright MCP. |

**Grid texture**: automatically applied on all `light_pop` slides — no field needed.

**Recommended solid carousel structure:**

| # | bg_mode | show_logo | topic_label | Notes |
|---|---------|-----------|-------------|-------|
| 1 (cover) | `light_pop` OR `cover` | `true` | Optional — category label | Light cover pops in feed preview. Gradient cover for dark aesthetic. |
| 2 | `dark` | — | — | Problem/contrast setup |
| 3 | `dark` | — | — | Insight or solution |
| 4 | `dark` | — | — | Step or detail |
| 5 (optional) | `dark` | — | — | Stat slide — use `stat_value` + `stat_label` for visual variety |
| N (CTA) | `gradient` | `true` | — | CTA with `cta_button` pill |

**Full light pop carousel:** Set all slides to `bg_mode: "light_pop"` for a fully warm, high-contrast carousel that stands out in a dark-dominated feed. Use orange for all accent phrases. Best for topics that are more accessible/personal vs. technical.

**light_pop composition rules:**
- Headlines: sentence case (not ALL CAPS), written as they should appear
- Use `image_path` field to embed a screenshot or photo as a rounded card — file path to a local image. For Claude Code content, screenshot your terminal, Claude's output, or the tool running. `image_position`: "top", "bottom" (default), or "center"
- Use `dark_card_text` field for the key insight of a carousel — renders as a dark rounded card floating on the cream background. Use for one slide only.
- `image_path` + `dark_card_text` can appear on the same slide: the dark card floats above the image zone

**Mixed mode:** Use `bg_mode: "light_pop"` for slide 1 (cover) only. The light cover is the thumbnail Instagram shows in feed — it will stop the scroll. Body slides stay dark.

### Photo Overlay Style

Show cost estimate first — only count slides that need NEW image generation (not library pulls). Then run:

```bash
PROJECT_ROOT="/Users/YOUR_USERNAME/Desktop/The Build Room/Agentic Workflows/OpenClaw" \
CAROUSEL_ROOT="/Users/YOUR_USERNAME/Desktop/The Build Room/Agentic Workflows/OpenClaw/CarouselCreator" \
python3 "${SKILL_ROOT}/scripts/generate_carousel.py" "${SKILL_ROOT}/../output/carousel_spec.json"
```

Both `PROJECT_ROOT` and `CAROUSEL_ROOT` env vars are required because the skill scripts run from `~/.claude/skills/`, not the project directory.

The script:
1. Checks library for slides with `library_image` set — uses those directly (free)
2. Generates new images for remaining slides (parallel, 5 workers, 2s stagger)
3. Applies branded text overlays to all slides
4. Saves raw (no overlay) images to the library for future reuse
5. Saves final composited slides to `output/slides/`

## Step 7: Present Results

Show all slide URLs in order, total cost, and ask:
1. Want to regenerate any specific slides?
2. Want to adjust any copy?
3. Ready to post?

## Step 7b: ManyChat Setup (GitHub carousels only)

After slides are approved, auto-invoke the ManyChat skill to wire the comment trigger.

**Generate the DM copy, then hand off to `/manychat`:**

```
Keyword: [CHOSEN_KEYWORD]
Content name: [N] AI Repos — [month/week]

Opening DM:
"Here are all [N] repos from the carousel 👇"
→ button: "Send the links"

Link DM (plain text — GitHub URLs render as tappable in Instagram DMs):
"Here you go:

1. [repo-name] — [one-line description]
   github.com/owner/repo-name

2. [repo-name] — [one-line description]
   github.com/owner/repo-name

[... all N repos ...]

I break down tools like these every week. The Build Room is where I go deep — link in bio if you want in."

Follow-up DM:
"Links still above ☝ Tap whenever you're ready."
```

**Pass to ManyChat skill:**
- Keyword: chosen keyword
- Content name: "[N] AI Repos — [Month YYYY]"
- Link 1 URL: first (highest-ranked) repo URL — label: "View on GitHub"
- Link 2 URL: second repo URL — label: "View on GitHub" (ManyChat buttons for top 2; rest in DM text)
- Custom DM copy: the full text above

The ManyChat skill handles browser automation, flow duplication, and logging to `funnel-log.md`.

## Step 8: Publish to Instagram and TikTok

When the user says "post this" or "ready to post":

### 1. Write Caption

- **No hashtags** unless user specifically requests them
- Fairly detailed — expand on the carousel content, don't just summarize slide titles
- Speak from experience, conversational tone
- **GitHub carousel CTA** → Caption opens with: "Comment [KEYWORD] and I'll DM you all [N] links." The CTA slide itself is always `cta_style: "save_share_follow"` (no keyword on the slide — keyword lives in caption only, same as Chase's approach). No Build Room mention in caption body — soft close only at the very end if at all.
- **Lead magnet CTA** → first sentence: "Comment [KEYWORD] and I'll send it to you", then content
- **Build Room CTA** → end of caption only. Close with "I break down systems like this inside The Build Room. [tagline]\n\nLink in bio."
- Build Room taglines (pick based on context):
  - "Whatever I build, you get." — default, universal
  - "The exact systems to get 200K+ followers and turn them into buyers." — growth/marketing carousels
  - "The fastest way to build a highly profitable personal brand using AI." — AI/personal brand carousels

### 2. Upload Slides to Blotato (Permanent URLs)

Temp URLs (kie.ai/redpandaai) expire — always re-upload from local files to Blotato permanent hosting.

**For image carousels** — re-upload from local JPGs:

```python
import base64, requests, os
from dotenv import load_dotenv
load_dotenv()
API_KEY = os.environ['BLOTATO_API_KEY']

hosted_urls = []
for i in range(1, slide_count + 1):
    path = f'CarouselCreator/output/slides/slide_{i:02d}.jpg'
    with open(path, 'rb') as f:
        b64 = base64.b64encode(f.read()).decode()
    resp = requests.post(
        'https://backend.blotato.com/v2/media',
        headers={'blotato-api-key': API_KEY, 'Content-Type': 'application/json'},
        json={'url': f'data:image/jpeg;base64,{b64}'},
        timeout=60
    )
    hosted_urls.append(resp.json()['url'])
```

**For video carousels** — upload from local MP4s (set timeout higher for large files):

```python
import base64, requests, os
from dotenv import load_dotenv
load_dotenv()
API_KEY = os.environ['BLOTATO_API_KEY']

hosted_urls = []
for i in range(1, slide_count + 1):
    path = f'CarouselCreator/output/video_slides/slide_{i:02d}.mp4'
    with open(path, 'rb') as f:
        b64 = base64.b64encode(f.read()).decode()
    resp = requests.post(
        'https://backend.blotato.com/v2/media',
        headers={'blotato-api-key': API_KEY, 'Content-Type': 'application/json'},
        json={'url': f'data:video/mp4;base64,{b64}'},
        timeout=120
    )
    hosted_urls.append(resp.json()['url'])
```

### 3. Post to Both Platforms

Post to Instagram and TikTok in sequence. Both use the same uploaded `hosted_urls`.

```python
import sys, time
sys.path.insert(0, 'repurpose')
from blotato import _call

# --- Instagram ---
ig_result = _call('blotato_create_post', {
    'accountId': '571',       # @YOUR_YOUTUBE_CHANNEL Instagram
    'platform': 'instagram',
    'text': caption,
    'mediaUrls': hosted_urls,
})
ig_post_id = ig_result['postSubmissionId']

# --- TikTok ---
tt_result = _call('blotato_create_post', {
    'accountId': '560',       # @YOUR_YOUTUBE_CHANNEL TikTok
    'platform': 'tiktok',
    'text': caption,
    'mediaUrls': hosted_urls,
    'privacyLevel': 'PUBLIC_TO_EVERYONE',
    'disabledComments': False,
    'disabledDuet': False,
    'disabledStitch': False,
    'isBrandedContent': False,
    'isYourBrand': False,
    'isAiGenerated': True,
})
tt_post_id = tt_result['postSubmissionId']
```

### 4. Poll for Status

Poll each platform every 15 seconds, max 6 attempts:

```python
def poll_post(post_id, label):
    for _ in range(6):
        time.sleep(15)
        result = _call('blotato_get_post_status', {'postSubmissionId': post_id})
        status = result.get('status')
        if status == 'published':
            print(f"{label} posted: {result.get('publicUrl')}")
            return result
        elif status == 'failed':
            print(f"{label} failed: {result.get('errorMessage')}")
            return result
    print(f"{label} timed out — check Blotato dashboard")
    return None

ig_status = poll_post(ig_post_id, 'Instagram')
tt_status = poll_post(tt_post_id, 'TikTok')
```

Return both public URLs when done.

## Flags

| Flag | Default | What it does |
|------|---------|-------------|
| `--count N` | 1 | Generate N different carousels on the same topic, each with a different hook angle and framework. All N versions presented for approval before any rendering begins. |
| `--slides N` | auto (5-10) | Target a specific slide count |
| `--cta "text"` | Build Room CTA | Custom CTA text for the final slide |

## Reference Files

- **references/brand-style.md** — Visual brand system, colors, typography, image prompt templates
- **references/carousel-frameworks.md** — Slide-by-slide frameworks, hook formulas, tension techniques
