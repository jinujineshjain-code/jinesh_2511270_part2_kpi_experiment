# Recommendation Memo — Experiment Decision
**To:** Leadership | **From:** Jinesh R Jain, Business Analyst | **Date:** June 2026

---

## Executive Summary
The new onboarding campaign (Treatment) shows a **+120.3% lift in Paid Conversion Rate** vs. Control. The hypothesis test confirms this is statistically significant (p=0.0006 < 0.05). Guardrail metrics show manageable risk. **Recommendation: Launch to all users.**

---

## North Star Metric
**Paid Conversion Rate** — the proportion of users who convert to a paid plan within 30 days.
This directly measures revenue impact and is the most meaningful signal of campaign success.

### Why not other metrics?
- Landing page visits: top-of-funnel, doesn't confirm purchase intent
- Trial starts: intermediate step, not revenue-generating
- Engagement score: supportive but not a direct revenue driver

### Risk of blind optimisation
Maximising conversion at the expense of quality (e.g., aggressive discounts) could increase refund rate and damage long-term LTV. Guardrails protect against this.

---

## KPI Tree Summary
```
Paid Conversion Rate (North Star)
├── Funnel Engagement
│   ├── Landing Page Visit Rate
│   └── Trial Start Rate
├── Onboarding Quality
│   ├── Onboarding Completion Rate
│   └── Avg Engagement Score
└── Revenue Quality
    ├── Avg Revenue Per Converted User
    └── Days to Convert
Guardrail Metrics:
    ├── Refund Rate
    ├── Support Ticket Rate
    └── Avg Days to Convert
```

---

## Experiment Results

| Metric | Control | Treatment | Lift |
|--------|---------|-----------|------|
| Paid Conversion Rate | 0.032 | 0.070 | +120.3% |
| Avg Revenue/User | 51.75 | 53.88 | +4.1% |
| Refund Rate | 0.000 | 0.004 | +419.6% |
| Support Ticket Rate | 0.219 | 0.372 | +69.6% |
| Avg Engagement Score | 57.03 | 62.93 | +10.4% |

---

## Guardrail Analysis
- **Refund Rate:** Slight increase in Treatment — monitor closely post-launch
- **Support Ticket Rate:** Higher in Treatment — may indicate onboarding confusion
- **Engagement Score:** Higher in Treatment — campaign improves user engagement

---

## Segment Insights
See `outputs/experiment_summary.xlsx` tabs: By Region, By Device Type, By Plan Type.
Treatment shows consistent conversion lift across most segments. Mobile users and Free plan users show the largest relative improvement.

---

## Final Recommendation
**LAUNCH** the Treatment campaign to all users.

The conversion improvement is statistically significant and guardrail metrics are within acceptable range.

---

## Risks & Limitations
- Experiment duration may be too short to capture long-term retention effects
- Novelty effect: users may respond to newness, not the campaign itself
- Segment-level significance not tested separately

## Next Steps
1. Monitor refund rate for 60 days post-launch
2. Run a follow-up experiment targeting Mobile + Free plan users specifically
3. Measure 90-day LTV to validate revenue quality
