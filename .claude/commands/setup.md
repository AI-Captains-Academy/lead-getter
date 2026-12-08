# /setup -- Lead Getter Configuration Wizard

Walk the member through configuring their Lead Getter instance. Fills out `config/lead-criteria.md` with niche, location, active rigs, Apify credentials, and budget settings.

## Input: $ARGUMENTS

No arguments expected. This is an interactive wizard.

## Context Rules (MANDATORY)

Follow the Context Engineering rules in CLAUDE.md:
- This command runs directly (no agent spawning needed)
- Write the completed config to `config/lead-criteria.md`

## Pipeline

### Step 1: Welcome

Tell the member:

```
Welcome to Lead Getter setup.

This rig finds pitch-ready leads for your outreach -- businesses with
specific, observable problems that match the services you sell.

I'll ask a few questions to configure your targeting. This only needs
to be done once. You can override niche and location on any individual run.

You'll need an Apify account to run this rig:
- Free at apify.com -- includes $5/month in credits
- Starter plan ($39/mo) recommended for regular use
- Get your API token at: https://console.apify.com/account/integrations
```

### Step 2: Collect Information

Ask for the following. Collect in order:

**Your Business**
1. What's your name?
2. What's your business or agency name?

**Default Targeting**
3. What's your primary niche? (e.g., "dentists", "plumbers", "yoga studios", "coaches", "ecommerce brands", "restaurants")
   - This is the default -- you can override it on any run
4. What's your default location? (city and state/country, e.g., "Denver, CO" or "London, UK")
5. How many leads do you want per run? (default: 25, max: 50)

**Which Rigs Do You Sell?**
6. Which rigs do you currently use or plan to sell? (select all that apply)
   - AEO Audit
   - Funnel Builder
   - Content Repurposing
   - Content Strategy
   - Email Automation

   This determines which pain signals the rig looks for and which rigs it recommends for each lead.

**Budget**
7. What's your max Apify spend per run? (in USD, e.g., "$2.00")
   - Typical run cost: $0.50-$2.00 for 25-50 enriched leads
   - Your $5/mo free credit covers 2-5 runs/month; Starter ($39/mo) covers 20-50 runs/month

**LinkedIn**
8. Do you want to include LinkedIn/B2B database leads? (yes / no)
   - LinkedIn scraping requires more Apify budget and works best for professional services niches
   - Recommended: yes for B2B niches (agencies, SaaS, professional services); no for local service businesses

Never ask for the Apify token in the chat. It can spend money on the
member's Apify account. The member adds it to `.env` themselves (Step 4).

### Step 3: Write Config

Write to `config/lead-criteria.md`:

```markdown
# Lead Criteria

## Member
- Name: [answer]
- Business: [answer]

## Default Targeting
- Default niche: [answer]
- Default location: [answer]
- Default max leads per run: [answer]

## Active Rigs
(These determine which pain signals to look for and which rigs to recommend)
[List each selected rig]
- aeo-audit
- funnel-builder
- content-repurposing
- content-strategy
- email-automation

## Budget
- Max budget per run: $[answer]

## LinkedIn
- LinkedIn enabled: [yes/no]

## Notes
[Any niche-specific notes the member added]
```

### Step 4: Check the Apify Token

Check that `.env` has a token, without printing it:

```bash
grep -q '^APIFY_TOKEN=.' .env 2>/dev/null && echo "token set" || echo "token missing"
```

Never read, print, or repeat the token.

If it prints "token set", tell them:
```
Your Apify token is in .env in this folder.
Git skips this file, so it stays on your machine only.
```

If it prints "token missing", tell them:
```
Your Apify token isn't set yet. Please don't paste it here in the chat.
Create a file called .env in this folder and add this line:
APIFY_TOKEN=your_token_here

Get your token at: https://console.apify.com/account/integrations
```

### Step 5: Confirm

Tell the member:

```
Setup complete. Your targeting config is saved at config/lead-criteria.md.

You can edit it anytime, or override niche/location when running.

To find leads:
  /find-leads                           -- run with default settings
  /find-leads dentists "Austin TX"      -- override niche and location
  /find-leads --budget 1.00 --max 20    -- run with custom budget/count
  /find-leads --quick                   -- fast run, no pain signal analysis

Tip: Run /find-leads once with default settings to validate your Apify
token and see what a run looks like. It will cost under $1.
```
