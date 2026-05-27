---
name: linkedin-post
description: Write and publish a LinkedIn post in YOUR_NAME's voice. Use this skill whenever Duncan asks to "write a LinkedIn post", "draft a post", "create content about X", "write something for LinkedIn", "find trending topics", "scrape Reddit for post ideas", or "publish to LinkedIn". Always trigger for LinkedIn content creation or publishing — even casual requests like "write a post about my new offer", "what's trending on Reddit", or "publish this to LinkedIn".
---

# LinkedIn Post Writer & Publisher — YOUR_NAME's Voice

Full pipeline: Reddit topic discovery → write in Duncan's voice → publish to LinkedIn via BloTato.

---

## Phase 0: Load Intelligence & Apply Positioning Filter

**First, read the positioning filter:**
`~/.claude/skills/positioning-filter.md`

This is a hard gate. Every post must pass the 3-question filter silently. Never ask Duncan how a topic connects to his brand or audience — figure it out and apply it. If a topic genuinely can't be connected to his positioning, say so and suggest a reframe.

Then read vault files in parallel:

- `~/Documents/Obsidian Vault/02-Audience/icp-profiles.md` — who we're writing for; pain points, fears, aspirations, exact language
- `~/Documents/Obsidian Vault/04-Coaching/coaching-intelligence.md` — real client language, recurring questions, resistance patterns, what actually unlocks them
- `~/Documents/Obsidian Vault/05-Content/what-works-linkedin.md` — performance data, patterns, master formula (100-post + 47-post analysis)
- `~/Documents/Obsidian Vault/02-Audience/proof-bank.md` — member wins, testimonials, Duncan's personal builds, coaching insights (quick-access one-liners)
- `~/Documents/Obsidian Vault/02-Audience/transformation-arcs.md` — full Before/Shift/After narratives from real members; read when the post angle is Format B (personal story) or Format D (community proof). The "Shift" verbatim quotes are often the strongest hook material in the vault.
- `~/Documents/Obsidian Vault/05-Content/linkedin-post-log.md` — every post published; read this to avoid repeating angles, emotions, or anchors too close together
- `~/Documents/Obsidian Vault/05-Content/linkedin-hooks.md` — all hook patterns ranked by comment ceiling, CTA keyword data, format intelligence

**How to apply when writing:**
- Hooks should use ICP language, not marketing language. When the ICP says "I've been posting for 5 months with nothing to show for it" — that's a hook
- Pull from coaching-intelligence for "Story" and "Lesson" post angles — real teaching moments from coaching calls land harder than invented ones
- Before choosing a hook pattern, check what-works LinkedIn section and weight proven formats higher
- Check anti-patterns in content-strategy before finalizing — don't repeat formats with a history of flopping

---

## Proof Anchor (Required — Pick Before Writing)

Every post needs one anchor. Read `proof-bank.md` first. Pick the anchor. Build the post around it. Never invent proof.

**Before picking anything:** Check `linkedin-post-log.md`. Don't repeat the same ICP emotion, anchor type, or topic angle used in the last 10 posts. Rotate deliberately.

**How to choose (not random — match to the post angle):**

- Post angle is Duncan's own result, system, or experiment → **Personal story** (default — most authentic, highest-performing)
- Post angle is "look what's possible" or ICP transformation → **Member win or testimonial** (use verbatim language from proof-bank when available)
- Post angle is a common mistake, pattern, or insight → **Coaching call moment** (positions Duncan as the expert who sees across hundreds of members)

When in doubt: default to personal story.

The anchor goes in the body, after the hook. It's the proof that earns the CTA.

---

## Phase 1: Topic Discovery (when no topic is given)

When Duncan says "write me a post for today" without a topic, run this flow:

**Step 1 — Scrape Reddit for what the ICP is talking about right now:**

```bash
python3 /Users/YOUR_USERNAME/.claude/skills/linkedin-post/scripts/scrape_reddit.py --from-config
```

**Scrape a specific subreddit:**
```bash
python3 /Users/YOUR_USERNAME/.claude/skills/linkedin-post/scripts/scrape_reddit.py SaaS
```

**Options:** `--time day|week|month` · `--sort top|hot|rising` · `--show N` · `--flat` · `--url`

**Adding subreddits**: Edit `references/subreddits.json` — add a new entry to the `"subreddits"` array.

**Step 2 — For each top thread, ask: does this match an ICP pain Duncan has lived or solved?**
Look for threads where the ICP is expressing a pain that maps to fears, frustrations, or aspirations already documented in `icp-profiles.md`. The goal is a real conversation happening right now, connected to Duncan's story or a member result. Trending pain + Duncan's proof = timely and personal.

If Reddit doesn't surface a strong match, fall back to **Path B**: open `icp-profiles.md` and `coaching-intelligence.md`, pick a recurring pain or pattern, and treat it as the topic. Evergreen pain + fresh proof = still a strong post.

**Step 3 — Present 3 options, pre-angled:**
Don't show a raw list of Reddit threads. Show 3 post angles, each with:
- The ICP pain it taps (one line, their language)
- Duncan's proof anchor (personal story / member win / coaching insight)
- Proposed hook (one sentence)

Example format:
> **Option 1:** "Posting for months with nothing to show for it" pain → Duncan's own 1,500 to 14,000 story → Hook: "I posted for 6 months before anything happened."
> **Option 2:** ...

Ask: "Which of these? Or tell me the angle you want."

Wait for Duncan to choose before writing.

---

## The Core Post Logic (Apply to Every Post)

Every post follows one underlying structure, regardless of topic or format:

**ICP pain → Duncan's proof → Build Room as the bridge**

This maps to the post like this:

| Post element | What it does | Where it comes from |
|---|---|---|
| Hook | Names the pain the ICP already feels | ICP language from vault or Reddit |
| Setup line | Creates a scroll-stop ("Here's what changed:") | Fixed formula |
| Body | Duncan's proof that it's solvable | Proof anchor (personal story / member win / coaching insight) |
| Pivot | The insight or shift that made it possible | One sentence — the "a-ha" |
| Payoff | What the ICP gets if they have the same shift | Their dream outcome in their language |
| CTA | The Build Room as the path to that outcome | Comment "KEYWORD" format — default to Build Room unless Duncan specifies otherwise |

**ICP emotions to activate (one per post — don't try to hit all of them):**
- **Fear:** "I'm falling behind / wasting time / invisible"
- **Frustration:** "I'm doing the work and seeing nothing"
- **Aspiration:** "I want inbound leads without becoming a full-time creator"
- **Identity:** "I want to be someone who can actually build things"
- **Relief:** "What if this could actually be easier than I thought"

Pick the one that best fits the proof anchor. The hook names it. The body resolves it.

---

## Phase 2: Write the Post

Once a topic is confirmed, write the LinkedIn post following all rules below. Show the finished post to Duncan and ask:

> "Ready to publish now, schedule it, or just keep the draft?"

---

## Phase 3: Publish via BloTato

When Duncan says to publish (immediately or scheduled), use the BloTato MCP tools.

### Step 1 — Generate CTA Keyword

Pick a fun, non-offensive noun (food item, animal, object — e.g. `WAFFLE`, `GIRAFFE`, `PICKLE`, `FLAMINGO`, `NUGGET`). Easy to type, makes people smile. Does not need to relate to the post topic.

**Before choosing:** Read `~/.claude/skills/manychat/funnel-log.md` and extract all keywords from the Keyword column. Your chosen keyword must not appear in that list. Pick a different word if your first pick is already used.

The keyword goes in the post CTA: `Comment "KEYWORD" and I'll send you the link.`

### Step 2 — Get the LinkedIn account ID

Account ID for Duncan's personal LinkedIn is `654`. Use this directly.

Post to **personal profile** only (no pageId). The Build Room page is not used for individual posts.

### Step 3 — Publish the post

**Default behavior: always schedule. Never post immediately unless Duncan explicitly says "post now" or "publish now".**

If no time is given, ask: "When do you want this to go out? (We post Mon + Thu at 5pm ET by default.)"

5pm ET = 21:00 UTC (EDT, Apr–Oct) or 22:00 UTC (EST, Nov–Mar).

**Try MCP first.** Call `blotato_create_post`:

**To schedule** (default):
```json
{
  "accountId": 654,
  "platform": "linkedin",
  "text": "<post text>",
  "mediaUrls": [],
  "scheduledTime": "YYYY-MM-DDTHH:MM:SSZ"
}
```

**To post immediately** (only when Duncan explicitly says "post now"):
```json
{
  "accountId": 654,
  "platform": "linkedin",
  "text": "<post text>",
  "mediaUrls": []
}
```

**If `blotato_create_post` MCP is not available** (not loaded in session), fall back to REST API:

```bash
BLOTATO_KEY=$(python3 -c "import json,os; d=json.load(open(os.path.expanduser('~/.claude/settings.json'))); print(d['mcpServers']['blotato']['headers']['blotato-api-key'])")

# To schedule — scheduledTime MUST be at root level, outside "post"
curl -s -X POST "https://backend.blotato.com/v2/posts" \
  -H "blotato-api-key: $BLOTATO_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "post": {
      "accountId": 654,
      "content": {"text": "<post text>", "mediaUrls": [], "platform": "linkedin"},
      "target": {"targetType": "linkedin"}
    },
    "scheduledTime": "YYYY-MM-DDTHH:MM:SSZ"
  }'

# To check status
curl -s "https://backend.blotato.com/v2/posts/POST_SUBMISSION_ID" \
  -H "blotato-api-key: $BLOTATO_KEY"
```

**Store the `postSubmissionId`** from the response — needed for LeadShark wiring in Phase 4.

### Step 4 — Confirm and Log

- If scheduled → confirm: "Scheduled for [DATE] at 5pm ET."
- If posted immediately → poll status every 15s until `status: published`, then report the `publicUrl`

**After confirming:** Append a row to `~/Documents/Obsidian Vault/05-Content/linkedin-post-log.md` with today's date, the hook (first line), ICP emotion targeted, anchor type, anchor used, topic/angle, and the CTA keyword. Do this automatically — don't ask Duncan to confirm the log entry.

**Also append to the shared keyword registry** `~/.claude/skills/manychat/funnel-log.md`:
```
| [MM/DD/YYYY] | [KEYWORD] | [Content Name] | [Resource URL] | LinkedIn — [hook first line truncated to 60 chars] | Active |
```
This is the single source of truth checked by ALL skills (carousel-creator, manychat, linkedin-post) to prevent keyword collisions across platforms.

**Then commit the log to git immediately:**
```bash
cd ~/Documents/Obsidian\ Vault && git add 05-Content/linkedin-post-log.md && git commit -m "Log LinkedIn post: [KEYWORD] — [hook first line]" && git push
```

The LeadShark remote agent reads keywords from this file via the git repo. It must be committed before the post goes live or the agent won't find the keyword.

**Important**: Strip the `---` hook-formula note from the bottom of the post before publishing. Only the post body goes to LinkedIn.

---

## Phase 4: Wire LeadShark

LeadShark auto-DMs anyone who comments the keyword on the post. Run this automatically after every published post with a keyword CTA.

**HARD GATE — do not start Phase 4 until the real LinkedIn post URL is resolved** (not `https://www.linkedin.com/feed/`).

### Step 1 — Resolve the real post URL

**Step A — Poll Blotato until published (up to 3 minutes):**
```bash
for i in {1..12}; do
  result=$(curl -s "https://backend.blotato.com/v2/posts/POST_SUBMISSION_ID" \
    -H "blotato-api-key: $BLOTATO_API_KEY")
  status=$(echo "$result" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('status',''))")
  url=$(echo "$result" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('publicUrl') or d.get('postUrl') or d.get('url') or '')")
  if [[ "$status" == "published" || "$status" == "succeeded" || "$status" == "completed" ]]; then
    echo "URL: $url"
    break
  fi
  sleep 15
done
```

**Step B — If URL still resolves to `https://www.linkedin.com/feed/`, use the LeadShark stats API:**

```bash
curl -s "https://apex.leadshark.io/api/post-stats" \
  -H "x-api-key: $LEADSHARK_API_KEY" | python3 -c "
import sys, json
hook = 'FIRST_LINE_OF_YOUR_POST'.strip().lower()
items = json.load(sys.stdin).get('items', [])
match = next((i for i in items if (i.get('text') or '').strip().lower().startswith(hook)), None)
if match:
    print('social_id:', match.get('social_id'))
    print('share_url:', match.get('share_url'))
else:
    print('not found')
"
```

The `social_id` is the URN (`urn:li:ugcPost:7150123456789012345`) — use this as `post_id`. The `share_url` is the real post URL.

### Step 2 — Extract the post ID

Use whichever resolved first:
- `social_id` from LeadShark stats (preferred — already a URN)
- Numeric activity ID from the URL via `activity[:\-](\d+)` → format as `urn:li:ugcPost:NUMERIC_ID`

### Step 3 — DM Templates

**Initial DM (Message 1 — sent immediately on keyword comment):**
```
Hey {{firstName}}!

Here's the link to The Build Room: https://skool.com/buildroom

It's $97/month. Inside you'll find the full system for building a profitable personal brand with AI — tools, workflows, and weekly coaching included.

See you inside.
```

**Follow-up DM (Message 2 — sent 72 hours later, only if they haven't replied):**
```
Hey {{firstName}}, quick question. People who join are usually trying to do one of two things: build an audience or get more clients. Which one's you?
```

This qualifying question segments leads invisibly ($97 vs. ELITE path) and moves the conversation from LinkedIn "Other" to the primary inbox once they reply.

### Step 4 — Create the LeadShark automation

```bash
curl -s -X POST "https://apex.leadshark.io/api/automations" \
  -H "x-api-key: $LEADSHARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "[POST TOPIC] — [KEYWORD]",
    "post_id": "urn:li:ugcPost:NUMERIC_ID",
    "linkedin_post_url": "POST_URL",
    "keywords": ["KEYWORD"],
    "dm_template": "DM_TEMPLATE_HERE",
    "comment_reply_template": [
      "{{fullNameMention}} just sent!",
      "{{fullNameMention}} DM'"'"'d you!",
      "{{fullNameMention}} check your inbox!",
      "{{fullNameMention}} check your DMs!",
      "{{fullNameMention}} sent!"
    ],
    "non_first_degree_reply_template": ["{{fullNameMention}} connect with me!"],
    "auto_connect": true,
    "auto_like": true,
    "enable_follow_up": true,
    "follow_up_template": "Hey {{firstName}}, in my experience people who connect with my content are either trying to build an audience or get more clients. Can I help you with either one?",
    "follow_up_delay_minutes": 4320,
    "follow_up_only_if_no_response": false
  }'
```

`follow_up_delay_minutes: 4320` = 72 hours. `follow_up_only_if_no_response: false` means the qualifying question fires regardless of whether they replied — a "thanks" reply doesn't count as real engagement and shouldn't skip the follow-up.

A `409` response means the automation already exists for this post — treat as success.

If `LEADSHARK_API_KEY` is not set, log a warning and skip. Do not block publishing.

**After confirming:** Tell Duncan: "LeadShark wired. Keyword DM goes out immediately. Qualifying question follows at 72 hours if no reply."

---

## The Most Important Thing: The Hook

The hook is the first 1-2 lines. It must stop the scroll. LinkedIn shows only these lines before "see more."

**Hook selection process — run this every time, in order:**

**Step 1 — Identify the content type of the post:**
- Metric outcome / before-after result → Results-First / Before-After Transformation
- Giving away a resource or guide → Effort Proof + Free Resource
- Tool or model just dropped → Breaking News + Speed Flex
- Result + removing an excuse → Results-First + Permission Removal
- AI cost vs. traditional cost → Bold Claim + Cost Contrast
- Honest gap or self-audit → Confession / Gap Reveal
- Contrarian take on common advice → DON'T Do X — Do Y Instead
- Core psychological block (invisibility, fear) → Intimidation Barrier Opener
- Authority proof + bold claim → Authority Proof + Bold Claim

**Step 2 — Open `linkedin-hooks.md` and find the matching pattern.**
Read the "Best for," "Trigger," and "Template" fields. Adapt the template to the specific post — don't copy it verbatim.

**Step 3 — Check the "Last used" field.**
If the same pattern was used in the last 2 posts, pick the next best match for the content type. The goal is variety within what's proven — not defaulting to Results-First every time just because it has the highest average score.

**Step 4 — Check `linkedin-post-log.md`.**
If the hook pattern, ICP emotion, or anchor matches the last 3 posts too closely, force a different pattern.

**Hook rules (apply to every hook regardless of pattern):**
- One sentence. Two max.
- Specific number, dollar amount, timeframe, or result. Never vague.
- First person ("I") — never third-person, never a quote.
- No ellipsis, no exclamation marks. Confident, not hyped.
- Only use numbers Duncan can verify. Never fabricate a stat.
- If the pattern doesn't yield a strong first line, try the next best match — don't force a weak hook to fit a pattern.

---

## Post Structure & Voice

Read both sub-files before writing:

- `~/.claude/skills/linkedin-post/formats.md` — Format A/B/C/D with full templates, objection remover rules, proof anchor guidance
- `~/.claude/skills/linkedin-post/voice.md` — voice, tone, formatting rules, output format

Also read `references/example-posts.md` before writing — internalize the rhythm and brevity.
