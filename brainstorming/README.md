# brainstorming

Run a structured design exploration before any implementation — explores intent, proposes 2-3 approaches with trade-offs, and writes a spec doc before touching code.

## Install

```bash
npx claude install brainstorming
```

## What it does

Gates all implementation behind a design phase: explores project context, offers a visual companion for UI-heavy work, asks clarifying questions one at a time, proposes approaches with trade-offs, presents a design for approval, then writes a spec doc to `docs/superpowers/specs/`. Nothing gets built until the design is approved.

## Requirements

No API keys required. Works as a pre-implementation gate for any project type.
