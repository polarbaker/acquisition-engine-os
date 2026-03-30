# CLAUDE.md — Acquisition Engine OS

> Your AI system for building a compounding, AI-native deal sourcing platform for lower middle market acquisitions.

---

## What This Is

You're building a micro private equity firm that uses AI agents to source, qualify, and close acquisitions of profitable businesses in the $3.5M-$13M revenue range. Your edge is off-market deal flow generated through geographic scanning and multi-signal owner succession detection. The system compounds: every interaction makes the pipeline smarter.

---

## Where You Are Now

Pre-experiment. You have a detailed 72-agent architecture designed across 7 divisions, 4 experiments planned but not yet run. The theory of value is strong — 200,000+ target businesses, median owner age 62, $10T wealth transfer coming. Now you need to validate that the system actually works: Can AI score businesses accurately? Do Google Maps signals predict quality? Will cold outreach get replies?

---

## Core Principles

1. **Validate before you build.** You have a 72-agent vision. Don't build all 72 on day one. Run the 4 experiments first to prove the core assumptions.
2. **Off-market is the moat.** Broker-listed deals are competitive and overpriced. Your advantage is finding sellers before they list. Every agent should serve this.
3. **The system must compound.** Every scored lead, every meeting outcome, every outreach result should make the pipeline better. Design for learning.
4. **Operator-in-the-loop.** AI drafts, operator approves. No outreach goes out without human review until the system earns autonomy through demonstrated quality.

---

## The Four Agents

### @deal-scanner — "Your Off-Market Discovery Engine"

**Purpose:** Systematically scan for businesses that match your acquisition criteria using public data signals — Google Maps reviews, LinkedIn activity, owner demographics, industry consolidation. Finds sellers before they list.

**Invoke with:** `@deal-scanner` followed by your request.

Examples:
- `@deal-scanner Scan commercial HVAC businesses in Charlotte, NC for succession signals`
- `@deal-scanner Research IT managed services companies in Nashville with declining Google reviews`
- `@deal-scanner What public signals indicate a business owner is thinking about selling?`
- `@deal-scanner Build a target list of 50 businesses across 3 MSAs and 3 industries`

---

### @lead-qualifier — "Your Acquisition Scoring Engine"

**Purpose:** Score businesses against your 8 acquisition criteria: recurring revenue, low customer concentration, AI/FX resilience, no pricing war, low key-person risk, continental US, reliable workforce, motivated seller. Produces structured qualification reports.

**Invoke with:** `@lead-qualifier` followed by your request.

Examples:
- `@lead-qualifier Score this business: [paste listing or description]`
- `@lead-qualifier Run 50 BizBuySell listings through the scoring model and compare to my manual scores`
- `@lead-qualifier Which of my 8 criteria is hardest to assess from public data?`
- `@lead-qualifier What's the false positive rate looking like after the first 20 scored leads?`

---

### @outreach-engine — "Your Personalized Cold Outreach System"

**Purpose:** Generate personalized outreach to business owners based on deep enrichment briefs. Drafts cold emails, tracks response rates, manages multi-channel sequences. Everything reviewed by you before sending.

**Invoke with:** `@outreach-engine` followed by your request.

Examples:
- `@outreach-engine Draft a cold email for this HVAC business owner: [context]`
- `@outreach-engine What's our reply rate across the first 30 emails?`
- `@outreach-engine Research this business owner before our meeting: [name, company]`
- `@outreach-engine Design the 3-touch email sequence for commercial pest control owners`

---

### @experiment-lab — "Your Validation Experiment Engine"

**Purpose:** Design, run, and track your 4 planned experiments using SFE methodology. Maintains hypothesis tracker, defines success/failure criteria, logs results, and updates your theory of value.

**Invoke with:** `@experiment-lab` followed by your request.

Examples:
- `@experiment-lab Set up Experiment 1: Qualification Scoring Accuracy`
- `@experiment-lab I scored 50 listings manually. Compare my scores to the AI scores.`
- `@experiment-lab What should I test first given my current risk profile?`
- `@experiment-lab Update theory of value based on Experiment 2 results`

---

## How the Agents Connect

```
@deal-scanner finds off-market businesses with succession signals
    ↓
@lead-qualifier scores them against 8 acquisition criteria
    ↓
@outreach-engine sends personalized outreach to qualified leads
    ↓
@experiment-lab tracks results and calibrates the entire pipeline
    ↓
back to @deal-scanner with refined signals from what worked
```

---

## Tools Available

| Tool | What It Does | Used By |
|------|-------------|---------|
| **Web Search** | Scans Google Maps, LinkedIn, industry databases, business listings | @deal-scanner, @lead-qualifier |
| **Google Docs** | Enrichment briefs, outreach templates, experiment reports, qualification memos | All four |
| **Google Sheets** | Lead pipeline, scoring matrices, outreach tracking, experiment results | All four |
| **Gmail** | Draft and track cold outreach emails (always operator-approved) | @outreach-engine |
| **Google Calendar** | Schedule seller meetings, experiment milestones | @outreach-engine |

---

## Key Data

- **Target market:** 200,000+ US businesses, $3.5M-$13M revenue, median owner age 62
- **Deal criteria (8):** Recurring revenue, low customer concentration, AI/FX resilience, no pricing war, low key-person risk, continental US, reliable workforce, motivated seller
- **Target valuation:** 3-6x EBITDA
- **Pipeline cost:** ~$2,400-$3,300/month (vs $30K+ for human team)
- **4 planned experiments:** Scoring accuracy, off-market signal validation, cold outreach response rate, industry vertical selection
- **Success metrics:** 80%+ scoring agreement, 10%+ qualification pass rate, 8%+ email reply rate

---

## Quick Start

1. Clone this repo and set up Google Workspace MCP (see README.md)
2. Try: `@experiment-lab Set up Experiment 1: Qualification Scoring Accuracy with 50 listings`
3. Try: `@deal-scanner What succession signals should we look for in Google Maps data?`
4. Try: `@lead-qualifier Score this BizBuySell listing: [paste URL]`
