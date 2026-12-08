# /find-leads -- Lead Discovery Pipeline

Find pitch-ready leads for a given niche and location. Produces individual lead cards (with cold email hooks), a master CSV, and a run summary.

## Input: $ARGUMENTS

Arguments are optional. All defaults come from `config/lead-criteria.md`.

Supported argument patterns:
- `/find-leads` -- run with all defaults from config
- `/find-leads dentists "Austin TX"` -- override niche and/or location
- `/find-leads --niche "wedding photographers" --location "Nashville TN"`
- `/find-leads --budget 1.50` -- override max Apify budget for this run
- `/find-leads --max 20` -- override max leads count
- `/find-leads --rigs "aeo-audit,funnel-builder"` -- only find leads for these specific rigs
- `/find-leads --quick` -- light mode: skip pain signal analysis, deliver raw enriched list only
- `/find-leads --no-linkedin` -- disable LinkedIn for this run regardless of config
- Any combination of the above

## Context Rules (MANDATORY)

Follow the Context Engineering rules in CLAUDE.md:
- Do NOT read agent or skill files yourself
- Pass file PATHS to agents, not contents
- Agents write to disk directly
- You track status and file paths only

## Pipeline

### Phase 1: Input & Planning

1. Read `config/lead-criteria.md` for defaults
2. Check `.env` exists and contains `APIFY_TOKEN`, without printing it -- if missing, stop and tell the member to create `.env` in this folder with the line `APIFY_TOKEN=your_token_here`. Never ask for the token in the chat
3. Apply any argument overrides to the defaults
4. Determine final run parameters:
   - `niche`: from args or config default
   - `location`: from args or config default
   - `max_leads`: from `--max` arg or config default
   - `max_budget`: from `--budget` arg or config default
   - `active_rigs`: from `--rigs` arg or config active_rigs list
   - `linkedin_enabled`: false if `--no-linkedin`, else from config
   - `mode`: `quick` if `--quick`, else `full`
5. Generate run slug: `[niche-slug]-[location-slug]-[YYYY-MM-DD]` (e.g., `plumbers-denver-co-2026-03-01`)
6. Create output directory: `output/<run-slug>/` with subdirs: `research/`, `leads/`, `leads/cards/`
7. Present run plan to user:
   - Niche, location, max leads, max budget
   - Sources that will run (Google Maps + any social/B2B based on niche and config)
   - Mode (full or quick)
   - Estimated cost range
8. Wait for approval
9. Save plan to `output/<run-slug>/plan.md` including all parameters

### Phase 2: Strategy

10. Spawn **Lead Strategist** (max_turns: 10):
```
Task tool:
  description: "Build lead discovery run plan"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Lead Strategist for the Lead Getter Rig.
    Read your full instructions at: .claude/agents/lead-strategist.md

    ## Your Task
    Read the member's lead criteria and run plan, then produce a detailed
    run plan specifying which Apify actors to use, exact input parameters,
    estimated cost per source, and target pain signals.

    ## Input Files (read these yourself)
    - Lead criteria: config/lead-criteria.md
    - Run plan: output/<run-slug>/plan.md

    ## Output Files (write these yourself)
    - output/<run-slug>/research/run-plan.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

11. Verify `research/run-plan.md` exists

### Phase 3: Discovery (parallel)

12. Spawn **Google Maps Agent** (max_turns: 15):
```
Task tool:
  description: "Scrape Google Maps leads"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Google Maps Agent for the Lead Getter Rig.
    Read your full instructions at: .claude/agents/google-maps-agent.md

    ## Your Task
    Run the Google Maps Apify actor using the parameters in the run plan.

    ## Input Files (read these yourself)
    - Run plan: output/<run-slug>/research/run-plan.md
    - API token: .env

    ## Output Files (write these yourself)
    - output/<run-slug>/research/raw-google-maps.json

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Records found: [count]
    - Apify cost: [amount if visible]
    - Issues: [any problems encountered]
```

13. Spawn **Social Scraper Agent** IN PARALLEL (max_turns: 15):
```
Task tool:
  description: "Scrape social media leads"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Social Scraper Agent for the Lead Getter Rig.
    Read your full instructions at: .claude/agents/social-scraper-agent.md

    ## Your Task
    Run social media Apify actors for any sources enabled in the run plan.

    ## Input Files (read these yourself)
    - Run plan: output/<run-slug>/research/run-plan.md
    - API token: .env

    ## Output Files (write these yourself, only for enabled sources)
    - output/<run-slug>/research/raw-instagram.json
    - output/<run-slug>/research/raw-youtube.json

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Records found per source: [source: count]
    - Issues: [any problems encountered]
```

14. Spawn **B2B Finder Agent** IN PARALLEL (max_turns: 12):
```
Task tool:
  description: "Scrape B2B/LinkedIn leads"
  subagent_type: "general-purpose"
  max_turns: 12
  prompt: |
    You are the B2B Finder Agent for the Lead Getter Rig.
    Read your full instructions at: .claude/agents/b2b-finder-agent.md

    ## Your Task
    Run B2B/LinkedIn Apify actors if enabled in the run plan. Skip if disabled.

    ## Input Files (read these yourself)
    - Run plan: output/<run-slug>/research/run-plan.md
    - Lead criteria: config/lead-criteria.md
    - API token: .env

    ## Output Files (write these yourself)
    - output/<run-slug>/research/raw-b2b.json

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Records found: [count]
    - Issues: [any problems encountered]
```

15. Verify at minimum `research/raw-google-maps.json` exists and is non-empty.
16. **Recovery**: If Google Maps raw file is missing or empty, re-spawn Google Maps Agent with max_turns: 10. If still empty: stop and report "No leads found -- check Apify token and niche/location settings."

### Phase 4: Enrichment

17. Spawn **Contact Enricher** (max_turns: 20):
```
Task tool:
  description: "Deduplicate and enrich leads with contact info"
  subagent_type: "general-purpose"
  max_turns: 20
  prompt: |
    You are the Contact Enricher for the Lead Getter Rig.
    Read your full instructions at: .claude/agents/contact-enricher.md

    ## Your Task
    Consolidate all raw discovery files, deduplicate, apply the max leads
    cap, then enrich each lead with email/phone/social via Apify and WebFetch.

    ## Input Files (read these yourself)
    - Run plan: output/<run-slug>/research/run-plan.md
    - Raw Google Maps: output/<run-slug>/research/raw-google-maps.json
    - Raw Instagram: output/<run-slug>/research/raw-instagram.json (may not exist)
    - Raw YouTube: output/<run-slug>/research/raw-youtube.json (may not exist)
    - Raw B2B: output/<run-slug>/research/raw-b2b.json (may not exist)
    - API token: .env

    ## Output Files (write these yourself)
    - output/<run-slug>/research/enriched-leads.json

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Total leads after dedup: [count]
    - Leads with verified contact: [count]
    - Leads needing manual check: [count]
    - Enrichment cost used: ~$[X]
    - Issues: [any problems encountered]
```

18. Verify `research/enriched-leads.json` exists

### Mode Branch
- If `mode: quick` → skip to **Phase Q: Quick Output**
- If `mode: full` → continue to Phase 5

### Phase 5: Qualification

19. Spawn **Qualifier Agent** (max_turns: 25):
```
Task tool:
  description: "Score leads and write cold email hooks"
  subagent_type: "general-purpose"
  max_turns: 25
  prompt: |
    You are the Qualifier Agent for the Lead Getter Rig.
    Read your full instructions at: .claude/agents/qualifier-agent.md

    ## Your Task
    Analyze each enriched lead, detect pain signals via shallow WebFetch checks,
    score fit 1-10, pick the recommended rig, and write the cold_email_hook.
    Discard leads scoring below 5.

    ## Input Files (read these yourself)
    - Lead criteria: config/lead-criteria.md
    - Run plan: output/<run-slug>/research/run-plan.md
    - Enriched leads: output/<run-slug>/research/enriched-leads.json

    ## Output Files (write these yourself)
    - output/<run-slug>/research/qualified-leads.json

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Leads qualified: [count]
    - Leads discarded: [count]
    - Issues: [any problems encountered]
```

20. Verify `research/qualified-leads.json` exists

### Phase 6: List Build

21. Spawn **List Builder** (max_turns: 20):
```
Task tool:
  description: "Build lead cards, CSV, and run summary"
  subagent_type: "general-purpose"
  max_turns: 20
  prompt: |
    You are the List Builder for the Lead Getter Rig.
    Read your full instructions at: .claude/agents/list-builder.md

    ## Your Task
    Write a lead card for each qualified lead, a master CSV, a run summary,
    and update the cumulative Apify usage log.

    ## Input Files (read these yourself)
    - Qualified leads: output/<run-slug>/research/qualified-leads.json
    - Run plan: output/<run-slug>/research/run-plan.md
    - Lead criteria: config/lead-criteria.md
    - Apify usage log: output/apify-usage.md (may not exist yet -- create if missing)

    ## Output Files (write these yourself)
    - output/<run-slug>/leads/cards/<slug>.md (one per lead)
    - output/<run-slug>/leads/leads.csv
    - output/<run-slug>/leads/run-summary.md
    - output/apify-usage.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of all paths]
    - Lead cards written: [count]
    - Issues: [any problems encountered]
```

22. Verify `leads/leads.csv` and `leads/run-summary.md` exist

### Phase 7: Quality Gate (MANDATORY)

23. Spawn **Quality Reviewer** (model: opus, max_turns: 20):
```
Task tool:
  description: "Quality gate review"
  subagent_type: "general-purpose"
  model: "opus"
  max_turns: 20
  prompt: |
    You are the Quality Reviewer (QAS) for the Lead Getter Rig.
    Read your full instructions at: .claude/agents/quality-reviewer.md

    ## Your Task
    Review all lead cards, the CSV, and run summary for quality.
    Check that every hook is specific, every contact field is populated
    or properly marked manual-check, and the Apify cost is logged.

    ## Files to Review (read these yourself)
    - Lead criteria: config/lead-criteria.md
    - All lead cards: output/<run-slug>/leads/cards/ (read all .md files)
    - CSV: output/<run-slug>/leads/leads.csv
    - Run summary: output/<run-slug>/leads/run-summary.md
    - Usage log: output/apify-usage.md

    ## Return Format
    Return ONLY:
    ## QAS REVIEW: APPROVED (or BLOCKED)
    [If BLOCKED: list specific issues with file paths]
    [If APPROVED: brief summary]
```

24. If APPROVED: proceed to Phase 8
25. If BLOCKED: re-spawn **Qualifier Agent** and/or **List Builder** with QAS feedback. Max 1 fix iteration.

### Phase Q: Quick Output (quick mode only)

Reached from Mode Branch after Phase 4. Skips pain signal analysis.

Q1. Spawn **List Builder** (max_turns: 15) using `enriched-leads.json` directly:
```
Task tool:
  description: "Build quick lead list (no qualification)"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the List Builder for the Lead Getter Rig (quick mode).
    Read your full instructions at: .claude/agents/list-builder.md

    ## QUICK MODE DIFFERENCES
    - Input is enriched-leads.json (NOT qualified-leads.json)
    - Do NOT write pain_signals or cold_email_hook fields -- leave blank
    - Do NOT write fit_score -- leave blank
    - Note in run-summary.md: "Quick mode -- no pain signal analysis. Run in full mode for hooks."
    - Skip lead cards entirely -- only write leads.csv and run-summary.md

    ## Input Files (read these yourself)
    - Enriched leads: output/<run-slug>/research/enriched-leads.json
    - Run plan: output/<run-slug>/research/run-plan.md
    - Lead criteria: config/lead-criteria.md
    - Apify usage log: output/apify-usage.md (may not exist yet)

    ## Output Files (write these yourself)
    - output/<run-slug>/leads/leads.csv
    - output/<run-slug>/leads/run-summary.md
    - output/apify-usage.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Q2. Verify `leads/leads.csv` exists.

Q3. Report results and stop. Do NOT run Phase 5-7 in quick mode.

### Phase 8: Delivery

26. Verify all files:
    - `output/<run-slug>/leads/leads.csv`
    - `output/<run-slug>/leads/run-summary.md`
    - `output/<run-slug>/leads/cards/` (at least one .md file)
    - `output/apify-usage.md`

27. Report results to user:
```
Lead run complete: [niche] in [location]

[N] leads ready in output/<run-slug>/leads/

Files:
- Master list: leads/leads.csv (open in any spreadsheet app)
- Run summary: leads/run-summary.md (your top leads + stats)
- Lead cards: leads/cards/ ([N] files, one per lead)
- Apify usage: output/apify-usage.md (cumulative cost log)

Top leads this run:
[List top 3 from run summary with business name, rig, and hook]

Next steps:
1. Open leads/run-summary.md to see your top 5 leads
2. For each lead, open their card in leads/cards/<slug>.md
3. Copy the hook as your email opener
4. Run the recommended rig with the lead's URL
```
