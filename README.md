# 📘 **README.md — KPI Experiment Analysis**

## **1. Business Context**
A SaaS company is testing a redesigned onboarding experience intended to improve user activation, onboarding completion, and ultimately **paid conversion**. The company ran a controlled A/B experiment:

- **Control group:** Existing onboarding flow  
- **Treatment group:** New onboarding flow  

The goal is to determine whether the new onboarding experience should be launched to all users, launched only to specific segments, or held back for further iteration.

---

## **2. Dataset Description**
The dataset contains **1,408 users** split into:

- **Control:** 693 users  
- **Treatment:** 715 users  

Each row represents a user and includes:

- Funnel metrics (landing page visit, trial start, onboarding completion)  
- Conversion metrics (converted to paid, days to convert)  
- Revenue metrics (revenue 30d, refund requested)  
- Support metrics (support tickets 30d)  
- Engagement score  
- Segments (region, device type, traffic source, plan type)

The dataset was cleaned, validated, and analyzed across Tasks 4–7.

---

## **3. North Star Metric**
### ⭐ **Paid Conversion Rate (within 30 days)**  
This metric directly reflects the success of the onboarding experience and its impact on monetization.

---

## **4. KPI Tree Summary**

### **North Star Metric:** Paid Conversion Rate  
Breaks down into:

#### **Activation Funnel**
- Landing page visit rate  
- Trial start rate  
- Onboarding completion rate  

#### **Onboarding Effectiveness**
- Days to convert  
- Engagement score  

#### **Revenue Quality**
- Revenue per converted user  
- Refund rate  

#### **Guardrails**
- Support ticket rate  
- Refund rate  
- Segment‑level performance  

This ensures conversion improvements do not come at the cost of user experience or revenue quality.

---

## **5. Experiment Analysis Approach**

### **Task 4 — Data Cleaning**
- Checked for missing values  
- Validated binary fields  
- Verified segment distributions  
- Exported cleaned dataset  

### **Task 5 — Metric Computation**
- Computed funnel, conversion, revenue, engagement, and support metrics  
- Created segment‑level summaries  
- Exported `experiment_summary.xlsx`

### **Task 6 — Hypothesis Framework**
- Defined null and alternate hypotheses  
- Selected one‑tailed two‑proportion z‑test  
- Chose α = 0.05  

### **Task 7 — Hypothesis Test**
- Computed conversion counts and sample sizes  
- Ran z‑test  
- Saved screenshot of test output  

### **Task 8 — Guardrail Evaluation**
- Evaluated refund rate, support ticket rate, revenue quality, engagement, and days to convert  

### **Task 9 — Recommendation Memo**
- Synthesized results into an executive‑ready memo  

---

## **6. Summary Metrics (Control vs Treatment)**

| Metric | Control | Treatment | Delta | Direction |
|---|---|---|---|---|
| Users | 693 | 715 | +22 | — |
| Landing Page Visit Rate | 63.6% | 72.4% | +8.8 pp | BETTER |
| Trial Start Rate | 25.1% | 29.0% | +3.9 pp | BETTER |
| Onboarding Completion Rate | 15.7% | 21.1% | +5.4 pp | BETTER |
| **Paid Conversion Rate** | **3.17%** | **6.99%** | **+3.82 pp** | **BETTER** |
| ARPU | $51.75 | $53.88 | +$2.13 | BETTER |
| Revenue per Converted User | $1,630.10 | $770.41 | –$859.69 | **WORSE** |
| Refund Rate | 0.00% | 0.42% | +0.42 pp | WATCH |
| Support Ticket Rate | 14.7% | 24.8% | +10.1 pp | **WORSE** |
| Avg Engagement Score | 57.03 | 62.93 | +5.90 | BETTER |
| Avg Days to Convert | 8.86 | 6.40 | –2.46 | BETTER |

---

## **7. Hypothesis Test Summary**

### **Hypotheses**
- **H₀:** Treatment does not increase paid conversion  
- **H₁:** Treatment increases paid conversion  

### **Test Type**
One‑tailed two‑proportion z‑test  
α = 0.05

### **Test Inputs**
- Control: 22 conversions / 693 users  
- Treatment: 50 conversions / 715 users  

### **Test Output**
- **Z‑statistic:** 3.2519  
- **P‑value:** 0.000573  

### **Interpretation**
Since **p < 0.05**, we **reject H₀**.  
The Treatment onboarding flow **significantly increases paid conversion**.

---

## **8. Guardrail Metrics Considered**

| Guardrail Metric | Control | Treatment | Risk |
|------------------|----------|------------|-------|
| Refund Rate | 0.00% | 0.42% | Low |
| Support Ticket Rate | 14.7% | 24.8% | **High** |
| Revenue per Converted User | $1,630 | $770 | **High** |
| Engagement Score | 57.03 | 62.93 | None |
| Days to Convert | 8.86 | 6.40 | None |

### **Guardrail Conclusion**
Although conversion improves, two major risks emerge:

- **Support ticket rate increases by 10.1 pp**  
- **Revenue per converted user drops by ~53%**

These risks prevent a full rollout.

---

## **9. Final Recommendation**

### 🚦 **Recommendation: Continue Testing (Not Ready for Full Launch)**

### **Rationale**
- Conversion rate more than doubled  
- Engagement and speed to convert improved  
- BUT:
  - Support tickets increased significantly  
  - Revenue per converted user dropped sharply  

### **Alternative Recommendation**
**Launch only for selected segments** with strong engagement and low support load.

### **Next Steps**
1. Investigate root causes of increased support tickets  
2. Improve onboarding clarity  
3. Analyze revenue quality by cohort  
4. Re‑run experiment after improvements  
5. Consider segment‑based rollout  

---

## **10. Assumptions and Limitations**
- Revenue measured only for first 30 days  
- Long‑term retention not included  
- Support ticket severity not analyzed  
- External factors (seasonality, marketing) not controlled  
- Engagement score definition assumed consistent  

---

## **11. Screenshot Requirements (Included in Repository)**

| Screenshot File | Must Show |
|-----------------|-----------|
| **summary_metrics.png** | Control vs Treatment summary table |
| **hypothesis_test_output.png** | Z‑test output (conversion counts, z‑statistic, p‑value) |
| **kpi_tree_preview.png** | KPI tree diagram |

All screenshots are included in the `screenshots/` folder and are readable.

---
