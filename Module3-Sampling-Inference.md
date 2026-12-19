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

---

# Module 3 questions from the two scanned papers

## 9. June 2024 Q.5 b: is the die unbiased? (even number, 99 percent)

181 even numbers in 324 throws. H0: p = 1/2 (unbiased). H1: p is not 1/2. Two tailed at 1 percent, critical value 2.58.

p-hat = 181/324 = 0.5586.
SE = sqrt(p0 q0 / n) = sqrt(0.25/324) = 0.02778.
z = (0.5586 - 0.5)/0.02778 = **2.11**.

|z| = 2.11 < 2.58, so we **accept H0 at 1 percent**: it is reasonable to think the die is unbiased at this level.

**Compare with Dec 2023 Q.5 b**, which is the same data at 5 percent: there |z| = 2.11 > 1.96 and we reject. The lesson to write is that the same data can reject at 5 percent and accept at 1 percent, because the critical value is stricter.

## 10. June 2024 Q.5 c: did tea consumption decrease after the excise duty?

Before: 800 of 1000 = 0.80. After: 800 of 1200 = 0.6667. One tailed test at 1 percent, critical value 2.33.

Pooled proportion p = (800 + 800)/(1000 + 1200) = 1600/2200 = 0.7273.
SE = sqrt[p(1-p)(1/n1 + 1/n2)] = sqrt[0.7273(0.2727)(1/1000 + 1/1200)] = sqrt(0.19835 x 0.0018333) = 0.01907.
z = (0.80 - 0.6667)/0.01907 = **6.99**.

6.99 > 2.33, so we **reject H0**. There is a **significant decrease** in tea consumption after the increase in duty.

## 11. June 2024 Q.6 a: coin tossed 1000 times, 540 heads

H0: p = 0.5. p-hat = 0.54, SE = sqrt(0.25/1000) = 0.01581, z = (0.54 - 0.5)/0.01581 = **2.53**.

At 5 percent (1.96): 2.53 > 1.96, so **reject H0**, the coin is not unbiased.
At 1 percent (2.58): 2.53 < 2.58, so **accept H0**.

State the level you are asked for. This question appears in Dec 2023 Q.6 b and in this paper.

## 12. June 2024 Q.6 c: two samples of workers' wages

Company 1: n1 = 1000, mean 50, sd 15. Company 2: n2 = 1500, mean 45, sd 20. Test at 95 percent, critical 1.96.

SE = sqrt(s1^2/n1 + s2^2/n2) = sqrt(225/1000 + 400/1500) = sqrt(0.225 + 0.2667) = sqrt(0.4917) = 0.7012.
z = (50 - 45)/0.7012 = **7.13**.

7.13 > 1.96, so **the mean wage differs significantly** between the two companies.

## 13. Dec 2024 Q.5 a: five definitions

**(i) Null hypothesis (H0):** the statement that there is no difference or no effect, for example "the coin is unbiased, p = 0.5". It is the hypothesis we test.

**(ii) A statistic:** any function of the sample values that does not contain unknown parameters, for example the sample mean x-bar. It is a random variable with its own distribution.

**(iii) Standard error:** the standard deviation of the sampling distribution of a statistic. For the sample mean, SE = sigma/sqrt(n), or s/sqrt(n) when sigma is unknown. It measures how much a statistic varies from sample to sample.

**(iv) Level of significance:** the probability, fixed in advance, of rejecting a true null hypothesis. Written as alpha, usually 0.05 or 0.01. It fixes the critical region.

**(v) Test of significance:** a rule based on sample data that decides whether to accept or reject a hypothesis, by comparing the computed test statistic with a critical value at a chosen level.

## 14. Dec 2024 Q.5 b: coin tossed 400 times, 216 heads

p-hat = 216/400 = 0.54, SE = sqrt(0.25/400) = 0.025, z = (0.54 - 0.5)/0.025 = **1.60**.

1.60 < 1.96, so we **accept H0**: the coin may be regarded as unbiased at 5 percent.

## 15. Dec 2024 Q.5 c: physical defect in two cities

City A: 20 percent of 900. City B: 18.5 percent of 1600. At 5 percent.

p1 = 0.20, p2 = 0.185. Pooled p = (180 + 296)/2500 = 476/2500 = 0.1904.
SE = sqrt[0.1904 x 0.8096 x (1/900 + 1/1600)] = sqrt(0.15415 x 0.0017361) = 0.01636.
z = (0.20 - 0.185)/0.01636 = **0.917**.

0.917 < 1.96, so the difference is **not significant** at 5 percent.

## 16. Dec 2024 Q.6 a: four more definitions

**Type I error:** rejecting H0 when it is actually true. Its probability is alpha, the level of significance. Also called the producer's risk.

**Type II error:** accepting H0 when it is actually false. Its probability is beta. Also called the consumer's risk.

**Statistical hypothesis:** an assumption or statement about the parameters of a population distribution, for example mu = 50, which we test using sample data.

**Critical region:** the set of values of the test statistic for which H0 is rejected. Its boundary is the critical value, and its area is alpha.

**Alternative hypothesis (H1):** the statement that contradicts H0, for example mu not equal to 50. It may be one tailed or two tailed.

## 17. Dec 2024 Q.6 b: is 51 marks a random sample from a population with mean 50?

n = 100, x-bar = 51, s = 6, mu = 50.
SE = 6/10 = 0.6, z = (51 - 50)/0.6 = **1.667**.

1.667 < 1.96, so we **accept H0**: the sample could well have come from a population with mean 50.

## 18. Dec 2024 Q.6 c: engine defects in two types of aircraft

5 in 100 against 7 in 200. At 0.05.

p1 = 0.05, p2 = 0.035. Pooled p = 12/300 = 0.04.
SE = sqrt[0.04 x 0.96 x (1/100 + 1/200)] = sqrt(0.0384 x 0.015) = 0.024.
z = (0.05 - 0.035)/0.024 = **0.625**.

0.625 < 1.96, so there is **no significant difference** between the two aircraft types.

Note: June 2024 Q.5 a of this paper asks only for "error", which the scan renders incompletely. It is the standard "define Type I and Type II errors" question, answered in section 16 above.
