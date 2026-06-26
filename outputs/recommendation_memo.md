# Recommendation Memo
**To:** Leadership / Product Decision Makers  
**From:** Business Analytics Team  
**Re:** Onboarding & Activation Campaign — Launch Decision  
**Date:** June 2025  

---

## Executive Summary

The new onboarding and activation campaign produced a statistically significant **121% improvement** in paid conversion rate (Control: 3.17% → Treatment: 6.99%, p < 0.001). User engagement scores also improved significantly. However, the Treatment group experienced a **69% increase in support ticket rate** and a **53% reduction in revenue per converted user**, indicating that while the campaign drives more conversions, it may be attracting lower-value users and creating friction in the experience. The recommendation is a **conditional launch with monitoring**, specifically targeting Free-plan and Referral-channel users where the lift is highest and risk is lowest.

---

## 1. North Star Metric

**Paid Conversion Rate** was selected as the North Star metric because it directly measures whether the campaign achieves its business objective: turning trial and free users into paying customers. It is the most direct link between campaign effectiveness and revenue growth.

- Other funnel metrics (landing page visits, trial starts, onboarding completion) are *leading indicators* but not the final business outcome.  
- ARPU and revenue per converted user are *revenue quality* metrics that complement the North Star but can be confounded by mix effects.  
- Engagement score is a *health metric* that predicts future retention but does not directly measure monetization.

**Risk of blind optimization:** Maximizing conversion rate without guardrails could attract low-quality users who churn quickly, inflate refunds, or inflate support costs — ultimately destroying unit economics.

---

## 2. KPI Tree Summary

The KPI tree breaks the North Star (Paid Conversion Rate) into three primary driver groups:

**Funnel Progression** → Landing Page Visit Rate, Trial Start Rate, Onboarding Completion Rate  
**Revenue Quality** → ARPU, Revenue per Converted User, Days to Convert  
**User Experience** → Engagement Score, Support Ticket Rate, Refund Rate  

Guardrail metrics include: Refund Rate (<2%), Support Ticket Rate (not to exceed Control level), and Segment-level Conversion Decline (no segment should regress).

---

## 3. Experiment Result Summary

| Metric | Control | Treatment | Delta | Direction |
| --- | --- | --- | --- | --- |
| **Users** | 693 | 715 | +22 | — |
| **Landing Page Visit Rate** | 63.6% | 72.4% | +8.8 pp | BETTER |
| **Trial Start Rate** | 25.1% | 29.0% | +3.9 pp | BETTER |
| **Onboarding Completion Rate** | 15.7% | 21.1% | +5.4 pp | BETTER |
| **Paid Conversion Rate** | **3.17%** | **6.99%** | **+3.82 pp** | **BETTER** |
| **ARPU** | **$51.75** | **$53.88** | **+$2.13** | BETTER |
| **Revenue per Converted User** | **$1,630.10** | **$770.41** | **–$859.69** | **WORSE** |
| **Refund Rate** | **0.00%** | **0.42%** | **+0.42 pp** | WATCH |
| **Support Ticket Rate** | **14.7%** | **24.8%** | **+10.1 pp** | **WORSE** |
| **Avg Engagement Score** | **57.03** | **62.93** | **+5.90** | BETTER |
| **Avg Days to Convert** | **8.86** | **6.40** | **–2.46** | BETTER |

---

## 4. Hypothesis Test Interpretation

A one-tailed Z-test for difference in proportions was performed on the primary metric (Paid Conversion Rate).

- **Z-statistic: 3.2519**
- **P-value: 0.000573**
- **95% CI for lift: (+1.56 pp, +6.15 pp)**

**Result: Reject H0.** The Treatment group conversion rate is statistically significantly higher than the Control group at the 0.05 significance level. This result is robust.

---

## 5. Guardrail Analysis

### Guardrail 1 — Support Ticket Rate
Control: 0.22 avg tickets/user | Treatment: 0.37 avg tickets/user | **p < 0.0001 (significant)**

The Treatment group generated significantly more support tickets. This suggests the new onboarding experience — while effective at converting users — creates friction or confusion that drives support demand. This is a **material risk** to operational cost and user satisfaction.

### Guardrail 2 — Refund Rate
Control: 0.00% | Treatment: 0.42% | **Chi2 p = 0.26 (not significant)**

Three refund requests in the Treatment group versus zero in Control. While the chi-square test is not significant (likely due to low absolute numbers), this metric should be watched closely in a full launch. Currently not a blocking concern.

### Guardrail 3 — Revenue per Converted User
Control: $1,630 | Treatment: $770 | **Decline of 53%**

This is the most significant guardrail concern. Treatment converts more users, but those users generate substantially less revenue per head. This could reflect a mix shift toward lower-tier plan users (Free plan treatment conversion rate jumped from 3.1% to 9.3%) or shorter commitment periods. Total revenue impact may be neutral or negative despite higher conversion volume.

---

## 6. Segment-Level Insights

**By Region:** Treatment outperforms in all regions. North (8.9%) and South (7.7%) show strongest conversion lift.

**By Device:** Treatment improvement is strongest on Mobile (7.4% vs 2.6%) and Tablet (7.1% vs 1.8%). Desktop improvement is more modest.

**By Traffic Source:** Referral users in Treatment convert at 11.0% vs 2.5% in Control — the single strongest segment response. Organic (+4.3 pp) and Paid Search (+5.0 pp) also respond well.

**By Plan Type:** Free-plan users in Treatment convert at 9.3% (Control: 3.1%) — a 200% lift. Basic and Premium plan users show more modest improvements.

**Key insight:** The campaign is most effective for Free-plan Referral users on Mobile. These segments could be prioritized for an initial launch to maximize ROI while monitoring guardrails.

---

## 7. Final Recommendation

### Decision: CONDITIONAL LAUNCH — Target Free & Referral Segments First

**Rationale:**
1. The primary metric (conversion rate) shows a large, statistically significant improvement.
2. Engagement and funnel metrics broadly improved.
3. However, the support ticket rate increase is significant and the revenue per converted user decline of 53% is a serious revenue quality concern.

**Recommended Action Plan:**
1. **Phase 1 (Immediate):** Launch the campaign for Free-plan users acquired via Referral channels on Mobile — the highest-lift, highest-volume segment. Monitor support ticket rate and revenue quality closely.
2. **Phase 2 (30 days):** If Phase 1 support ticket rate stabilizes below the control baseline and revenue per converted user improves, expand to Organic and Paid Search traffic.
3. **Do not launch broadly** until the support ticket rate increase is investigated and addressed (likely a UX/help content issue in the new onboarding flow).
4. **Investigate revenue per converted user** — determine whether this is a plan mix issue, a pricing issue, or a user quality issue.

---

## 8. Risks and Limitations

- **Revenue quality risk:** Higher conversion volume with lower revenue per user could be revenue-neutral or negative. Further cohort analysis of 90-day LTV is needed.
- **Support cost risk:** A 69% increase in support ticket rate significantly increases operational costs. Root cause analysis is essential.
- **Short observation window:** 30-day data may not capture full churn or lifetime value dynamics.
- **Novelty effect:** Treatment users may exhibit higher early engagement due to the new experience rather than sustained behavior change.
- **Missing data:** 18 records missing device_type and 24 missing traffic_source — segment-level conclusions should be interpreted with this caveat.
- **Statistical test:** The Z-test assumes independence and approximate normality. With 72 total conversions, results are robust but powered primarily by the conversion count difference.

---

## 9. Next Steps

1. Root cause analysis of the support ticket spike in Treatment
2. 90-day LTV cohort study for Treatment converters
3. Pricing/plan analysis — understand why revenue per converted user is lower
4. UX review of the new onboarding flow based on support ticket themes
5. Phase 1 launch with real-time monitoring dashboard
6. Set up automated alerts for support ticket rate and refund rate thresholds