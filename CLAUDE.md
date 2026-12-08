# Lead Getter Rig

## What This Is

A multi-agent rig that finds pitch-ready leads for cold outreach. Give it a niche and location, and it returns a list of businesses with verified contact info, specific pain signals, and a pre-written cold email hook for each one.

Two modes:
- **Full mode** (default): Apify discovery + contact enrichment + pain signal analysis + cold email hooks + lead cards. Delivers 15-50 leads ready to pitch.
- **Quick mode** (`--quick`): Apify discovery + contact enrichment only. Delivers a raw list fast. No hooks -- for when you just want names and emails.

Each lead card is formatted as input for another Armory rig. The hook is the opening line of the cold email. Run the Lead Getter, pick your best leads, drop the URL into the recommended rig -- one pipeline, no gaps.

## Prerequisites (Required Before First Run)

This rig requires an **Apify API token** to function. Apify is the scraping
platform that powers all lead discovery.

1. Create a free account at https://apify.com ($5/mo in credits included)
2. Get your API token at https://console.apify.com/account/integrations
3. Create `.env` in this folder with one line: `APIFY_TOKEN=your_token_here`.
   Never paste the token into the chat; `/setup` only checks that it is set.
4. Run `/setup`

> Without an Apify token, `/find-leads` will stop at Phase 1 and ask
> you to add it to `.env`.

**Cost**: $0.50-$2.00 per run of 25-50 leads. Starter plan ($39/mo)
recommended for regular use (covers 20-50 runs/month).

## Quick Start

- `/setup` -- Configure your niche, location, active rigs, and budget, and check your Apify token (run once)
- `/find-leads` -- Run a lead discovery pass (uses your defaults)
- `/find-leads dentists "Austin TX"` -- Override niche/location for a single run

## Apify Requirement

This rig uses Apify to scrape leads from Google Maps, Instagram, YouTube, and B2B databases. You need an Apify account and API token.

- Free account: apify.com (includes $5/mo in credits -- enough for 2-5 runs)
- Starter plan ($39/mo): recommended for regular use (covers 20-50 runs/month)
- Get your token: https://console.apify.com/account/integrations

Your token is stored in `.env` in this folder. Never commit that file.

**Estimated cost per run:** $0.50-$2.00 for 25-50 enriched, hook-ready leads.

## The Agent Team

| Agent | Role | Phase |
|-------|------|-------|
| **Lead Strategist** | Reads criteria + runtime overrides, decides which Apify actors to run, estimates cost, writes run plan | Phase 2 |
| **Google Maps Agent** | Runs `compass/crawler-google-places` via Apify, saves raw results | Phase 3 (parallel) |
| **Social Scraper Agent** | Runs Instagram/YouTube Apify actors for content-focused niches | Phase 3 (parallel) |
| **B2B Finder Agent** | Runs LinkedIn/B2B database actors when enabled | Phase 3 (parallel) |
| **Contact Enricher** | Deduplicates across sources, enriches leads with email/phone via Apify + WebFetch | Phase 4 |
| **Qualifier Agent** | Shallow WebFetch checks per lead, detects pain signals, scores fit 1-10, writes cold email hook | Phase 5 |
| **List Builder** | Writes lead cards, master CSV, run summary, updates Apify usage log | Phase 6 |
| **Quality Reviewer** | **GATE**: Validates hooks are specific, contacts populated, costs logged, rigs match active config | Phase 7 |

## Context Engineering (CRITICAL)

### Rules for the Orchestrator (YOU)

1. **NEVER read skill files yourself.** Skills are for agents. They are at `.claude/skills/*/SKILL.md`.
2. **NEVER read agent definition files yourself.** Pass the agent file path in the Task prompt so the agent reads its own instructions. They are at `.claude/agents/*.md`.
3. **Pass file PATHS, not file CONTENTS** to agents.
4. **Agents write directly to disk.** You do NOT receive generated content back.
5. **Track status, not content.** After an agent finishes: (a) status, (b) file paths, (c) issues. NOT file contents.
6. **Quality Reviewer reads from disk.** Pass it the output directory path.

### How to Spawn Agents (Context-Safe Pattern)

CORRECT:
```
Task tool:
  subagent_type: "general-purpose"
  prompt: |
    You are the [Agent Name] for the Lead Getter Rig.
    Read your full instructions at: .claude/agents/<agent>.md

    ## Input Files (read these yourself)
    - [file path]

    ## Output Files (write these yourself)
    - [file path]

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

WRONG -- orchestrator reads everything and pastes it in:
```
Read .claude/agents/<agent>.md          <- wastes orchestrator context
Read .claude/skills/<skill>/SKILL.md    <- wastes orchestrator context
Task tool with all that content pasted  <- doubled context usage
```

## Cross-Rig Integration

Each lead card includes:
- `next_rig`: the recommended Armory rig for this lead
- `cold_email_hook`: 1-2 sentences to use as the email opener
- `website_url`: drop directly into the recommended rig's run command

Rig command mapping:
| Lead card `next_rig` | Command to run |
|---------------------|----------------|
| `aeo-audit` | `/run-audit` in the AEO Audit Rig |
| `funnel-builder` | `/build-funnel` in the Funnel Builder Rig |
| `content-repurposing` | `/repurpose` in the Content Repurposing Rig |
| `content-strategy` | `/build-strategy` in the Content Strategy Rig |
| `email-automation` | `/build-emails` in the Email Automation Rig |

## Output Structure

```
output/
  apify-usage.md                       # Cumulative Apify cost log (all runs)
  <run-slug>/
    plan.md                            # Run parameters (approved before execution)
    research/
      run-plan.md                      # Strategist's source/query/cost plan
      raw-google-maps.json             # Raw Apify output
      raw-instagram.json               # Raw Apify output (if social enabled)
      raw-youtube.json                 # Raw Apify output (if YouTube enabled)
      raw-b2b.json                     # Raw Apify output (if LinkedIn enabled)
      enriched-leads.json              # Deduped + enriched leads (all sources merged)
      qualified-leads.json             # Scored + hooked leads (full mode only)
    leads/
      leads.csv                        # Master spreadsheet -- all fields
      run-summary.md                   # Stats + top 5 leads + next steps
      cards/
        <slug>.md                      # One card per lead -- hook + contact + rig link
```

## Skills (Domain Knowledge)

| Skill | Location | Used By |
|-------|----------|---------|
| Apify Lead Generation | `.claude/skills/apify-lead-generation/SKILL.md` | Google Maps Agent, Social Scraper, B2B Finder, Contact Enricher |
| Lead Qualification | `.claude/skills/lead-qualification/SKILL.md` | Qualifier Agent |
| Outreach Hooks | `.claude/skills/outreach-hooks/SKILL.md` | Qualifier Agent |
| QAS Checklist | `.claude/skills/qas-checklist/SKILL.md` | Quality Reviewer (ONLY skill the QAS reads) |

## File Reference

| What | Where |
|------|-------|
| This file (orchestration hub) | `CLAUDE.md` |
| Commands | `.claude/commands/find-leads.md`, `setup.md` |
| Agents | `.claude/agents/lead-strategist.md`, `google-maps-agent.md`, `social-scraper-agent.md`, `b2b-finder-agent.md`, `contact-enricher.md`, `qualifier-agent.md`, `list-builder.md`, `quality-reviewer.md` |
| Skills | `.claude/skills/apify-lead-generation/`, `lead-qualification/`, `outreach-hooks/`, `qas-checklist/` |
| Apify script | `.claude/skills/apify-lead-generation/reference/scripts/run_actor.js` |
| Member config | `config/lead-criteria.md` |
| Apify token | `.env` (never commit this file) |
| Output | `output/<run-slug>/` |
