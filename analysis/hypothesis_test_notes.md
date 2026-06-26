# ✅ **analysis/hypothesis_test_notes.md**

# **Hypothesis Testing Notes (Task 6 & Task 7)**

This document summarizes the hypothesis framework (Task 6) and the statistical test results (Task 7) for evaluating whether the **Treatment onboarding experience** improves the **Paid Conversion Rate**, the primary success metric for this experiment.

---

# ## **1. Metric Being Tested**
**Paid Conversion Rate**  
Formula:  
\[
\text{Paid Conversion Rate} = \frac{\text{converted\_to\_paid}}{\text{total users}}
\]

**Reason for choosing this metric:**

- It directly impacts revenue  
- It reflects the success of the entire onboarding funnel  
- It is the primary business outcome the experiment aims to improve  
- Leadership’s decision to launch the new onboarding flow depends on this metric  

---

# ## **2. Hypotheses (Task 6)**

### **Null Hypothesis (H₀)**  
The Treatment onboarding experience does **not** increase paid conversion rate compared to Control.  
\[
H_0: p_{treatment} \le p_{control}
\]

### **Alternate Hypothesis (H₁)**  
The Treatment onboarding experience **increases** paid conversion rate.  
\[
H_1: p_{treatment} > p_{control}
\]

### **Test Type**  
**One‑tailed two‑proportion z‑test**  
Reason: The business only cares if Treatment **improves** conversion, not just changes it.

### **Significance Level**  
\[
\alpha = 0.05
\]

---

# ## **3. Test Inputs (Task 7)**

| Metric | Control | Treatment |
|--------|----------|------------|
| Conversions (x) | **22** | **50** |
| Sample size (n) | **693** | **715** |
| Conversion rate | **0.0317** | **0.0699** |

---

# ## **4. Test Output**

Using a one‑tailed two‑proportion z‑test:

| Statistic | Value |
|-----------|--------|
| **Z‑statistic** | **3.2519** |
| **P‑value** | **0.000573** |

---

# ## **5. Decision Rule**

- If **p < 0.05** → Reject H₀  
- If **p ≥ 0.05** → Fail to reject H₀  

### **Result:**  
Since **p = 0.000573 < 0.05**, we **Reject the Null Hypothesis**.

There is strong statistical evidence that **Treatment significantly improves paid conversion rate**.

---

# ## **6. Interpretation Logic**

### **What the result means statistically**
- Treatment conversion rate (6.99%) is more than **double** the Control rate (3.17%).  
- The z‑score of 3.25 indicates the difference is unlikely due to chance.  
- The p‑value (< 0.001) confirms strong evidence in favor of Treatment.

### **What the result means for the business**
- The new onboarding experience **successfully increases monetization**.  
- This improvement is statistically reliable and meaningful.  
- If guardrail metrics (refunds, support tickets, engagement) show **no harm**, the business should **strongly consider launching Treatment**.

### **If guardrails fail**
- Even with higher conversion, the onboarding flow should **not** be launched if it increases refunds, support load, or reduces engagement.

---

# ## **7. Evidence Screenshot**

The hypothesis test output (conversion counts, sample sizes, z‑statistic, p‑value) has been saved as:

```
screenshots/hypothesis_test_output.png
```

This screenshot serves as visual evidence of the statistical test performed.

---

# ## **8. Final Conclusion**

The Treatment onboarding experience **significantly improves paid conversion rate** at the 95% confidence level.  
Pending guardrail validation, the Treatment experience is a strong candidate for rollout.

---

