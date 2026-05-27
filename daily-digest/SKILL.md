---
name: daily-digest
description: "Run a daily AI industry digest — aggregates news, company announcements, creator posts, Reddit/X discussions, and surfaces content opportunities. Use when Duncan says /daily-digest, 'what's new today', 'what happened in AI', 'morning briefing', 'what should I know today', 'catch me up on AI', or 'what's trending in AI'."
allowed-tools: Bash, WebSearch, WebFetch, Read, Write, AskUserQuestion
user-invocable: true
metadata:
  argument-hint: "/daily-digest [--today | --week | --days=N]"
---

# Daily Digest — AI Industry Briefing

Surfaces specific, concrete tool launches, feature releases, and workflow breakthroughs that Duncan can make a single piece of content about. No fluff, no debates, no corporate news.

---

## STEP 0: Parse Timeframe

Check the user's input for a timeframe flag:
- `--today` or `--days=1` → `DAYS=1` (last 24 hours)
- `--week` or `--days=7` → `DAYS=7`
- `--days=N` → `DAYS=N`
- No flag → `DAYS=2` (default: last 48 hours)

Also compute these variables for use in queries and dedup throughout the run:
- **TODAY_ISO** — today's date as `YYYY-MM-DD` (available from the system prompt context)
- **CUTOFF_ISO** — TODAY_ISO minus DAYS days (e.g., today=2026-05-10, DAYS=2 → `2026-05-08`)
- **DOW_NUM** — day of week as integer (1=Mon, 2=Tue, 3=Wed, 4=Thu, 5=Fri, 6=Sat, 7=Sun)

Display immediately before running any tools:

```
🗞️ Running your AI digest for the last {DAYS} day(s)...

Scanning: Reddit · X · YouTube · Tool releases · Creator demos
```

---

## STEP 1 + 2: Run Research In Parallel (CRITICAL FOR SPEED)

**FIRE ALL 16 TOOL CALLS IN ONE SINGLE MESSAGE — 1 Bash call + 15 WebSearch calls simultaneously (12 fixed + 1 competitor + 2 rotating). Do NOT split across multiple messages. Every call waits for nothing.**

**Tool call A** — Single Bash call combining last30days queries AND GitHub rising in parallel:

```bash
# ── last30days queries ──────────────────────────────────────────────────────
for dir in \
  "${CLAUDE_PLUGIN_ROOT:-}" \
  "$HOME/.claude/skills/last30days" \
  "$HOME/.agents/skills/last30days" \
  "$HOME/.codex/skills/last30days"; do
  [ -n "$dir" ] && [ -f "$dir/scripts/last30days.py" ] && SKILL_ROOT="$dir" && break
done

TMP1=$(mktemp) TMP2=$(mktemp) TMP3=$(mktemp)

if [ -n "${SKILL_ROOT:-}" ]; then
  python3 "${SKILL_ROOT}/scripts/last30days.py" "Claude Code new feature release workflow" --days={DAYS} --emit=compact > "$TMP1" 2>&1 &
  PID1=$!
  python3 "${SKILL_ROOT}/scripts/last30days.py" "Claude Code agentic workflow tool launch creator" --days={DAYS} --emit=compact > "$TMP2" 2>&1 &
  PID2=$!
else
  echo "WARN: last30days not found" > "$TMP1"
  echo "WARN: last30days not found" > "$TMP2"
  PID1="" PID2=""
fi

# ── Reddit hot posts (direct JSON API — real upvote signal) ──────────────────
# This replaces web search Reddit queries. Returns actual hot posts with scores.
# Score ≥ 150 is strong signal. Score ≥ 500 is high-signal for SIGNAL section.
echo "=== Reddit Hot Posts ==="
for sub in ClaudeAI ChatGPT SideProject indiehackers entrepreneur; do
  echo "--- r/$sub ---"
  curl -fsSL -H "User-Agent: daily-digest/1.0" \
    "https://www.reddit.com/r/${sub}/hot.json?limit=10" 2>/dev/null \
    | python3 -c "
import sys, json
try:
    data = json.load(sys.stdin)
    for post in data['data']['children']:
        p = post['data']
        score = p.get('score', 0)
        if score >= 150:
            title = p['title'][:120]
            url = 'https://reddit.com' + p['permalink']
            print(f'{score}up  {title}  |  {url}')
except Exception as e:
    print(f'WARN: {e}')
" 2>/dev/null || echo "WARN: r/$sub fetch failed"
done

# ── GitHub Trending (single source of truth) ──────────────────────────────────
# Runs ~/github-trending/github-trending-daily.sh which:
#   • Fetches top 10 repos (7-day window) + top 5 (30-day window)
#   • Tags AI/DEV repos, writes ~/github-trending/YYYY-MM-DD-trending.md
#   • That file is also what /ideation reads in Breaking News Mode
~/github-trending/github-trending-daily.sh 2>&1
TRENDING_FILE="$HOME/github-trending/$(date +%Y-%m-%d)-trending.md"
echo "=== GitHub Trending Report ==="
[ -f "$TRENDING_FILE" ] && cat "$TRENDING_FILE" || echo "WARN: trending file not found at $TRENDING_FILE"

# ── Claude Code Changelog (direct — first-to-know) ────────────────────────────
# Primary: GitHub Releases API (structured, per-version)
# Fallback: raw CHANGELOG.md (same data, human-readable)
echo "=== Claude Code Releases (github.com/anthropics/claude-code) ==="
RELEASES=$(curl -fsSL "https://api.github.com/repos/anthropics/claude-code/releases?per_page=5" 2>/dev/null)
if echo "$RELEASES" | python3 -c "import sys,json; r=json.load(sys.stdin); print(len(r))" 2>/dev/null | grep -q "^[1-9]"; then
  echo "$RELEASES" | python3 -c "
import sys, json
releases = json.load(sys.stdin)
for r in releases:
    print(f\"VERSION: {r.get('tag_name','')} | DATE: {r.get('published_at','')[:10]}\")
    body = r.get('body','').strip()
    print(body[:800] if body else '(no release notes)')
    print('---')
"
else
  # Fallback: fetch raw CHANGELOG.md
  echo "(releases API unavailable — fetching CHANGELOG.md directly)"
  curl -fsSL "https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md" 2>/dev/null | head -100 \
    || echo "WARN: Claude Code changelog not accessible"
fi

# ── HN Algolia API (real upvote scores, date-filtered — far better than web search) ──
# Catches new tool launches 12-24hrs before they hit Twitter/Reddit.
# Points ≥ 50 filters noise. Show HN tag targets creator launches specifically.
echo "=== HN Show HN (Algolia API) ==="
CUTOFF_EPOCH=$(python3 -c "import time,datetime; print(int((datetime.datetime.now()-datetime.timedelta(days={DAYS})).timestamp()))")
curl -fsSL "https://hn.algolia.com/api/v1/search?query=AI+agent+LLM+Claude+open+source+tool&tags=show_hn&numericFilters=created_at_i%3E${CUTOFF_EPOCH},points%3E50&hitsPerPage=15" 2>/dev/null \
  | python3 -c "
import sys, json
try:
    data = json.load(sys.stdin)
    for hit in sorted(data.get('hits', []), key=lambda h: h.get('points', 0), reverse=True):
        pts = hit.get('points', 0)
        title = hit.get('title', '')
        oid = hit.get('objectID', '')
        print(f'{pts}pts | {title} | https://news.ycombinator.com/item?id={oid}')
except Exception as e:
    print(f'WARN: {e}')
" 2>/dev/null || echo "WARN: HN Algolia API failed"

# Also fetch top Ask HN about AI tools (not just Show HN)
echo "=== HN Top AI discussions ==="
curl -fsSL "https://hn.algolia.com/api/v1/search?query=Claude+Code+agent+workflow&numericFilters=created_at_i%3E${CUTOFF_EPOCH},points%3E100&hitsPerPage=5" 2>/dev/null \
  | python3 -c "
import sys, json
try:
    data = json.load(sys.stdin)
    for hit in data.get('hits', []):
        pts = hit.get('points', 0)
        title = hit.get('title', '')
        oid = hit.get('objectID', '')
        print(f'{pts}pts | {title} | https://news.ycombinator.com/item?id={oid}')
except Exception as e:
    print(f'WARN: {e}')
" 2>/dev/null || echo "WARN: HN discussions fetch failed"

# ── Simon Willison's blog (RSS) — highest-signal individual blogger for Claude/AI ──
# He documents new features within hours of release, often with working code examples.
# If he wrote about it, it's worth knowing. Catch: his blog = first-to-know layer.
echo "=== Simon Willison (simonwillison.net) ==="
curl -fsSL "https://simonwillison.net/atom/entries/" 2>/dev/null \
  | python3 -c "
import sys, re
from datetime import datetime, timedelta, timezone
DAYS = {DAYS}
cutoff = datetime.now(timezone.utc) - timedelta(days=DAYS)
xml = sys.stdin.read()
entries = re.findall(r'<entry>(.*?)</entry>', xml, re.DOTALL)
for entry in entries[:30]:
    title_m = re.search(r'<title[^>]*>([^<]+)</title>', entry)
    link_m  = re.search(r'<link[^>]*href=\"([^\"]+)\"', entry)
    date_m  = re.search(r'<published>([^<]+)</published>', entry)
    if title_m and link_m and date_m:
        try:
            dt = datetime.fromisoformat(date_m.group(1).replace('Z', '+00:00'))
            if dt >= cutoff:
                print(f'{dt.strftime(\"%Y-%m-%d\")} | {title_m.group(1).strip()} | {link_m.group(1)}')
        except:
            pass
" 2>/dev/null || echo "WARN: simonwillison.net RSS failed"

# ── GitHub new repos from key orgs (catches Hermes-style drops at source) ─────
# anthropics, openai, google-deepmind publish new tools/models as public repos.
# This catches them within hours of release — before Twitter, before Reddit.
echo "=== New GitHub repos from key orgs ==="
CUTOFF_ISO_BASH={CUTOFF_ISO}
for org in anthropics openai google-deepmind mistralai; do
  echo "--- $org ---"
  curl -fsSL "https://api.github.com/orgs/${org}/repos?sort=created&direction=desc&per_page=10" 2>/dev/null \
    | python3 -c "
import sys, json
org = '${org}'
cutoff = '${CUTOFF_ISO_BASH}'
try:
    repos = json.load(sys.stdin)
    for r in repos:
        created = r.get('created_at', '')[:10]
        if created >= cutoff:
            stars = r.get('stargazers_count', 0)
            desc = r.get('description') or ''
            print(f'{created} | {org}/{r[\"name\"]} | ★{stars} | {desc[:80]} | {r[\"html_url\"]}')
except Exception as e:
    print(f'WARN: {e}')
" 2>/dev/null || echo "WARN: $org fetch failed"
done

# ── Anthropic News (date-gated — only articles within the DAYS window) ────────
# Scrapes anthropic.com/news and returns only headlines published within DAYS days.
# Outputs nothing if page has no recent articles, preventing stale Apr/Mar news.
echo "=== Anthropic News (anthropic.com/news, last {DAYS} days) ==="
CUTOFF_EPOCH=$(python3 -c "import time,datetime; print(int((datetime.datetime.now()-datetime.timedelta(days={DAYS})).timestamp()))")
curl -fsSL "https://www.anthropic.com/news" 2>/dev/null \
  | python3 -c "
import sys, re
from datetime import datetime, timedelta
DAYS = {DAYS}
cutoff = datetime.now() - timedelta(days=DAYS)

html = sys.stdin.read()
html = re.sub(r'<script[^>]*>.*?</script>', ' ', html, flags=re.DOTALL)
html = re.sub(r'<style[^>]*>.*?</style>',  ' ', html, flags=re.DOTALL)

# Extract (date, title) pairs: look for date strings adjacent to anchor/heading text
month_pat = r'(?:Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec)[a-z]*\.?\s+\d{1,2},?\s+20\d{2}'
date_matches = list(re.finditer(month_pat, html, re.IGNORECASE))

results = []
for m in date_matches:
    raw = re.sub(r'\s+', ' ', m.group()).strip()
    try:
        dt = datetime.strptime(raw, '%b %d, %Y')
    except:
        try: dt = datetime.strptime(raw, '%B %d, %Y')
        except: continue
    if dt < cutoff:
        continue
    # Grab 600 chars before the date to find the headline
    window = html[max(0, m.start()-600):m.start()]
    # Strip tags, collapse whitespace
    text = re.sub(r'<[^>]+>', ' ', window)
    text = re.sub(r'\s+', ' ', text).strip()
    # Last 120 chars often contain the article title
    snippet = text[-150:].strip()
    if snippet:
        results.append((dt, raw, snippet))

if not results:
    print('(no Anthropic articles in the last ' + str(DAYS) + ' days)')
else:
    results.sort(key=lambda x: x[0], reverse=True)
    seen = set()
    for dt, ds, snippet in results:
        key = ds.strip()
        if key not in seen:
            seen.add(key)
            print(f'[{ds}] {snippet}')
" 2>/dev/null || echo "WARN: Anthropic news fetch failed"

# Wait for last30days
wait

# ── Output ───────────────────────────────────────────────────────────────────
echo "=== QUERY 1: Claude Code features ==="
cat "$TMP1"
echo "=== QUERY 2: AI tool launches ==="
cat "$TMP2"

rm -f "$TMP1" "$TMP2" "$TMP3"
```

Use timeout **300000ms** (5 minutes).

**Tool calls B–N** — 13 WebSearches, all fired in the same message as Tool call A.

**IMPORTANT — date anchoring:** Replace `{CUTOFF_ISO}` with the actual computed date before firing. All queries use `after:{CUTOFF_ISO}` to force recency and prevent search engines returning the same cached monthly results every day. Never use `{current month} {current year}` alone — it returns the same popular articles regardless of date.

1. `Claude Code new command OR slash command OR flag OR feature OR skill OR plugin after:{CUTOFF_ISO}`
2. `Anthropic announcement OR partnership OR deal OR collaboration OR feature OR release after:{CUTOFF_ISO} site:x.com OR site:techcrunch.com`
3. `OpenAI ChatGPT new feature tool after:{CUTOFF_ISO} -enterprise -regulation`
4. `Google Gemini OR "Google AI Studio" OR AntiGravity OR NotebookLM OR Stitch new feature launch after:{CUTOFF_ISO}`
5. `"Claude Code" site:x.com tutorial OR demo OR workflow OR tip OR trick after:{CUTOFF_ISO}`
6. `gregisenberg site:x.com OR site:gregisenberg.com after:{CUTOFF_ISO}`
7. **Creator spotlight — always-on handles (fire every day):** `site:x.com/AnthropicAI OR site:x.com/ClaudeAI OR site:x.com/OpenAI OR site:x.com/alexalbert__ after:{CUTOFF_ISO}`
8. `site:producthunt.com AI tool creator automation launch after:{CUTOFF_ISO}`
9. `OpenClaw OR Paperclip OR Hermes OR "agentic workflow" OR "Claude Code" new release OR update OR feature after:{CUTOFF_ISO}`
10. `MCP model context protocol new server tool after:{CUTOFF_ISO}`
11. **Discovery — unknown tools (no keyword lock):** `"just shipped" OR "just released" OR "open source" AI agent OR workflow OR "Claude Code" OR LLM site:x.com after:{CUTOFF_ISO}` — catches tools like Hermes before you know to search for them by name
12. **Competitor videos — fire every day:** `"Chase Reiner" OR "Nate Herk" OR "Nick Saraev" OR "Jack Roberts" OR "RoboNuggets" OR "Simon Scrapes" OR "Sabrina Ramonov" new video after:{CUTOFF_ISO} site:youtube.com`

**Queries 13–14 — rotating by DOW_NUM (fire the one that matches today):**

Query 13 — Creator spotlight rotation:
- DOW 1 (Mon) or 4 (Thu): `site:x.com/simonw OR site:x.com/bcherny OR site:x.com/levelsio OR site:x.com/GregKamradt after:{CUTOFF_ISO}`
- DOW 2 (Tue) or 5 (Fri): `site:x.com/danshipper OR site:x.com/lennysan OR site:x.com/addyosmani OR site:x.com/AntonOsika after:{CUTOFF_ISO}`
- DOW 3 (Wed) or 6 (Sat) or 7 (Sun): `site:x.com/karpathy OR site:x.com/swyx OR site:x.com/emollick OR site:x.com/AmandaAskell after:{CUTOFF_ISO}`

**Creator priority notes:**
- **@karpathy** — always-surface if he posted anything. His posts trigger multi-channel content waves within 24 hours.
- **@swyx** — "AI engineer" voice, extremely early on new tools and frameworks. High signal.
- **@GregKamradt** — Claude context/workflow research, publishes detailed breakdowns that drive video waves.
- **@AntonOsika** — Lovable / vibe coding, ships fast, strong signal for "build without code" content.
- **@simonw** (Simon Willison) — also in Bash block via RSS. If his name appears in WebSearch too, surface it — he documents Claude features within hours.

Query 14 — Topic wildcard rotation (different corner of the internet each day):
- DOW 1 (Mon): `"Claude Code" OR "AntiGravity" OR "OpenClaw" new workflow demo OR tutorial site:youtube.com after:{CUTOFF_ISO}`
- DOW 2 (Tue): `"vibe coding" OR "agentic coding" OR "vibecoding" new demo OR workflow site:x.com OR site:reddit.com after:{CUTOFF_ISO}`
- DOW 3 (Wed): `"Nano Banana" OR Veo3 OR Seedream OR Kling OR ElevenLabs new feature OR release after:{CUTOFF_ISO}`
- DOW 4 (Thu): `Ollama OR OpenRouter OR "free Claude Code" OR "cheaper Claude" after:{CUTOFF_ISO} site:x.com OR site:reddit.com`
- DOW 5 (Fri): `"AI automation" OR "AI agency" OR "AI workflow" case study OR result OR "made money" site:x.com OR site:reddit.com after:{CUTOFF_ISO}`
- DOW 6 (Sat): `"AI agency" OR "sell AI" OR "AI automation business" new technique OR strategy after:{CUTOFF_ISO} site:x.com OR site:reddit.com`
- DOW 7 (Sun): `Paperclip OR NemoClaw OR "agent orchestration" OR "multi-agent" new tool OR framework after:{CUTOFF_ISO}`

**Query 15 — vidIQ competitor check (fire as MCP tool call alongside WebSearches if available):**

Use channel IDs (not handles) to avoid wrong-channel resolution:
- Chase AI: `UCoy6cTJ7Tg0dqS-DI-_REsA`
- Nate Herk: `UC2ojq-nuP8ceeHqiroeKhBA`
- Nick Saraev: `UCbo-KbSjJDG6JWQ_MTZ_rNA`
- RoboNuggets: `UCgscS8mBsQZ5sFRkJIFWD7Q`
- Jack Roberts: `UCxVxcTULO9cFU6SB9qVaisQ`
- Simon Scrapes: `UCdCR4-uYOg5ju-IUuDnfnQA`
- Sabrina Ramonov: `UCiGWNa6QK6CiKPvv5-YPv8g`

**Step 1 — recent uploads (7-day window):** Call `vidiq_channel_videos` with `popular=false` for all 7 channels. Collect every video published in the last 7 days (not just the DAYS window — competitors cover tools days before they trend, so a full week of uploads is required for the COMPETITORS and TOP COMMENTS sections).

**Step 2 — outliers:** Call `vidiq_outliers` with all 7 channel IDs, `publishedWithin=thisWeek`, `contentType=long`. Mark any video with 3x+ normal view velocity as ↑outlier.

**Step 3 — comments:** For any outlier video AND for any video in the last 7 days with a title mentioning a specific tool or workflow (not just opinion pieces), call `vidiq_video_comments` with `maxResult=30`. Scan for QUESTIONS and PAIN POINTS — comments containing "?", "how", "what if", "but", "wish", "doesn't work", "can you", "stuck", "I can't", "what about". Skip fan appreciation. Collect up to 10 high-signal comments across all videos.

If vidIQ is unavailable, fall back to WebSearch #12 results only.

---

## STEP 3: Synthesize — Filter Hard, Then Rank

**DEDUP CHECK — run before ranking anything:**

Read `~/.claude/digest-seen.txt`. It contains lines in the format `YYYY-MM-DD|title-slug`. Skip any item whose title (lowercased, spaces→dashes) or URL domain+path matches an entry from the last 7 days. If the file doesn't exist, continue without dedup. This prevents the same trending repos, creator posts, and tool launches from appearing across the week.

**EXCLUDE anything that is:**
- AI safety / alignment / regulation debates
- Corporate earnings, funding rounds, valuations
- Enterprise B2B announcements (unless it directly affects individual creators/solopreneurs)
- Geopolitics, government AI policy
- General "AI is changing everything" opinion pieces
- Debates with no concrete, actionable takeaway
- Anything whose only angle is "get a better job / advance your corporate career / land a promotion" — Duncan's audience is trying to escape the 9-5, not climb it. Certifications, courses, and credentials only belong if the angle is "show clients and your audience you know this before your competitors do" — never "put this on your resume."

**INCLUDE only items that are:**
- A specific new tool, feature, CLI command, or update that was just released
- Something a solo creator/builder could try or demo today
- A concrete workflow or technique that changes how you work
- A product launch with a specific name and what it does

**Creator Watchlist** — elevate content from these voices when they're demoing or announcing something specific:

Official accounts (always check for major announcements — partnerships, model drops, product launches):
- `@AnthropicAI` — official Anthropic announcements
- `@ClaudeAI` — Claude product updates
- `@OpenAI` — OpenAI announcements

Implementation-layer builders (Claude Code, AI workflows — Duncan's lane):
- `@alexalbert__` (Alex Albert, Anthropic DevRel) — most accessible Claude Code explainer from inside Anthropic; translates new features for real people
- `@bcherny` (Boris Cherny) — Anthropic, Claude Code internals
- `@simonw` (Simon Willison) — prolific practical AI tester, deep dives on Claude and new tools, very ICP-adjacent thinking

Solo builder / creator economy + AI (the ICP aspires to these people):
- `@levelsio` (Pieter Levels) — ships fast with AI tools, massive audience, "build in public" energy
- `@danshipper` (Dan Shipper) — AI for non-technical knowledge workers (Every.to), direct overlap with ICP world
- `@gregisenberg` (Greg Isenberg) — startup ideas, product takes
- `@lennysan` (Lenny Rachitsky) — product, solopreneur

Research layer (AI research translated to practical use):
- `@karpathy` (Andrej Karpathy) — AI research, tutorials
- `@emollick` (Ethan Mollick) — practical AI use, workflows
- `@addyosmani` (Addy Osmani) — Google, dev tools, agentic coding
- `@AmandaAskell` (Amanda Askell) — Anthropic, model behavior

**First mover check — run for every DROPS item:**
After collecting all sources, check each DROPS item against WebSearch #12 (competitor YouTube results) and vidIQ data. If no competitor video exists for this tool/feature yet, mark it `[FIRST MOVER]`. This is the window — content made in the next 24-48hrs will own the search term before the competitor wave arrives. First mover items always rank higher than non-first-mover items regardless of other signals.

**ICP translation — required for every DROPS item:**
Every item in DROPS gets a one-phrase ICP note. Not a paragraph. One phrase that reframes the tool/feature as a personal brand leverage point for someone trying to grow an audience or get clients with AI.

The ICP is a solopreneur or 9-5 side hustler who wants to escape the job market — NOT a developer, NOT someone chasing promotions or better employment. The ICP question is: *"How does this help me get clients, grow my audience, or make money without a boss?"*

**Hard disqualifier:** If the only honest ICP translation is "put this on your resume" or "land a better job" → the item does NOT belong in DROPS. Move to SIGNAL at best or cut entirely.

**Valid ICP angles (use these):**
- "use this before your competitors know it exists — instant authority"
- "one tool that eliminates [specific manual task] from your content workflow"
- "prove to clients you know this before they ask"
- "build [specific thing] in [specific time] with no [blocker they hate]"

Format: `_↳ {ICP translation}_` on the line below the item.

Examples:
- GitHub Hermes agent framework → `_↳ one agent that runs your whole content pipeline, no manual steps_`
- Claude Code new /plan flag → `_↳ stops AI from going rogue mid-task — the "trust but verify" workflow_`
- Google Stitch update → `_↳ build a lead magnet landing page in a prompt, no designer needed_`
- Anthropic free courses → only valid angle: `_↳ be the first in your niche with proof you know this — before clients start asking_` (still weak — move to SIGNAL unless there's no better item)

If you can't write a clean ICP translation that passes the "get clients / grow audience / make money without a boss" test, it does not belong in DROPS.

**Source → digest section routing (prevents duplicate entries):**

The digest has exactly 3 sections: **DROPS**, **SIGNAL**, **COMPETITORS**. Each item goes in exactly one.

**Claude Code changelog filter:**
Skim the release notes. Only surface items that are a new slash command, flag, or workflow-changing behavior a non-technical creator could demo today. Skip bug fixes, internal refactors, dependency bumps, performance tweaks. If the entire release is maintenance, skip it.

| Source | Routes to |
|---|---|
| Claude Code releases/CHANGELOG (Bash) | → **DROPS** (label [NEW RELEASE] if version bump with real features; skip if maintenance only) |
| Anthropic news page (Bash) | → **DROPS** (partnerships, model drops only; skip blog posts) |
| GitHub trending repos (Bash) | → **DROPS** (if velocity threshold met; skip otherwise) |
| HN Show HN posts (WebSearch #11) | → **DROPS** only — early-signal discoveries |
| Official @AnthropicAI/@OpenAI X posts (WebSearch #7) | → **DROPS** if major announcement; **SIGNAL** if creator commentary |
| Reddit hot posts (Bash, direct JSON API, score ≥ 150) | → **SIGNAL** |
| Creator watchlist posts (WebSearches #5, #6, #7, #13) | → **SIGNAL** |
| ProductHunt/agentic tools (WebSearches #8, #9, #10) | → **DROPS** if genuinely new tool |
| Competitor YouTube (WebSearch #12 or vidIQ) | → **COMPETITORS** |

Never put the same item in two sections.

**Source priority — earlier = more first-to-know:**
1. GitHub org watcher (anthropics/openai/google-deepmind new repos) → hours ahead of everything else
2. Claude Code GitHub releases → new version always leads the digest
3. HN Algolia API (Show HN, ≥50pts) → 12-24hrs before Twitter/Reddit
4. Simon Willison's blog → documents Claude features within hours, often with working code
5. Anthropic news page → direct announcements, model drops
6. Official @AnthropicAI / @ClaudeAI / @OpenAI X posts → same-day company signal
7. Reddit hot posts (direct API, score ≥ 150) → community signal with real upvote scores
8. Creator watchlist → reaction layer, usually a day behind

**Route new Bash sources:**
- HN Algolia results → **DROPS** (if new tool/launch); **SIGNAL** (if discussion/thread)
- Simon Willison posts → **DROPS** if documenting a new feature/tool; **SIGNAL** if analysis/commentary
- GitHub org watcher results → **DROPS** (new repo from key org = always newsworthy if public)

**🌊 WAVE DETECTION — check before writing output:**
After collecting all sources, scan for topic clusters. If 3+ independent sources (different platforms/handles) reference the same tool, model, or concept within the DAYS window: open the DROPS item or SIGNAL entry for that topic with `🌊 WAVE:` prefix. This means content on this topic will saturate the competitor space within 48-72hrs — it's either make-it-now or the window closes. Example: if GitHub org watcher shows a new anthropics repo, HN has a Show HN for it, AND @karpathy posted about it — that's a wave. Label it and surface it first regardless of ranking order.

**Ranking criteria (after filtering):**
1. New Claude Code release (version bump with release notes) → ALWAYS LEADS, label [NEW RELEASE]
2. Specific new command / slash command / flag that just shipped → TOP (usually SHORT)
3. New CLI or tool that warrants a full walkthrough → TOP (usually LONG)
4. Watchlist creator demoing something specific → HIGH
5. New product feature a solopreneur can use today → HIGH
6. HN Show HN with strong upvotes → HIGH (early signal before mainstream)
7. General trend discussion → skip unless it has a concrete hook

**GitHub Rising — filtering rules:**

Data comes from the trending report generated by Tool call A (the `## Top 10 Trending This Week`, `## Top 5 Trending This Month`, and `## Claude Code Ecosystem` sections).

**Two tiers — include both:**

Tier 1 — Velocity threshold (general trending):
- Repo is ≤ 7 days old AND has **≥ 3,000 stars** → include
- Repo is ≤ 3 days old AND has **≥ 1,000 stars** → include
- Repo is ≤ 1 day old AND has **≥ 300 stars** → include

Tier 2 — ICP-relevant regardless of star count (Claude Code ecosystem section):
- Any repo in the `## Claude Code Ecosystem` section with ≥ 100 stars → include automatically
- Any repo whose description directly maps to: Claude Code skills/agents/workflows, personal brand automation, content systems, solopreneur tools → include if ≥ 200 stars

Star velocity = stars ÷ days old. Higher velocity ranks first.

Niche filter for Tier 1 — only include if relevant to:
- LLMs, Claude, GPT, AI agents, or AI-powered automation
- Content creation, personal branding, or solopreneur workflows
- Developer tools a solo builder would use (CLI, codegen, AI image/video)

Skip always:
- Security CVEs, exploits, or vulnerability disclosures
- Hardware utility tools unrelated to AI
- Enterprise infra, academic datasets, model weights
- Anything requiring a data science background

Max 3 GitHub repos in the digest — Tier 2 (Claude Code ecosystem) gets priority over Tier 1 at equal velocity.

---

## STEP 4: Output the Digest

**Format rules (apply to every item):**
- One line per item plus one ICP translation line. No paragraph descriptions.
- Every item needs a source link — Slack mrkdwn format: `<URL|display text>`
- If a section is genuinely empty, omit it entirely. Don't write "nothing to report."
- Quality over quantity. 2 sharp items beats 5 vague ones.
- **Slack rendering:** Use `*bold*` for tool names and titles. Use emoji tags on the line with the item, not in brackets. ICP translation goes on a second line prefixed with `_↳_` (italic). Never use `[bracket]` notation — it doesn't render in Slack.

**TOP SIGNAL — how to pick it:**
Before writing any output, rank all items across all sources. TOP SIGNAL is the 1-3 items that score highest on ALL THREE of: (1) first-mover window open (no competitor video yet), (2) clean ICP translation exists, (3) high source signal strength (GitHub org drop or HN ≥100pts or @karpathy post or Reddit ≥500 upvotes). If nothing scores on all three, pick the best 1-2 that score on two of three.

Write each TOP SIGNAL item as a ready-to-act content brief with four lines:
- The topic and a *specific punchy title* Duncan could actually use (not a description — a draft title)
- Why now (first mover / wave / competitor gap — one phrase)
- ICP hook (the tension or identity threat that makes the audience click)
- Proof anchor (what result, story, or Duncan experience could anchor this — reference vault if relevant)

Example of the right format:
→ *"Stop Paying for Claude Code. Google Just Made It Free."*
  Why now: Antigravity 2.0 dropped May 19, Nate's last coverage was April, 48hr window
  ICP hook: your audience is paying $20-200/month — here's how to cut that to zero and keep everything
  Proof anchor: Duncan's own Claude Code setup — run it in Antigravity, compare live on screen

```
🗞️ AI DIGEST — {Day}, {Date} · {DAYS}d

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🎯 TOP SIGNAL

→ {Tool/topic} — {the angle Duncan should take, one punchy sentence}
  Why now: {one phrase — first mover / wave forming / competitor gap}
  ICP hook: "{the exact reframe that would land with the audience}"

[1-3 items max. This is the digest-in-a-digest. If Duncan makes content on one thing today, it's this. Repeat items that also appear in DROPS/SIGNAL — that's fine, this is the editorial call layer.]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔥 DROPS

→ 🟢 *{Tool}* — {what it is or changed, one phrase}  <URL|source>
  _↳ {ICP translation}_
→ 🌊 🟢 *{Tool}* — {what it is or changed, one phrase}  <URL|source>
  _↳ {ICP translation}_
→ *{Tool}* — {what it is or changed, one phrase}  <URL|source>
  _↳ {ICP translation}_

Labels:
- 🟢 = first mover (no competitor video exists yet)
- 🌊 = wave forming (3+ sources, content window closing fast)
- 🆕 = new release (version bump with real features)
Use combinations: 🌊 🟢 = wave AND first mover (highest urgency)

[3-5 items max. New Claude Code version always leads with 🆕. GitHub ecosystem repos and HN ≥100pt launches go here. Omit section if nothing genuinely dropped.]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚡ SIGNAL

→ @{handle}: {one line — what they said or showed}  <URL|x>
→ r/{sub} {score}↑: "{post title or tight paraphrase}"  <URL|reddit>
→ r/{sub} {score}↑: "{post title or tight paraphrase}"  <URL|reddit>
→ {N}pts HN: "{Show HN title}"  <URL|hn>

[Creator posts + Reddit hot threads + HN discussions in one list. Max 7 items total. Reddit entries need upvote score shown. HN entries need point count shown. @karpathy always leads if he posted anything. Skip anyone/anything with nothing specific and demonstrable. Omit section if nothing qualifies.]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔭 COMPETITORS

→ {Channel}: "{Video title}" — {views}/{days}d ↑outlier  <URL|yt>
→ {Channel}: "{Video title}" — normal range  <URL|yt>

[Run daily. Use vidIQ (vidiq_channel_videos with popular=false for 7-day window + vidiq_outliers) if available. Otherwise WebSearch #12. Mark 3x+ normal view velocity as ↑outlier. Max 5 entries. Include all 7 channels. Append outliers to ~/Documents/Obsidian Vault/06-AI/competitor-intel.md after output.]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💬 TOP COMMENTS

→ "{Verbatim comment or tight paraphrase}" — @handle on {Channel}: "{Video title}"
  *Angle: {one sentence — the video Duncan could make that answers this directly}*

[Pull the 5 highest-signal comments from the last 7 days of competitor videos combined. Prioritize comments that contain a real question, a frustration, a gap, or an identity statement ("I feel like...", "I can't figure out...", "nobody teaches..."). One comment per person. Each comment gets one Angle line — a specific title or hook Duncan could use to answer it. This section is the fastest path from competitor intelligence to a content idea. If fewer than 5 genuine gap comments exist across all videos, show what you have rather than padding with fan appreciation.]
```

After the competitor section, append outlier entries to the intel file:
```markdown
## {YYYY-MM-DD}
{channel}: "{title}" — {views}/{days}d — top comment: "{quote}"
```

Footer:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📊 {N} sources · {N} deduped
```

**After generating the digest output, write seen items to `~/.claude/digest-seen.txt`:**

Append one line per "What Just Dropped" item and per GitHub Rising repo shown:
```
{TODAY_ISO}|{title-slug}
```
Where `title-slug` = the item title lowercased with spaces replaced by dashes, truncated at 60 chars.

Then prune any lines older than 7 days from the file (keep only lines where the date prefix is within 7 days of TODAY_ISO).

Example after a run on 2026-05-10:
```
2026-05-10|claude-code-v1-9-0-new-plan-flag
2026-05-10|google-gemini-cli-released
2026-05-05|openai-realtime-api-update   ← kept (within 7 days)
2026-05-02|some-old-item                ← pruned (older than 7 days)
```

---

## STEP 5: Follow-Up Invitation

```
---
Go deeper on anything: name it and I'll run a full deep dive, draft a post, or turn it into a video idea.
```

---

## STEP 6: Send to Slack DM (Automated Mode Only)

When this skill runs as a scheduled agent (no user present in the terminal), send the digest as a Slack DM after generating it.

**Duncan's Slack user ID:** `U08TJHKE8AC`

Send the digest in two messages to stay under Slack's character limit:

**Message 1** — header + TOP SIGNAL + DROPS:
```
🗞️ AI DIGEST — {Day}, {Date} · {DAYS}d

🎯 TOP SIGNAL
[items]

🔥 DROPS
[items]
```

**Message 2** — SIGNAL + COMPETITORS + TOP COMMENTS:
```
⚡ SIGNAL
[items]

🔭 COMPETITORS
[items]

💬 TOP COMMENTS
[items]
```

Use the `mcp__claude_ai_Slack__slack_send_message` tool with `channel: "U08TJHKE8AC"` for both messages.

**Link formatting for Slack:** All links must use Slack mrkdwn format: `<URL|display text>`. Do NOT use markdown `[text](url)` — it does not render as clickable in Slack. Plain URLs auto-link but have no display name. Named links (`<URL|text>`) are preferred everywhere.

Always send — whether running interactively or as a scheduled agent.

---

## CONTEXT: Duncan's Space

Read live vault files before filtering or classifying any items:
- `~/Documents/Obsidian Vault/02-Audience/icp-profiles.md` — who we're writing for; pain points and exact language
- `~/Documents/Obsidian Vault/04-Coaching/coaching-intelligence.md` — real client questions and recurring blockers

Use these to calibrate what "relevant" means. Topics matter if they speak to the ICP's core question: *"How do I get the right people to find me without spending all day on social media?"*

**Topics that matter:**

*Claude Code ecosystem* — new commands, flags, workflow changes, Skills/plugins, Claude Cowork, Claude Design, Claude Dispatch, Claude Routines, Claude Managed Agents, CLAUDE.md patterns, OpenClaw updates, Paperclip and other agent orchestration frameworks, MCP servers, context window / context rot fixes

*Google AI stack* — AntiGravity (Google AI Studio), Gemini model drops, NotebookLM updates, Stitch 2.0, Veo3, Nano Banana / Nano Banana 2, Google Cloud Code

*Agentic workflow tools* — OpenClaw, Paperclip and agent orchestration frameworks, Lovable, Supabase, Blotato, Apify, FireCrawl, MCP servers. **n8n, Make.com, and traditional no-code automation are OUT unless the content is specifically about Claude Code or agentic workflows built on top of them.**

*AI dev tools* — Cursor, Ollama, OpenRouter, DeepSeek releases, Obsidian as memory/RAG layer, LightRAG, Playwright, Spline, Remotion, Relume, Figma AI features

*Video/content AI* — Seedream, Seedance, Kling, ElevenLabs, Hyperframes, Nano Banana video features, faceless channel automation tools

*Model releases (always triggers content)* — Claude Opus/Sonnet/Haiku drops, GPT releases, DeepSeek V4, Gemini updates — any new model drop is an immediate content opportunity

*Agent orchestration* — Paperclip, NemoClaw, multi-agent frameworks, GitHub repos hitting 5K+ stars in under a week (these are early signals — Paperclip hit 24K stars in 2 weeks and drove videos across all 5 competitor channels)

*Income/agency angle* — "what businesses want," pricing AI services, client results, freelance/agency use cases

**High-signal trigger events** — these fire content across multiple channels simultaneously, watch for them first:
1. **Karpathy posts anything** — within 24hrs multiple creators publish. His CLAUDE.md file alone drove 43K installs and top-performing videos on 4 channels.
2. **New Claude version drops** — universal, immediate content across all channels
3. **New open-source AI repo goes viral on GitHub** — especially agent frameworks and Claude tooling
4. **Google releases anything** — AntiGravity update, Stitch, Gemini model, Veo3 drop
5. **New video AI model** — Veo3, Seedream, Nano Banana updates
6. **A creator publishes a strong contrarian take** — "X Sucks" pattern spreads fast, others react within days

**Content angle lens:** "Can a solo creator/builder use this today?" If yes, it belongs. If it's for a 500-person enterprise, skip it.
