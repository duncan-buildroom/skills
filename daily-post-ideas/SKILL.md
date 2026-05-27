---
name: daily-post-ideas
description: Generate 5 personalized LinkedIn post ideas based on the user's memory and context. Use this skill whenever the user asks for LinkedIn post ideas, says "what should I post today", "give me content ideas for LinkedIn", "5 post ideas", or invokes /daily-post-ideas. Always trigger for requests about LinkedIn content ideation — even casual ones like "I need to post something today" or "what's a good LinkedIn topic for me".
---

# Daily LinkedIn Post Ideas

## What This Skill Does

Reads your memory and context files, then generates 5 LinkedIn post ideas — one per category — with a ready-to-use hook line and a brief angle description. No web search needed. No extra input required.

## Process

1. Read the positioning filter first:
   `~/.claude/skills/positioning-filter.md`
   Apply this to every idea before outputting — silently. Every hook and angle must pass the 3-question filter. Never surface an idea and ask Duncan how it connects to his brand.

2. Read all vault intelligence files (in parallel):
   - `~/Documents/Obsidian Vault/02-Audience/icp-profiles.md` — who we're writing for; current pain points and language
   - `~/Documents/Obsidian Vault/04-Coaching/coaching-intelligence.md` — real client language, recurring questions, what unlocks them
   - `~/Documents/Obsidian Vault/05-Content/what-works.md` — LinkedIn section only; hooks and formats that over-performed
   - `~/Documents/Obsidian Vault/05-Content/content-strategy.md` — pillars, anti-patterns, story inventory

2. Note today's date from the system context for seasonal/timely relevance.

3. Apply what you read:
   - Use ICP language verbatim in hooks — their words, not marketing language
   - Check anti-patterns section; don't suggest formats that have historically flopped
   - Pull from coaching intelligence for "Lesson" and "Story" categories — real teaching moments beat invented ones
   - Use what-works LinkedIn section to choose hook patterns that have already proven out

4. Generate exactly 5 ideas, one per category below.

## Output Format

Present ideas in this exact format:

---

**Here are 5 LinkedIn post ideas for today:**

**1. Lesson**
Hook: [opening sentence ready to paste as the first line of a post]
Angle: [one sentence describing where the post goes from there]

**2. Hot Take**
Hook: [opening sentence]
Angle: [one sentence]

**3. Story**
Hook: [opening sentence]
Angle: [one sentence]

**4. Tool Tip**
Hook: [opening sentence]
Angle: [one sentence]

**5. Community Pull**
Hook: [opening sentence]
Angle: [one sentence]

---

After the 5 ideas, add one line:
> Pick one and say "write it" to draft the full post.

## Category Definitions

**Lesson** — A specific insight gained from building automations, using Claude Code, running The Build Room, or creating content. Should feel earned, not generic. Pull from recent projects in memory if possible.

**Hot Take** — A contrarian or counterintuitive opinion about AI tools, automation, the creator economy, or how people work. Should make someone stop scrolling. Not clickbait — a real opinion backed by experience.

**Story** — A behind-the-scenes moment: something that went wrong and got fixed, a surprising result, a member win in The Build Room, a workflow that changed everything. Specific beats vague.

**Tool Tip** — One concrete, immediately actionable technique from Claude Code, n8n, or any tool in the stack. "Here's the exact prompt/node/setting" energy. Audience should be able to use it today.

**Community Pull** — A value-first post that naturally positions The Build Room as the next step. No hard CTA, no links. The post itself should make joining feel obvious — because the content is so good, the reader wants more.

## LinkedIn Rules (always apply)

- Write all hooks in **first person** — "I", "my", "me" only. Never use the author's name.
- **No external links or URLs** anywhere in the ideas. Links kill LinkedIn reach.
- Audience: entrepreneurs, marketers, and creators learning to use AI to do more with less.
- Keep hooks under 2 lines — they need to work as the visible preview before "see more".
- Hooks should create tension, curiosity, or a strong opinion — not summarize the post.

## What to Avoid

- Generic hooks like "AI is changing everything" or "Here's what I learned"
- Ideas that repeat the same format or angle as each other
- Hooks that require context to land — they need to work cold
- Mentioning The Build Room in every idea — only in the Community Pull
