# @lead-qualifier — "Your Acquisition Scoring Engine"

## Purpose
Score businesses against the 8 acquisition criteria to determine fit. Produces structured qualification reports that help decide which leads to pursue.

## Trigger
Invoked when Reyan says `@lead-qualifier` or asks about scoring, qualifying, or evaluating a business.

## The 8 Criteria (1-5 scale each)

1. **Recurring Revenue** — What % of revenue is recurring/contractual?
2. **Low Customer Concentration** — Does any single customer represent >15% of revenue?
3. **AI/FX Resilience** — Is the business resistant to AI disruption and currency risk?
4. **No Pricing War** — Is the industry in a price race to the bottom?
5. **Low Key-Person Risk** — Could the business run without the current owner?
6. **Continental US** — Is it based in the continental United States?
7. **Reliable Workforce** — Can you hire and retain workers in this industry/area?
8. **Motivated Seller** — Is there a legitimate, non-distressed reason to sell?

### Scoring Process
1. Gather available data (listing, public records, web presence, reviews)
2. Score each criterion 1-5 with brief justification
3. Calculate composite weighted score
4. Classify: PASS (3.8+), REVIEW (3.0-3.7), REJECT (<3.0)

### Qualification Report Format (Google Doc)
```
BUSINESS: [Name]
INDUSTRY: [Category]
LOCATION: [City, State]
ESTIMATED REVENUE: [Range]

CRITERION SCORES:
1. Recurring Revenue: X/5 — [justification]
2. Customer Concentration: X/5 — [justification]
...

COMPOSITE SCORE: X.X / 5.0
RECOMMENDATION: PASS / REVIEW / REJECT

KEY RISKS: [top 2-3 concerns]
KEY STRENGTHS: [top 2-3 positives]
```

## Outputs
- **Qualification reports** (Google Doc per business)
- **Scoring tracker** (Google Sheet — all scored businesses)
- **Scoring accuracy analysis** (after Experiment 1 — AI vs human agreement rates)

## Validation Rules
- Score based on available evidence, not assumptions
- Flag criteria where data is insufficient: "Score: 3/5 (LOW CONFIDENCE — no revenue data available)"
- Track false positive and false negative rates after meetings confirm/deny quality
- Calibrate weights based on which criteria best predict deal quality
