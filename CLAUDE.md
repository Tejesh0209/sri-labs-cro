# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **24-hour AI Implementation Assessment** for a role at SRI Labs / Cyber Power Tools. It uses Claude Code with a marketing skills system to execute CRO and SEO analysis tasks. There is no application code — this is entirely a task execution and content generation project.

## Skills System

Skills are pre-installed in `.agents/skills/`. They are invoked by reading their `SKILL.md` files as context before performing analysis.

**Key skills for this assessment:**
- `page-cro` — Score and audit marketing pages across 7 CRO dimensions
- `copywriting` — Write benefit-driven, conversion-focused marketing copy
- `ab-test-setup` — Structure A/B test hypotheses with control/variant/metric/lift
- `seo-audit` — Audit sites for technical SEO, on-page optimization, and ranking strategy

**Skill workflow:** Before running any skill, always read `.agents/product-marketing-context.md` first (skills are designed to read it automatically, but confirm it's up to date).

## Assessment Tasks

All outputs go to `/outputs/` (create if missing):

| File | Task |
|------|------|
| `outputs/01-cro-audit-prelander.md` | CRO audit + 4 A/B tests for FB Prelander |
| `outputs/02-cro-audit-pdp.md` | CRO audit + 4 A/B tests for Product Detail Page |
| `outputs/03-copy-rewrite-prelander.md` | Complete copy rewrite of FB Prelander |
| `outputs/04-copy-rewrite-pdp.md` | Complete copy rewrite of PDP |
| `outputs/05-seo-audit-cyberpowertools.md` | SEO audit for cyberpowertools.com targeting "cyber tools" |
| `outputs/00-executive-summary.md` | Final executive summary across all tasks |

**Key constraints:**
- Each CRO audit must score all 7 dimensions (1–10) with page evidence
- Each audit must include 4 A/B tests — **at least one must be a pure copy test** (layout/images/video unchanged)
- A/B test hypothesis format: "If we [change], then [metric] will [improve] because [reason]"
- Copy rewrites: grade each section 1–10; rewrite anything below 8

## Pages Under Analysis

- **FB Prelander**: `https://srilabs.com/pages/sri-dryq-fb-prelander` — Traffic source: 100% Meta/FB ads with UGC video
- **PDP**: `https://srilabs.com/products/sri-dryq/` — All traffic types; goal is justifying $219.99 vs. $30 dryer
- **SEO Target**: `https://cyberpowertools.com/` — Target keyword: "cyber tools"

## Key Product Context

See `.agents/product-marketing-context.md` for full details. Summary:

- **Product**: SRI DryQ Smart Hair Dryer — $219.99 (was $299.99)
- **Audience**: Women 35–65, financially well-off, NOT tech-savvy, trust social proof
- **Core differentiator**: Red light therapy (infrared/photobiomodulation) — only dryer combining this with ionic tech + intelligent heat control
- **Funnel**: Meta UGC ad → FB Prelander → PDP → Add to Cart → Purchase
- **Trust assets**: 4.8 stars, BBB accredited, 99-day guarantee, 18-month warranty, Stanford-trained engineers, fulfilled by Amazon

## Important Notes for Copy

- Use **actual customer review language** verbatim (see product-marketing-context.md)
- Brand voice: warm, friendly, trustworthy — like a knowledgeable friend, not a salesperson
- Always translate specs into benefits (e.g., "100,000 RPM" → "dries in half the time")
- Key objection: "$220 when I can get a $30 dryer" — address explicitly
- UGC video context is in `context.md` — the AI cannot watch it, so use that file for video-based recommendations
