---
name: substack
description: "Generate and post a weekly Build Room Brief issue to Substack. Fully automated: finds this week's top AI news, picks a topic, generates draft + cover image, and creates the Substack draft. Use when Duncan says /substack, 'post the newsletter', 'write the brief', 'substack this week', or 'run the newsletter'."
allowed-tools: Bash, WebSearch, WebFetch, Read, Write, Agent
user-invocable: true
metadata:
  argument-hint: "/substack"
---

# The Build Room Brief — Weekly Issue Generator

Fully automated. No questions. Finds the signal, picks the angle, generates the draft, posts it.

---

## STEP 1: Gather This Week's Context (Run All In Parallel)

Fire these simultaneously — one message, multiple tool calls:

**A) Top YouTube video this week** — use the vidIQ MCP tool:
```
mcp__claude_ai_vidIQ_for_Claude__vidiq_channel_analytics
  channelId: UC37JpWP5PxLSma2lh79HU9A
  startDate: [TODAY minus 7 days, YYYY-MM-DD]
  endDate: [TODAY, YYYY-MM-DD]
  dimensions: ["video"]
  metrics: ["views"]
  sort: -views
  maxResults: 10
```
Then use `mcp__claude_ai_vidIQ_for_Claude__vidiq_get_videos_by_ids` on the top 3 results to get titles and publishedAt dates. Pick the video that was published in the last 7 days with the most views. That's the video to embed.

**B) What dropped in AI this week** — three WebSearch calls:
- `Claude Code new feature release May 2026`
- `AI tool launch announcement this week site:techcrunch.com OR site:theverge.com OR site:simonwillison.net`
- `Claude Anthropic new update release 2026`

**C) Check recent topics** — read the tracker:
```bash
cat ~/substack-automation/tracker.md 2>/dev/null || echo "No tracker yet"
```

---

## STEP 2: Pick Topic + News Angle

Based on what you found:

1. **Identify the biggest AI/Claude drop this week** — a real feature release, model update, tool launch, or capability announcement. This becomes the "What I Built This Week" anchor: "X dropped this week. Here's what I tested with it."

2. **Pick the topic angle** from this priority list — choose whichever hasn't been covered in the last 6 issues AND connects most naturally to this week's news:
   - Attention-without-conversion (engagement that doesn't pay)
   - The build-before-launch trap (building instead of selling)
   - The sequencing mistake (tools before offer, complexity before proof)
   - Permission to ship imperfect (perfectionism as the stall pattern)
   - The 17x gap blindspot (recalibrating what's possible)
   - Selling the outcome not the tool (language shift for client conversations)
   - Niche clarity (picking a lane with a real framework)

3. **Connect them**: the topic angle should feel like it's validated or illustrated by what dropped this week. Example: if Claude Code got a new MCP tool — the angle might be "selling the outcome not the tool" (here's what I built with it, but my clients don't care about the tool, they care about the result).

State your chosen topic and news anchor before moving to Step 3.

---

## STEP 3: Get Top Video Metadata

From Step 1A, you identified the top video published this week. Get its full URL:
`https://www.youtube.com/watch?v=[VIDEO_ID]`

Also confirm the video was published within the last 7 days (publishedAt date check). If no video was published this week, use the top video by views from this week regardless of publish date.

---

## STEP 4: Generate the Draft

Run the generate script with the topic, news anchor as the built note, and video ID:

```bash
set -a && source ~/.claude/.env && set +a
cd ~/substack-automation
python3 generate_draft.py \
  --topic "[CHOSEN TOPIC ANGLE]" \
  --built "[WHAT DROPPED THIS WEEK + what it enables/what Duncan would test with it]" \
  --video-id "[VIDEO_ID]"
```

The `--built` flag should describe only what actually shipped: "[X] dropped this week — [one sentence on what it does]." Do NOT invent what Duncan built with it. The draft will frame it as "here's what it unlocks" rather than a fabricated personal build. The insider-speed angle is surfacing the drop fast, not claiming a build that didn't happen.

After it runs, print the draft path and show the first 300 chars of the draft so you can confirm the voice.

---

## STEP 5: Generate Cover Image

```bash
set -a && source ~/.claude/.env && set +a
cd ~/substack-automation

# Extract subject line from the draft
SUBJECT=$(grep -m1 "^SUBJECT:" [DRAFT_PATH] | sed 's/SUBJECT: *//')

python3 generate_cover.py \
  --subject "$SUBJECT" \
  --topic "[CHOSEN TOPIC ANGLE]" \
  --output "covers/$(basename [DRAFT_PATH] .md).jpg"
```

Wait for it to complete. Print the cover path.

---

## STEP 6: Post to Substack

```bash
cd ~/substack-automation
python3 post_draft.py \
  --file [DRAFT_PATH] \
  --cover-image [COVER_PATH]
```

This opens Playwright, fills in the Substack editor, embeds the YouTube video after "What I Built This Week", and saves as draft.

---

## STEP 7: Report Back

Print a clean summary:

```
Issue ready for review in Substack.

Topic:    [TOPIC ANGLE]
Hook:     [First line of the draft]
Video:    [VIDEO TITLE] — [VIDEO URL]
Cover:    [COVER_PATH]
Draft:    [DRAFT_PATH]
```

Remind Duncan: review in Substack, check the "What I Built" section reflects something he'd actually say, then hit publish.
