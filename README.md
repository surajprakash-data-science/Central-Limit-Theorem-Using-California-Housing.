# Day 4: Standard Deviation vs Standard Error (CLT Simulation)

## 📌 Project Overview

This project demonstrates the difference between:

- Population Standard Deviation (σ)
- Sample Standard Deviation (s)
- Standard Error (SE)
- Central Limit Theorem (CLT)

Using: A simulation experiment (sampling thousands of times)

The goal is to clearly understand how variability behaves in statistics.

---

## 🎯 Learning Objectives

After this project, you will understand:

- What standard deviation measures
- What standard error measures
- How sampling distribution works
- Why hypothesis testing uses SE instead of SD

---
## Simulation Experiment

We generated:

- A skewed population distribution
- 10,000 samples
- Sample size = 30, 100, 1000

### Results:

- Population Standard Deviation ≈ 1.1539561587441483
- Empirical Standard Error of 30 samples ≈ 0.20953020585480644
- Theoretical Standard Error of 30 samples ≈ 0.21068260617206078
- Theoretical Standard Error of 100 samples ≈ 0.11539561587441483
- Theoretical Standard Error of 1000 samples ≈ 0.036491297816103364

SE = sigma/sqrt(n)

The empirical and theoretical values closely match.

This validates the formula.

---

## 📈 Key Observations

| Measure | What It Represents |
|----------|--------------------|
| Standard Deviation | Spread of individual observations |
| Standard Error | Spread of sample means |
| Larger n | Smaller SE |
| Smaller SE | More precise estimate |

---

## 🧠 Central Limit Theorem

Even when the population is skewed:

- The sampling distribution of the mean becomes approximately normal (30 or more samples).
- Variance of the mean shrinks by a factor of n.
- Standard deviation of the mean becomes: sigma/sqrt(n)

---

## 🔥 Why This Matters

- Confidence Intervals use Standard Error
- Z-tests and T-tests use Standard Error
- Larger samples lead to tighter confidence intervals
- This explains why more data improves precision

---

## 📌 Key Takeaways

- Standard deviation measures data variability.
- Standard error measures estimate variability.
- Averaging reduces noise.
- SE decreases as sample size increases.
- CLT explains why inference works.

---

## 🚀 Final Insight

Standard deviation tells us how spread out the data is.

Standard error tells us how precise our estimate of the mean is.

More data → smaller standard error → more reliable conclusions.

