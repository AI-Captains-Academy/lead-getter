# Lead Getter Rig

**Find pitch-ready leads for cold outreach in any niche.**

Drop in a niche and location, get back a list of businesses with verified contact info, specific pain signals, and a pre-written cold email hook for each one -- all formatted to hand off directly to the other Armory rigs.

---

## What It Does

The Lead Getter Rig finds businesses that have observable problems matching the services you sell. Instead of a generic list of emails, you get:

- **Verified contact info** (email, phone, or LinkedIn)
- **Specific pain signals** ("14 Google reviews vs. competitor average of 180+")
- **A cold email hook** already written for each lead
- **A recommended rig** telling you which Armory rig to run on this prospect

---

## Quick Start

### 1. Copy the Rig and Open It in Claude Code
```bash
git clone https://github.com/AI-Captains-Academy/lead-getter.git
cd lead-getter
claude
```

### 2. Add Your Apify Token (Once)
In the `lead-getter` folder, create a file named `.env` with one line:
```
APIFY_TOKEN=your_token_here
```
Get your token at https://console.apify.com/account/integrations. The token can spend Apify credit, so keep it in this file, never in the chat. Git skips `.env`, so it stays on your machine.

### 3. Setup (Once)
```
/setup
```
Configure your niche, location, active rigs, and budget.

### 4. Find Leads
```
/find-leads
```
Runs with your defaults. Takes 5-15 minutes. Costs $0.50-$2.00 in Apify credits.

### 5. Review and Pitch
Open `output/<run-slug>/leads/run-summary.md` to see your top leads.
Open any `leads/cards/<slug>.md` for the full card with hook and next steps.

---

## Command Reference

| Command | What It Does |
|---------|-------------|
| `/setup` | Configure the rig once |
| `/find-leads` | Run with defaults |
| `/find-leads dentists "Austin TX"` | Override niche and location |
| `/find-leads --budget 1.00 --max 20` | Set budget and lead count |
| `/find-leads --rigs "aeo-audit"` | Only find leads for one specific rig |
| `/find-leads --quick` | Fast run, no hooks (just names + contact info) |
| `/find-leads --no-linkedin` | Disable LinkedIn for this run |

---

## Requirements

- **[Claude Code](https://code.claude.com/docs/en/setup)** CLI installed and configured
- **[Git](https://git-scm.com/downloads)**, to copy the rig
- **Node.js 20.6+** (for the Apify runner script)
- **Apify account** (free at apify.com -- $5/mo in credits included)
- **Apify API token** stored in `.env` as `APIFY_TOKEN` (Quick Start, step 2)
- Optional: the `mcpc` tool, which the rig uses to look up a scraper's settings. If it's missing, the rig asks before installing it.

Recommended: Apify Starter plan ($39/mo) for regular use.

---

## How It Connects to Other Rigs

Each lead card tells you exactly which Armory rig to run and gives you the opening hook:

```
Recommended rig: aeo-audit
Cold email hook:
  "Peak Plumbing has 14 Google reviews -- competitors in Denver
   average 180+. When I searched for plumbers on ChatGPT, Peak
   Plumbing didn't appear in the results."

Next steps:
1. Copy the hook above as your email opening line
2. Run /run-audit with URL: peakplumbingdenver.com
3. Use the hook in the cover letter opener
```

The Lead Getter feeds every other rig in the Armory.

---

## Output

```
output/
  apify-usage.md          # Running cost log across all runs
  plumbers-denver-2026-03-01/
    leads/
      leads.csv           # Full spreadsheet (open in Excel/Sheets)
      run-summary.md      # Stats + top 5 leads + next steps
      cards/
        peak-plumbing-denver.md
        mountain-view-plumbing.md
        ...
```

---

## Credits

Inspired by the [safe-agentic-workflow](https://github.com/bybren-llc/safe-agentic-workflow) pattern by Bybren LLC.
