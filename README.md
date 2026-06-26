# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation
**Student:** Jinesh R Jain | **ID:** 2511270 | **Module:** 6

---
## Business Context
A subscription-based digital product company ran an A/B experiment on its onboarding campaign.
- **Control:** Existing onboarding experience
- **Treatment:** New campaign experience
- **Goal:** Determine whether to launch the new campaign to all users

## Tools Used
Python (pandas, scipy, openpyxl, matplotlib), Excel, Claude AI

## Dataset
- **File:** campaign_experiment_data.xlsx | **Rows:** 1408 | **Columns:** 16
- Key fields: user_id, experiment_group, visited_landing_page, started_trial, completed_onboarding, converted_to_paid, revenue_30d, refund_requested, support_tickets_30d, engagement_score, days_to_convert

## Data Quality
- No duplicate user_ids found
- Missing values: `days_to_convert` is NaN for non-converting users (expected)
- Groups balanced: Control=693, Treatment=715
- Revenue outliers clipped at 99th percentile in analysis

## North Star Metric
**Paid Conversion Rate** — directly ties campaign success to revenue.

## KPI Tree Summary
- Primary drivers: Funnel Engagement, Onboarding Quality, Revenue Quality
- Guardrail metrics: Refund Rate, Support Ticket Rate, Days to Convert
- See `outputs/kpi_tree.png`

## Hypothesis Test Summary
- **Test:** Two-proportion Z-test (one-tailed, α=0.05)
- **Metric:** Paid Conversion Rate
- **Control:** 0.0317 | **Treatment:** 0.0699 | **Lift:** +120.28%
- **Z-stat:** 3.2519 | **P-value:** 0.0006
- **Result:** Reject H₀ — statistically significant improvement

## Guardrail Metrics
| Metric | Control | Treatment | Risk |
|--------|---------|-----------|------|
| Refund Rate | 0.000 | 0.004 | ⚠ Monitor |
| Support Tickets | 0.219 | 0.372 | ⚠ Monitor |
| Engagement Score | 57.03 | 62.93 | ✅ Improved |

## Final Recommendation
**LAUNCH** — Treatment shows significant conversion improvement with acceptable guardrail metrics.

## Assumptions & Limitations
- 30-day revenue window may not reflect long-term LTV
- Novelty effect not controlled for
- Segment-level significance not separately tested

## Screenshots
- `screenshots/summary_metrics.png` — Control vs Treatment metrics table
- `screenshots/hypothesis_test_output.png` — Z-test result
- `screenshots/kpi_tree_preview.png` — KPI tree diagram
