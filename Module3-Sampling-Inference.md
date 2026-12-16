# Module 3: Sampling Theory and Tests of Significance

Covers the Module 3 questions: statistical hypothesis, null hypothesis, critical region, test of significance, significance level, Type I and Type II errors, sampling distribution, standard error, and the large sample z tests for a mean, a proportion and the difference between two proportions.

---

## 1. The definitions that carry 6 marks (asked in almost every paper)

### Statistical hypothesis
A statement or assumption about the population parameter (for example the population mean, or the proportion of defectives) which may or may not be true, and which we test using sample data.

**Example:** "The die is unbiased" means p = 1/2.

### Null hypothesis (H0)
The hypothesis that there is **no difference** or **no effect**. It is the statement we assume to be true until the sample evidence proves otherwise. It always contains an equality sign.

**Example:** H0 : p = 0.5 (the coin is unbiased).

### Alternative hypothesis (H1)
The hypothesis that contradicts H0. It is accepted when H0 is rejected. It contains an inequality.

**Example:** H1 : p not equal to 0.5.

### Test of significance
A procedure that uses sample data to decide whether the difference between an observed sample value and the assumed population value is due to **chance** (sampling fluctuation) or is **real**. If the difference is too large to be explained by chance, the difference is called significant and H0 is rejected.

### Critical region
The set of values of the test statistic that leads to the **rejection** of H0. Its area is equal to the level of significance. The values separating the critical region from the acceptance region are called **critical values**.

### Level of significance
The probability of rejecting H0 when it is actually true. Common values are 5 percent (z = 1.96) and 1 percent (z = 2.58). It is decided by the experimenter **before** looking at the data.

### Type I and Type II errors

| | H0 is true | H0 is false |
|---|---|---|
| **Reject H0** | **Type I error** (probability alpha) | correct decision |
| **Accept H0** | correct decision | **Type II error** (probability beta) |

**Memory line:** *Type I is a false alarm (rejecting a true null). Type II is a missed catch (accepting a false null).*

## 2. Sampling distribution and standard error

**Sampling distribution:** the probability distribution of a statistic (such as the sample mean) over all possible samples of the same size drawn from the population.

**Standard error:** the standard deviation of the sampling distribution of a statistic. It measures how much the statistic varies from sample to sample.

**Standard error of the mean:** SE = sigma / square root of n, where sigma is the population standard deviation and n is the sample size.

**Key point to write:** as n increases, the standard error **decreases** as 1 over square root of n. Quadrupling the sample size halves the standard error.

## 3. Central limit theorem (CLT)

**Statement:** If a random sample of size n (n large, in practice n >= 30) is drawn from any population with mean mu and variance sigma squared, then the sample mean follows a normal distribution with mean mu and variance sigma squared divided by n.

**In symbols:** Xbar is approximately Normal(mu, sigma squared / n), so **Z = (Xbar - mu) / (sigma / square root of n)** is standard normal.

**Why it matters:** the parent population need not be normal. This is what lets us use the normal table for almost any data once the sample is large.

## 4. The z tests (large sample, n >= 30)

**Test for a single mean:**
Z = (Xbar - mu) / (sigma / square root of n)

**Test for a single proportion:**
Z = (p hat - p) / square root of (p q / n), where q = 1 - p

**Test for the difference between two proportions:**
Z = (p1 hat - p2 hat) / square root of (p q (1/n1 + 1/n2)), where p = (n1 p1 hat + n2 p2 hat) / (n1 + n2) is the pooled proportion

**Test for the difference between two means:**
Z = (Xbar1 - Xbar2) / square root of (sigma1 squared / n1 + sigma2 squared / n2)

**Decision rule to write every time:**
- If |Z| > 1.96, reject H0 at 5 percent.
- If |Z| > 2.58, reject H0 at 1 percent.
- For a one tailed test use 1.645 at 5 percent and 2.33 at 1 percent.

---

## 5. Solved: is the die unbiased? (Dec 2023 Q.5 b)

**Problem.** In 324 throws of a six faced die an odd number turned up 181 times. Is it reasonable to think the die is unbiased at the 5 percent level?

**Step 1: hypotheses.**
- H0 : the die is unbiased, so p = 1/2
- H1 : the die is biased, so p not equal to 1/2

**Step 2: the observed proportion.**
p hat = 181/324 = **0.5586**

**Step 3: standard error.**
SE = square root of (p q / n) = square root of (0.5 x 0.5 / 324) = square root of 0.0007716 = **0.0278**

**Step 4: test statistic.**
Z = (0.5586 - 0.5) / 0.0278 = **2.11**

**Step 5: conclusion.** At 5 percent the critical value is 1.96. Since 2.11 > 1.96, H0 is **rejected**.

**Answer:** the die is **not unbiased**, so it is reasonable to conclude the die is biased.

## 6. Solved: two types of aircraft (Dec 2023 Q.5 c)

**Problem.** One type develops engine trouble in 5 out of 100 flights, another in 7 out of 200. Is there a significant difference at 5 percent?

**Step 1: proportions.** p1 hat = 5/100 = 0.05, p2 hat = 7/200 = 0.035

**Step 2: pooled proportion.** p = (5 + 7)/(100 + 200) = 12/300 = **0.04**, so q = 0.96

**Step 3: standard error.**
SE = square root of (0.04 x 0.96 x (1/100 + 1/200)) = square root of (0.0384 x 0.015) = square root of 0.000576 = **0.024**

**Step 4: test statistic.**
Z = (0.05 - 0.035) / 0.024 = **0.625**

**Step 5: conclusion.** 0.625 < 1.96, so H0 is **accepted**.

**Answer:** there is **no significant difference** between the two types of aircraft as far as engine defects are concerned.

## 7. Solved: is the coin unbiased? (Dec 2023 Q.6 b)

**Problem.** A coin is tossed 1000 times and heads turns up 540 times. Test at 1 percent.

**Step 1:** H0 : p = 0.5, H1 : p not equal to 0.5

**Step 2:** p hat = 0.54

**Step 3:** SE = square root of (0.25/1000) = **0.01581**

**Step 4:** Z = (0.54 - 0.50) / 0.01581 = **2.53**

**Step 5:** at 1 percent the critical value is 2.58. Since 2.53 < 2.58, H0 is **accepted**.

**Answer:** the coin **may be regarded as unbiased** at the 1 percent level.

**Marks tip:** this is the classic trap. The same data would reject at 5 percent but not at 1 percent. Always compare with the critical value for the level **asked**.

## 8. Solved: opinion in two localities (Dec 2023 Q.6 c)

**Problem.** 600 voters in one locality and 400 in another favour a party with 55 percent and 48 percent respectively. Test at 1 percent whether there is a difference.

**Step 1:** p1 hat = 0.55, p2 hat = 0.48

**Step 2:** pooled p = (600 x 0.55 + 400 x 0.48)/1000 = (330 + 192)/1000 = **0.522**, q = 0.478

**Step 3:** SE = square root of (0.522 x 0.478 x (1/600 + 1/400)) = square root of (0.2495 x 0.004167) = **0.03224**

**Step 4:** Z = (0.55 - 0.48)/0.03224 = **2.171**

**Step 5:** 2.171 < 2.58, so H0 is **accepted**.

**Answer:** there is **no significant difference** in the opinion of the two localities at the 1 percent level.

## 9. Solved: 9000 throws of a die (Dec 2025 Q.5 b)

**Problem.** A die is thrown 9000 times and 3 or 4 turned up 3240 times. Is the die unbiased at 5 percent (Z = 1.96)?

**Step 1:** H0 : p = 1/3 (two faces out of six), H1 : p not equal to 1/3

**Step 2:** p hat = 3240/9000 = **0.36**

**Step 3:** SE = square root of ((1/3)(2/3)/9000) = square root of (0.2222/9000) = **0.004969**

**Step 4:** Z = (0.36 - 0.3333)/0.004969 = **5.37**

**Step 5:** 5.37 > 1.96, so H0 is **rejected**.

**Answer:** the die is **not unbiased**.

## 10. Solved: wages in two companies (Dec 2025 Q.5 c)

**Problem.** 1000 workers of one company have mean wage Rs 50 with SD 15; 1500 workers of another have mean Rs 45 with SD 20. Test at 1 percent.

**Step 1:** H0 : the mean wages are equal, H1 : they differ.

**Step 2:** SE = square root of (15 squared/1000 + 20 squared/1500) = square root of (0.225 + 0.2667) = square root of 0.4917 = **0.7012**

**Step 3:** Z = (50 - 45)/0.7012 = **7.13**

**Step 4:** 7.13 > 2.58, so H0 is **rejected**.

**Answer:** the mean rate of wages **does vary** significantly between the two companies.

## 11. Solved: sample mean life of tubes (Dec 2025 Q.6 a)

**Problem.** Tubes have mean life 800 hours and SD 60. A sample of 16 is taken. Find the probability that the sample mean is (i) between 790 and 810, (ii) less than 785, (iii) more than 820. Given Phi(0.67) = 0.2486, Phi(1) = 0.3413, Phi(1.33) = 0.4082.

**Step 1: standard error.** SE = 60 / square root of 16 = 60/4 = **15**

**Step 2: convert to z.** Z = (Xbar - 800)/15

- (i) For 790: z = -0.67; for 810: z = +0.67. P = 2 x 0.2486 = **0.4972**
- (ii) For 785: z = -1. P(Xbar < 785) = 0.5 - 0.3413 = **0.1587**
- (iii) For 820: z = 1.33. P(Xbar > 820) = 0.5 - 0.4082 = **0.0918**

**Memory line:** *Divide sigma by root n first, then use the normal table. Forgetting root n is the most common mistake in this question.*

## 12. Solved: thread has become inferior? (Dec 2025 Q.6 b)

**Problem.** Mean breaking strength is 275.6 g with SD 39.7. A sample of 36 pieces shows mean 253.2 g. At 5 percent, can we conclude the thread is inferior?

**Step 1:** H0 : mu = 275.6 (no change), H1 : mu < 275.6 (**one tailed**, because "inferior" means less)

**Step 2:** SE = 39.7/square root of 36 = 39.7/6 = **6.6167**

**Step 3:** Z = (253.2 - 275.6)/6.6167 = **-3.385**

**Step 4:** for a one tailed test at 5 percent the critical value is **1.645**. |Z| = 3.385 > 1.645, so H0 is **rejected**.

**Answer:** yes, the thread **has become inferior**.

## 13. Solved: girls better than boys? (Dec 2025 Q.6 c)

**Problem.** 32 boys have mean grade 72 with SD 8; 36 girls have mean 75 with SD 6. Test at 1 percent whether girls perform better.

**Step 1:** H0 : the means are equal, H1 : girls' mean is greater (**one tailed**)

**Step 2:** SE = square root of (8 squared/32 + 6 squared/36) = square root of (2 + 1) = **1.7321**

**Step 3:** Z = (75 - 72)/1.7321 = **1.732**

**Step 4:** for a one tailed test at 1 percent the critical value is **2.33**. Since 1.732 < 2.33, H0 is **accepted**.

**Answer:** we **cannot conclude** that the performance of girls is better than boys at the 1 percent level.

## 14. Quick revision lines

- H0 always has an equality; H1 has the inequality, and the inequality decides one tail or two tail.
- Type I = rejecting a true H0 (alpha). Type II = accepting a false H0 (beta).
- SE of the mean = sigma / root n. It shrinks as root n.
- Large sample means n >= 30, and then z is used.
- Two tailed critical values: 1.96 at 5 percent, 2.58 at 1 percent. One tailed: 1.645 and 2.33.
- Always state H0, H1, the test statistic, the critical value, then the conclusion in words.
