# AARRR (Pirate Metrics)

> A five-stage funnel framework for measuring startup growth — Acquisition, Activation, Retention, Revenue, Referral — introduced by Dave McClure.

## Overview

AARRR (often called "Pirate Metrics" because of how it sounds when you say it) is a framework introduced by Dave McClure for breaking down a startup's growth into five measurable stages. Each stage represents a step in the customer lifecycle, and each has its own key metrics.

The framework is valuable because it forces startups to think about growth as a funnel with distinct, measurable stages — rather than obsessing over a single number like "total users" (a classic [vanity metric](../comparisons/vanity-vs-actionable-metrics.md)). By measuring each stage separately, you can identify exactly where users drop off and focus [Build-Measure-Learn](../concepts/build-measure-learn.md) experiments on the weakest link.

AARRR provides the concrete metrics for [Innovation Accounting](../concepts/innovation-accounting.md) and is the most common way to populate the "Key Metrics" block of a [Lean Canvas](lean-canvas.md).

## How to Use

### The Five Stages

| Stage | Question | Example Metrics |
|---|---|---|
| **Acquisition** | How do users find you? | Website visits, app downloads, sign-up page views, by channel |
| **Activation** | Do users have a good first experience? | Completed onboarding, first key action taken, time-to-value |
| **Retention** | Do users come back? | DAU/MAU, week-1/month-1 retention, churn rate |
| **Revenue** | Do users pay? | Conversion to paid, ARPU, LTV, MRR |
| **Referral** | Do users tell others? | NPS, referral rate, viral coefficient (k-factor) |

### Step-by-Step

1. **Define one key metric per stage** for your product. Be specific: not "retention" but "% of users active in week 2 after sign-up."
2. **Measure the conversion between stages**. What % of acquired users activate? What % of activated users retain?
3. **Identify the worst drop-off**. That's your bottleneck. Focus experiments there first.
4. **Run experiments** to improve the bottleneck. Use the [BML loop](../concepts/build-measure-learn.md).
5. **Iterate**: once the bottleneck improves, the next-worst stage becomes the new focus.

### Which Stage to Focus On

- **Pre-[Product-Market Fit](../concepts/product-market-fit.md)**: Focus on **Retention** and **Activation** first. If users don't retain, acquisition is a leaky bucket.
- **Post-PMF**: Shift focus to **Acquisition** and **Revenue** to scale.
- **Referral** is the multiplier. A product with strong referral can grow with minimal acquisition spend.

## Key Points

- **Retention is the foundation**. Without retention, all other metrics are vanity. You're filling a leaky bucket.
- **Measure by cohort**, not in aggregate. "Total users" always goes up. "Week-4 retention for March cohort" tells you if you're actually improving.
- **Each stage has different levers**. Acquisition is marketing. Activation is onboarding UX. Retention is product value. Revenue is pricing. Referral is delight.
- **Not all stages matter equally at every phase**. A pre-PMF startup measuring acquisition ROI is optimizing prematurely.
- **The funnel is a simplification**. Real user journeys are messier. But the framework forces clarity about what matters.

> **isskar.fr application**: Set up a dashboard with one metric per AARRR stage. Start with retention — if week-1 retention is below 40%, focus all experiments there. Don't invest in acquisition until retention is healthy.

## Connections

- [Innovation Accounting](../concepts/innovation-accounting.md) — AARRR provides the concrete metrics for Innovation Accounting
- [Build-Measure-Learn](../concepts/build-measure-learn.md) — experiments target specific AARRR stages
- [Lean Canvas](lean-canvas.md) — AARRR populates the Key Metrics block
- [Product-Market Fit](../concepts/product-market-fit.md) — retention and referral are PMF signals
- [North Star Metric](north-star-metric.md) — often chosen from within the AARRR framework
- [Vanity vs. Actionable Metrics](../comparisons/vanity-vs-actionable-metrics.md) — AARRR emphasizes actionable, per-stage metrics

## Sources

- Seeded from general knowledge. Key reference: Dave McClure's "Startup Metrics for Pirates" (2007 presentation).

---
*Last updated: 2026-04-13*
