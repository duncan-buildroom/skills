# defuddle

Extract clean markdown from any web page using the Defuddle CLI — strips navigation, ads, and clutter to save tokens and improve readability.

## Install

```bash
npx claude install defuddle
```

## What it does

Wraps the `defuddle` CLI to parse any URL into clean markdown, removing boilerplate that wastes context window. Use it instead of WebFetch for documentation, articles, blog posts, and any standard web page. Supports metadata extraction (title, description) and file output.

## Requirements

```bash
npm install -g defuddle
```
