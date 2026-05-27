---
name: angle-mine
description: "Find YouTube video angles Duncan hasn't covered yet. Scans recent competitor content, compares against Duncan's archive, and surfaces 5-8 unmade gaps ranked by opportunity. Output feeds into /ideation. Use when Duncan says /angle-mine, 'what should I make next', 'what haven't I covered', 'find content gaps', 'what are competitors making that I haven't', or 'I need video ideas but don't have a topic'."
allowed-tools: Bash, WebSearch, Read, Write
user-invocable: true
metadata:
  argument-hint: "/angle-mine [--days=N]"
---

# Angle Mine

Scan what competitors published recently, compare against Duncan's archive, find the gaps. Output: a ranked list of unmade angles ready to hand to /ideation.

**This skill is discovery only.** No hooks, no briefs, no thumbnails. Those belong to /ideation.

---

## STEP 0 — Parse Input

- `--days=N` → scan last N days of competitor content
- No flag → default 30 days

---

## STEP 1 — Load in Parallel (fire all at once)

**A — Duncan's published archive:**

```bash
ls ~/Documents/Obsidian\ Vault/05-Content/video-archive/*.md 2>/dev/null \
  | grep -v DS_Store | grep -v fetch-queue \
  | xargs -I{} basename {} .md | sort
```

Extract titles. This is the "already done" filter — any gap too close to a published video gets deprioritized.

**B — Competitor scans (all 5 in parallel, fire as background jobs):**

```bash
TMP_DIR=$(mktemp -d)

python3 ~/.claude/skills/yt-search/scripts/search.py "Chase AI Claude Code" --count 15 --months 1 > "$TMP_DIR/chase.txt" 2>&1 &
python3 ~/.claude/skills/yt-search/scripts/search.py "Nate Herk Claude Code AI" --count 15 --months 1 > "$TMP_DIR/nate.txt" 2>&1 &
python3 ~/.claude/skills/yt-search/scripts/search.py "Nick Saraev Claude Code AI" --count 15 --months 1 > "$TMP_DIR/nick.txt" 2>&1 &
python3 ~/.claude/skills/yt-search/scripts/search.py "Jack Roberts AntiGravity Claude" --count 15 --months 1 > "$TMP_DIR/jack.txt" 2>&1 &
python3 ~/.claude/skills/yt-search/scripts/search.py "RoboNuggets Claude AI" --count 15 --months 1 > "$TMP_DIR/robo.txt" 2>&1 &

wait
cat "$TMP_DIR"/*.txt
rm -rf "$TMP_DIR"
```

From each result extract: **title, channel, view count, publish date.**

**C — Current tool landscape reference (built-in, no fetch needed):**

The active tool map for gap detection:

*Claude Code ecosystem:* Claude Code, Claude Skills/plugins, Claude Cowork, Claude Design, Claude Managed Agents, CLAUDE.md patterns, OpenClaw, Paperclip, MCP servers, context window/context rot

*Google AI stack:* AntiGravity, Gemini, NotebookLM, Stitch 2.0, Veo3, Nano Banana 2

*Dev/memory tools:* Obsidian + Claude, LightRAG, NotebookLM as memory, Cursor, Ollama/OpenRouter (free Claude), Playwright, Spline, Remotion

*Video/content AI:* Seedream, Seedance, Kling, ElevenLabs, Hyperframes

---

## STEP 2 — Find the Gaps

Three gap types to look for. Work through each systematically.

**Type 1 — Topic gaps**
A competitor has a high-performing video on a topic Duncan hasn't touched. Higher signal when 2+ competitors covered it.

**Type 2 — Angle gaps**
Duncan or a competitor covered the *tool* but not with *this frame*. Examples:
- Tutorial exists → no "stop doing X" take
- Demo exists → no income/result angle
- Overview exists → no "levels" or "systems" framework
- Single tool covered → no combination angle

**Type 3 — Tool combination gaps**
Two tools exist in the ecosystem (see Step 1C) that no creator has combined into a video yet. These are highest-originality — nobody can copy it fast because they haven't thought of it.

**Score each gap:**
- +1 if 2+ competitors covered the underlying topic (proven demand)
- +1 if it fits Duncan's white space: Claude Code + content business / personal brand / agency use — NOT just another tool tutorial
- +1 if no video exists from any creator in the last 30 days on this specific angle (open ground)

**Recency filter (apply after scoring):**
The AI space moves fast. Content signal (views, multi-competitor coverage) is the primary rank signal. But among gaps with similar scores, prefer the one with the fresher competitor signal. A signal older than 3 weeks is a yellow flag — note it, but don't discard the gap if the demand is strong. A 1-week-old video with big views is still a live signal. Note the signal date next to each gap so the freshness is visible.

Max 3 points. Sort descending, with recency as a tiebreaker. Surface top 5–8 only.

---

## STEP 3 — Output

```
🎯 ANGLE MINE — {Date}
{N} competitor videos scanned · {N} Duncan videos in archive

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

UNMADE ANGLES

1. [●●●] {Working title — written as if it's already a real video}
   Type: Topic gap / Angle gap / Tool combo
   Signal: {1 sentence — why this has proven demand or is wide open} · Signal date: {most recent competitor video date}
   Duncan's edge: {1 sentence — what his POV adds that competitors can't match}

2. [●●○] ...

3. [●●○] ...

[5–8 gaps max. Stop at 8.]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SATURATED (avoid without a sharp differentiation angle):
→ {topic}: {N} videos in the last 30 days across competitors
→ {topic}: ...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

→ Pick any angle and run /ideation [angle] for the full brief.
```

---

## Principles

- **Output is a list, not a brief.** /ideation handles everything after this.
- **Signal first, recency second.** Strong content signal (views, multi-competitor) is the primary rank. Among close gaps, prefer the fresher one — the AI space moves in 2-week windows.
- **Gaps beat trends.** An open angle on an existing tool outranks chasing a new drop.
- **Multi-channel signal wins.** 3 competitors covered it and Duncan hasn't = top of the list.
- **Duncan's white space first.** Prefer angles where his agency/implementation POV is the differentiator — not just "also a Claude Code tutorial."
- **Title the gaps like real videos.** "Claude Code + Obsidian as a client memory system" is more useful than "Obsidian integration gap."
