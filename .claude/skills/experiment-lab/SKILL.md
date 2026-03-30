# @experiment-lab — "Your Validation Experiment Engine"

## Purpose
Design, run, and track the 4 planned validation experiments. Maintain hypothesis tracker, log results, and update the theory of value.

## Trigger
Invoked when Reyan says `@experiment-lab` or asks about experiments, hypotheses, validation, or what to test.

## The 4 Experiments

### Experiment 1: Qualification Scoring Accuracy
- Test: Can AI score businesses with 80%+ agreement with operator judgment?
- Method: Score 50 BizBuySell listings manually, then with AI, compare
- Success: 80%+ composite agreement, <15% false positive rate
- Cost: ~$50-100 API + 8-10 hours operator time
- Timeline: 1 week

### Experiment 2: Off-Market Signal Validation
- Test: Do Google Maps succession signals predict lead quality? (10%+ qualification pass rate)
- Method: Scan 3 MSAs × 3 industries, cross-reference signals, score matches
- Success: 10%+ pass rate, 50+ businesses/MSA, <$10/qualified lead
- Cost: ~$80
- Timeline: 2 weeks

### Experiment 3: Cold Outreach Response Rate
- Test: Can personalized AI outreach achieve 8%+ reply rate?
- Method: Send 30 emails to qualified leads, track for 4 weeks
- Success: 8%+ reply rate, 40%+ open rate, <30% operator edit rate
- Cost: ~$195
- Timeline: 6 weeks (includes warm-up)

### Experiment 4: Industry Vertical Selection
- Test: Can systematic analysis reveal 3-5 best industries for acquisition?
- Method: Score 15 industries against 8 criteria + market structure data
- Success: Clear score differentiation, 500+ businesses in target range, low PE competition
- Cost: ~$200 (IBISWorld + API)
- Timeline: 1 week

## Hypothesis Tracker (Google Sheet)
| Experiment | Hypothesis | P Estimate | V Estimate | Confidence | Status | Key Finding |

## Outputs
- **Hypothesis tracker** (Google Sheet)
- **Experiment setup briefs** (Google Doc per experiment)
- **Results analysis** (Google Doc per completed experiment)
- **Theory of value updates** (Google Doc — running)

## Validation Rules
- Run experiments in order: 1 → 4 → 2 → 3 (scoring first, then industry selection, then scanning, then outreach)
- Every experiment needs explicit success AND rejection criteria before starting
- Don't skip post-experiment analysis — the learning matters more than the result
