# Module 4: Central Limit Theorem, Confidence Intervals, t Test, Chi Square and F Test

Covers the Module 4 questions: central limit theorem applied to a sample mean, confidence interval for the mean, small sample t test, chi square goodness of fit and the F test for comparing two variances.

---

## 1. Central limit theorem and the sample mean

**Statement:** for a random sample of size n from a population with mean mu and variance sigma squared, the sample mean is normally distributed with mean mu and variance sigma squared / n, when n is large.

**The working formula for every problem in this section:**

**Z = (Xbar - mu) / (sigma / square root of n)**

**Memory line:** *Divide sigma by root n first. That is the standard error, and it is the only thing that changes from Module 1 normal problems.*

## 2. Confidence interval for the mean

**When sigma is known and n is large (95 percent):**

CI = Xbar plus or minus 1.96 (sigma / square root of n)

**For 99 percent** replace 1.96 by **2.58**.

**When sigma is not known and n is small (t interval):**

CI = Xbar plus or minus t (s / square root of n), with n - 1 degrees of freedom

**How to write it:** state the level, the z or t value, the standard error, then give the interval as **lower limit to upper limit**.

## 3. Small sample t test

Used when n < 30 and the population standard deviation is unknown.

**Single mean:** t = (Xbar - mu) / (s / square root of n), with **n - 1** degrees of freedom, where s is the sample standard deviation.

**Sample standard deviation:** s = square root of ( sum of (x - Xbar) squared / (n - 1) )

**Difference of two means:** t = (Xbar1 - Xbar2) / square root of (s1 squared/n1 + s2 squared/n2)

**Paired test:** work out the differences first, then treat the differences as a single sample with mu = 0. This is the form used for "before and after" data such as the blood pressure question.

## 4. Chi square test

**Goodness of fit:** chi square = sum of (observed - expected) squared / expected

**Degrees of freedom** = number of classes minus the number of parameters estimated minus 1. For a binomial fit with 5 classes and one parameter p estimated, df = 5 - 1 - 1 = **3** in general, but when the total is fixed the usual exam value is **number of classes minus 2**; the paper gives df = 4, so use the value given in the question.

**Decision:** if the calculated value is greater than the table value, reject H0 (the fit is not good).

## 5. F test (comparison of two variances)

**F = larger variance / smaller variance**, with the degrees of freedom of the numerator and denominator.

Used for questions like "is batsman A more consistent than batsman B", because **consistency means smaller variance**.

**Decision:** if F is less than the table value, the difference in variances is **not** significant.

## 6. Solved: central limit theorem (Dec 2023 Q.7 a)

**Problem.** A random sample of size 64 is taken from an infinite population with mean 112 and variance 144. Using the central limit theorem, find the probability that the sample mean is greater than 114.5.

**Step 1:** mu = 112, sigma = square root of 144 = 12, n = 64

**Step 2:** SE = 12 / square root of 64 = 12/8 = **1.5**

**Step 3:** Z = (114.5 - 112)/1.5 = 2.5/1.5 = **1.667**

**Step 4:** P(Xbar > 114.5) = P(Z > 1.667) = 0.5 - Phi(1.67) = 0.5 - 0.4525 = **0.0475**

**Answer:** the probability is **0.0475**, that is about 4.75 percent.

## 7. Solved: central limit theorem, both limits (Dec 2025 Q.7 a)

**Problem.** An unknown distribution has mean 635 and SD 1.36. Samples of size 36 are drawn. Find the probability that the sample mean lies between 634.76 and 635.24. Given Phi(1.06) = 0.3554.

**Step 1:** SE = 1.36 / square root of 36 = 1.36/6 = **0.22667**

**Step 2:** For 634.76: z = (634.76 - 635)/0.22667 = **-1.06**. For 635.24: z = **+1.06**

**Step 3:** P = Phi(1.06) + Phi(1.06) = 2 x 0.3554 = **0.7108**

**Answer:** the probability is **0.7108**.

## 8. Solved: 95 percent confidence interval (Dec 2023 Q.8 a)

**Problem.** A sample 10, 12, 16, 19 is taken from a normal population with variance 6.25. Find the 95 percent confidence interval for the population mean.

**Step 1:** Xbar = (10 + 12 + 16 + 19)/4 = 57/4 = **14.25**

**Step 2:** sigma = square root of 6.25 = 2.5, n = 4, so SE = 2.5/2 = **1.25**

**Step 3:** CI = 14.25 plus or minus 1.96(1.25) = 14.25 plus or minus 2.45

**Answer:** the 95 percent confidence interval is **11.80 to 16.70**.

## 9. Solved: confidence interval for cables (Dec 2025 Q.7 b)

**Problem.** 60 cables have mean maximum load 11.09 tonnes and SD 0.73 tonnes. Find the 95 percent confidence interval.

**Step 1:** SE = 0.73 / square root of 60 = 0.73/7.746 = **0.09424**

**Step 2:** CI = 11.09 plus or minus 1.96(0.09424) = 11.09 plus or minus 0.1847

**Answer:** the 95 percent confidence interval is **10.905 to 11.275 tonnes**.

## 10. Solved: t test for the mean height (Dec 2023 Q.8 b and Dec 2025 Q.8 a)

**Problem.** Heights in inches: 63, 63, 66, 67, 68, 69, 70, 70, 71, 71. Test the hypothesis that the mean height of the population is 66 inches. Given t(0.05) = 2.262 for 9 degrees of freedom.

**Step 1: hypotheses.** H0 : mu = 66, H1 : mu not equal to 66 (two tailed)

**Step 2: sample mean.** Sum = 678, n = 10, so Xbar = **67.8**

**Step 3: sample standard deviation.** Deviations from 67.8 are -4.8, -4.8, -1.8, -0.8, 0.2, 1.2, 2.2, 2.2, 3.2, 3.2.
Sum of squares = 23.04 + 23.04 + 3.24 + 0.64 + 0.04 + 1.44 + 4.84 + 4.84 + 10.24 + 10.24 = **81.6**

s = square root of (81.6/9) = square root of 9.0667 = **3.0111**

**Step 4: test statistic.**
t = (67.8 - 66)/(3.0111/square root of 10) = 1.8/0.9522 = **1.890**

**Step 5: conclusion.** 1.890 < 2.262, so H0 is **accepted**.

**Answer:** the mean height of the population **may be taken as 66 inches**.

## 11. Solved: does the stimulus raise blood pressure? (Dec 2025 Q.7 c)

**Problem.** Changes in blood pressure for 12 patients: 5, 2, 8, -1, 3, 0, 6, -2, 1, 5, 0, 4. Can we conclude the stimulus increases blood pressure? t(0.05) = 2.201 for 11 degrees of freedom.

**Step 1: hypotheses.** H0 : mu = 0 (no change), H1 : mu > 0 (**one tailed**, because "increase" is a direction)

**Step 2: mean of the differences.** Sum = 31, n = 12, so Xbar = 31/12 = **2.5833**

**Step 3: standard deviation.** Sum of squared deviations = 104.915, so

s = square root of (104.915/11) = square root of 9.5377 = **3.0883**

**Step 4: test statistic.**
t = 2.5833/(3.0883/square root of 12) = 2.5833/0.8915 = **2.898**

**Step 5: conclusion.** 2.898 > 2.201, so H0 is **rejected**.

**Answer:** yes, we **can** conclude that the stimulus increases blood pressure.

## 12. Solved: fit a binomial distribution (Dec 2023 Q.7 c)

**Problem.** Four coins are tossed 100 times with results: 0 heads 5 times, 1 head 29, 2 heads 36, 3 heads 25, 4 heads 5. Fit a binomial distribution and find the theoretical frequencies.

**Step 1: find p from the mean.**
Mean = (0x5 + 1x29 + 2x36 + 3x25 + 4x5)/100 = 196/100 = **1.96**

For a binomial distribution mean = np, and n = 4, so **p = 1.96/4 = 0.49**, q = **0.51**

**Step 2: expected frequency** = 100 x 4Cx (0.49)^x (0.51)^(4-x)

| Heads (x) | Observed | Expected |
|---|---|---|
| 0 | 5 | **6.77** |
| 1 | 29 | **26.00** |
| 2 | 36 | **37.47** |
| 3 | 25 | **24.00** |
| 4 | 5 | **5.76** |

**Step 3: chi square.**
chi square = (5-6.77) squared/6.77 + (29-26) squared/26 + (36-37.47) squared/37.47 + (25-24) squared/24 + (5-5.76) squared/5.76
= 0.462 + 0.346 + 0.058 + 0.042 + 0.100 = **1.008**

**Step 4: conclusion.** The table value for 4 degrees of freedom at 5 percent is **9.49**. Since 1.008 < 9.49, the binomial distribution is a **good fit**.

**Answer:** the fitted distribution is Binomial(n = 4, p = 0.49) and the theoretical frequencies are 6.77, 26, 37.47, 24 and 5.76.

## 13. Solved: is batsman A more consistent? (Dec 2023 Q.7 b)

**Problem.** Runs scored: A = 40, 50, 35, 25, 60, 70, 65, 55; B = 60, 70, 40, 30, 50. Use 1 percent level (F(0.01, 4, 7) = 7.85).

**Step 1: what consistency means.** A more consistent batsman has a **smaller variance**. So test H0 : the two variances are equal, H1 : they differ.

**Step 2: statistics.**

| Batsman | n | Mean | Variance |
|---|---|---|---|
| A | 8 | 50 | **242.8571** |
| B | 5 | 50 | **250.0000** |

**Step 3: F.** F = 242.8571/250 = **0.971**

**Step 4: conclusion.** 0.971 < 7.85, so H0 is **accepted**. The variances do not differ significantly.

**Answer:** there is **no significant difference in consistency** between the two batsmen at the 1 percent level. (Note both have the same mean of 50, so on this data neither is proven better on either count.)

**Marks tip:** put the larger variance on top only when you are comparing with a one tailed table. Here F is close to 1, which already tells you the answer before you look at the table.

## 14. Quick revision lines

- CLT: SE = sigma/root n, then use the normal table.
- 95 percent uses 1.96, 99 percent uses 2.58. For a t interval use the t value with n - 1 df.
- t test is for n < 30 with sigma unknown; z test is for n >= 30.
- Paired data: take differences first, then test the mean difference against 0.
- Chi square = sum (O - E) squared / E. A small value means a good fit.
- F = larger variance / smaller variance. Consistency questions want the smaller variance.
- One tailed when the question says "more", "less", "better", "inferior"; two tailed when it says "differ" or "is it reasonable".

---

# Module 4 questions from the two scanned papers

## 13. June 2024 Q.7 a: is the company's claim of 1600 hours acceptable?

n = 25, x-bar = 1550, s = 120, claimed mu = 1600, at 5 percent. Use the t test because n is small and sigma is unknown.

H0: mu = 1600. H1: mu < 1600 (one tailed, since we are checking a claim of a long life).

SE = s/sqrt(n) = 120/5 = 24.
t = (1550 - 1600)/24 = **-2.083**, so |t| = 2.083.

t(24, 5 percent) = 2.064. Since 2.083 > 2.064, we **reject H0**: the claim of an average life of 1600 hours is **not acceptable** at 5 percent.

## 14. June 2024 Q.7 b: do two estimates of variance differ significantly?

Sample 1 (n = 8): 9, 11, 13, 11, 15, 9, 12, 14. Sample 2 (n = 7): 10, 12, 10, 14, 9, 8, 10.

Mean 1 = 11.75, variance 1 = 4.7857. Mean 2 = 10.4286, variance 2 = 3.9524.
F = larger variance / smaller variance = 4.7857/3.9524 = **1.211**.

Table value F(7, 6) at 5 percent = 4.21. Since 1.211 < 4.21, we **accept H0**: the two estimates of the population variance **do not differ significantly**.

## 15. June 2024 Q.7 c: are aircraft accidents uniform over the week?

Observed: Mon 15, Tue 19, Wed 13, Thu 12, Fri 16, Sat 15, Sun 10. Total = 100 over 7 days.

H0: accidents are uniformly distributed, so expected = 100/7 = 14.2857 each.

chi-square = sum (O - E)^2/E
= (0.714)^2/14.2857 + (4.714)^2/14.2857 + (-1.286)^2/14.2857 + (-2.286)^2/14.2857 + (1.714)^2/14.2857 + (0.714)^2/14.2857 + (-4.286)^2/14.2857
= **3.600**.

df = 7 - 1 = 6, and chi-square(6, 5 percent) = 12.59. Since 3.600 < 12.59, we **accept H0**: the accidents **are uniformly distributed** over the week.

## 16. June 2024 Q.8 a: are the two samples from the same normal population?

Sample 1: size 8, mean 9.6, variance 1.2. Sample 2: size 11, mean 16.5, variance 2.5. F(10, 7) at 5 percent = 3.64.

This is an F test on the variances.
F = 2.5/1.2 = **2.083**.

Since 2.083 < 3.64, we **accept H0**: the variances do not differ significantly, so the two samples **may be regarded as drawn from the same normal population**.

## 17. June 2024 Q.8 b: have the students benefited from coaching? (paired t test)

Test 1: 19, 23, 16, 24, 17, 18, 20, 18, 21, 19, 20
Test 2: 17, 24, 20, 24, 20, 22, 20, 20, 18, 22, 19

Differences d = Test 2 - Test 1: -2, 1, 4, 0, 3, 4, 0, 2, -3, 3, -1.

Mean of d = 1.0, standard deviation of d = 2.4083, n = 11.
t = 1.0/(2.4083/sqrt(11)) = **1.377**.

t(10, 5 percent) = 1.81. Since 1.377 < 1.81, we **accept H0**: the data **do not indicate that the students benefited** from coaching.

## 18. June 2024 Q.8 c: 95 percent confidence limits

n = 60, x-bar = 145, s = 40.
SE = 40/sqrt(60) = 5.164.
95 percent limits = 145 +/- 1.96(5.164) = 145 +/- 10.12, that is **134.88 to 155.12**.

## 19. Dec 2024 Q.7 a: central limit theorem, P(50 < x-bar < 56)

mu = 53, sigma^2 = 400 (so sigma = 20), n = 100.

By the central limit theorem, x-bar is approximately normal with mean mu and SE = sigma/sqrt(n) = 20/10 = 2.

z1 = (50 - 53)/2 = -1.5 and z2 = (56 - 53)/2 = 1.5.
P = 2 x Phi(1.5) = 2 x 0.4332 = **0.8664**.

## 20. Dec 2024 Q.7 c: fit a Poisson distribution and test the goodness of fit

Data: x = 0, 1, 2, 3, 4 with frequencies 419, 352, 154, 56, 19. Total N = 1000.

Mean = (0 + 352 + 308 + 168 + 76)/1000 = 904/1000 = **0.904**.

Expected frequency = N e^-m m^x/x!, giving 404.95, 366.07, 165.46, 49.86, 11.27, and 2.39 for x = 5 and above.

chi-square = (419-404.95)^2/404.95 + (352-366.07)^2/366.07 + (154-165.46)^2/165.46 + (56-49.86)^2/49.86 + (19-11.27)^2/11.27 + (0-2.39)^2/2.39
= **10.273**.

df = 5 - 1 = 4, and chi-square(4, 5 percent) = 9.49. Since 10.273 > 9.49, we **reject H0**: the Poisson distribution is **not a good fit** at 5 percent.

Note: if you merge the last two classes (x = 3 and 4) as many textbooks do, df becomes 3 and the value is compared with 7.815, which also rejects. Either way state the df you used.

## 21. Dec 2024 Q.8 a: 99 percent confidence limits for the mean height

n = 50, x-bar = 174.5 cm, s = 6.9 cm.
SE = 6.9/sqrt(50) = 0.9758.
99 percent limits = 174.5 +/- 2.58(0.9758) = 174.5 +/- 2.52, that is **171.98 to 177.02 cm**.

## 22. Dec 2024 Q.8 b: do the IQ data support a population mean of 100?

IQ: 70, 120, 110, 101, 88, 83, 95, 98, 107, 100. n = 10.

Mean = 97.2, s = 14.2735.
t = (97.2 - 100)/(14.2735/sqrt(10)) = **-0.620**.

|t| = 0.620 < t(9, 5 percent) = 2.262, so we **accept H0**: the data **support the assumption** of a population mean IQ of 100.

## 23. Dec 2024 Q.8 c: does the bean experiment support the 9:3:3:1 theory?

Expected in the ratio 9:3:3:1 out of 1600: 900, 300, 300, 100. Observed: 882, 313, 287, 118.

chi-square = (882-900)^2/900 + (313-300)^2/300 + (287-300)^2/300 + (118-100)^2/100
= 0.36 + 0.5633 + 0.5633 + 3.24 = **4.727**.

df = 4 - 1 = 3, and chi-square(3, 5 percent) = 7.815. Since 4.727 < 7.815, we **accept H0**: the experimental data **support the theory**.
