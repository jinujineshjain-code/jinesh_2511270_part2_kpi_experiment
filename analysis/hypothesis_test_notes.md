# Hypothesis Test Notes — Part 2: KPI Framework & A/B Test Analysis
**Student:** Jinesh R Jain | **ID:** 2511270

---

## Business Problem Statement
The company has run an A/B experiment on its onboarding and activation campaign.
- **Decision to make:** Should the new campaign (Treatment) be launched to all users?
- **Who it impacts:** All new users entering the onboarding funnel
- **Metric to improve:** Paid Conversion Rate (primary)
- **Risks to monitor:** Refund rate, support ticket rate, engagement score (guardrail metrics)
- **Evidence required:** Statistically significant improvement in conversion with no degradation in guardrail metrics

---

## Null & Alternate Hypothesis

| | Statement |
|-|-----------|
| **H₀ (Null)** | The Treatment campaign does NOT improve Paid Conversion Rate vs Control |
| **H₁ (Alternate)** | The Treatment campaign improves Paid Conversion Rate vs Control |

- **Test type:** One-tailed (we care if Treatment is *better*, not just different)
- **Significance level (α):** 0.05
- **Metric tested:** Paid Conversion Rate (`converted_to_paid`)

---

## Why Paid Conversion Rate?
This is the **North Star metric** — it directly measures whether the onboarding campaign achieves its goal (getting users to pay). All other funnel metrics (landing page visits, trial starts, onboarding completions) are intermediate steps that only matter if they lead to paid conversion.

---

## Test Results

| Parameter | Value |
|-----------|-------|
| Control conversion rate | 0.0317 (22/693) |
| Treatment conversion rate | 0.0699 (50/715) |
| Pooled proportion | 0.0511 |
| Standard error | 0.011742 |
| Z-statistic | 3.2519 |
| P-value (one-tailed) | 0.0006 |
| Decision rule | Reject H₀ if p-value < 0.05 |
| **Decision** | ✅ Reject H₀ — Treatment significantly improves conversion |

---

## Interpretation Logic
Since p-value (0.0006) < α (0.05), we reject the null hypothesis. The Treatment group shows a statistically significant improvement in Paid Conversion Rate. This is strong evidence that the new campaign improves conversion.

---

## Connection to Business Decision
A statistically significant improvement in conversion, **combined with acceptable guardrail metrics**, supports launching the Treatment campaign to all users.
