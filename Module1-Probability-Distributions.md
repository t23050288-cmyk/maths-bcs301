# Module 1: Random Variables and Probability Distributions

Covers every Module 1 question of the seven BCS301 papers: random variable and its probability function, finding the unknown constant, mean and variance, binomial, Poisson, exponential and normal distributions.

**Exam habit that earns marks:** in every problem, first write the formula, then substitute, then give the final answer to 4 decimals. One line of reason for each step is enough.

---

## 1.1 Random variable

**Definition:** A random variable is a real valued function defined on the sample space. It assigns one real number to each outcome of a random experiment.

- **Discrete random variable:** takes countable values (number of defectives, number of accidents). It has a **probability mass function (pmf)** P(X = x).
- **Continuous random variable:** takes any value in an interval (life time, height). It has a **probability density function (pdf)** f(x).

**Memory line:** *Discrete adds, continuous integrates.*

## 1.2 Properties to write before solving

For a discrete random variable:

1. P(x) >= 0 for all x
2. Sum of all P(x) = 1  **(use this to find the unknown k)**
3. P(X >= a) = sum of P(x) for x >= a

For a continuous random variable with pdf f(x):

1. f(x) >= 0
2. Integral of f(x) over all x = 1  **(use this to find K)**
3. P(a < X < b) = integral of f(x) from a to b

**Warning that saves marks:** P(a < X < b) and P(a <= X <= b) are the **same** for a continuous variable, because the area at a single point is zero. For a discrete variable they are different.

## 1.3 Mean and variance

**Discrete:**
- Mean (expectation) E(X) = sum x P(x)
- E(X squared) = sum x squared P(x)
- Variance = E(X squared) - [E(X)] squared

**Continuous:**
- E(X) = integral of x f(x) dx
- Variance = integral of x squared f(x) dx - [E(X)] squared

**Memory line:** *Variance = mean of the square minus square of the mean.*

## 1.4 Solved: find k, then a probability (Dec 2023 Q.1 a)

**Problem.** A random variable X has the probability function

| x | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| P(x) | 0 | k | 2k | 2k | 3k | k^2 | 2k^2 | 7k^2 + k |

Find (i) k, (ii) P(x >= 6), (iii) P(3 <= x <= 6).

**Step 1: use sum P(x) = 1.**
Add the k terms: k + 2k + 2k + 3k + k = **9k** (the last column also has a plain k).
Add the k squared terms: k^2 + 2k^2 + 7k^2 = **10k^2**.

So 10k^2 + 9k = 1, that is **10k^2 + 9k - 1 = 0**.

**Step 2: solve.** Factorise: (10k - 1)(k + 1) = 0, so k = 1/10 or k = -1.
Probability cannot be negative, therefore **k = 0.1**.

**Step 3: write the distribution.**

| x | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| P(x) | 0 | 0.1 | 0.2 | 0.2 | 0.3 | 0.01 | 0.02 | 0.17 |

Check: 0.1 + 0.2 + 0.2 + 0.3 + 0.01 + 0.02 + 0.17 = **1**, correct.

**Step 4: answers.**
- P(x >= 6) = P(6) + P(7) = 0.02 + 0.17 = **0.19**
- P(3 <= x <= 6) = P(3) + P(4) + P(5) + P(6) = 0.2 + 0.3 + 0.01 + 0.02 = **0.53**

**Memory line:** *Add all k terms, set equal to 1, reject the negative root.*

---

## 1.5 Binomial distribution

**Definition:** It gives the probability of exactly x successes in n independent trials, where each trial has only two outcomes (success or failure) and the probability of success p is the same in every trial.

**Formula:** P(X = x) = nCx p^x q^(n-x), where q = 1 - p, x = 0, 1, 2, ..., n

**Mean = np**, **Variance = npq**, Standard deviation = square root of npq

**Conditions to write (2 marks):** (1) fixed number of trials, (2) each trial has two outcomes, (3) trials are independent, (4) p is constant.

### Solved: mean and variance of the binomial distribution (Dec 2023 Q.1 b)

Mean = E(X) = sum over x of x nCx p^x q^(n-x).

Use the identity x nCx = n (n-1)C(x-1):

E(X) = np sum over x of (n-1)C(x-1) p^(x-1) q^(n-x) = np (p + q)^(n-1) = **np**, since p + q = 1.

For the variance, compute E(X squared) the same way using x squared nCx = n(n-1) (n-2)C(x-2) + n (n-1)C(x-1):

E(X squared) = n(n-1)p^2 + np

Variance = E(X squared) - [E(X)]^2 = n(n-1)p^2 + np - n^2 p^2 = **np(1 - p) = npq**

**Memory line:** *Mean np, variance npq. The q is what stops it being n squared p squared.*

## 1.6 Poisson distribution

**Definition:** It gives the probability of x occurrences of an event in a fixed interval of time or space, when the events occur randomly and independently at a constant average rate.

**Formula:** P(X = x) = e^(-m) m^x / x!, where m = mean number of occurrences

**Mean = m**, **Variance = m** (mean equals variance, that is the identifying property)

**Poisson as a limit of binomial:** when n is very large and p is very small, put **m = np**.

### Solved: defectives in packets (Dec 2023 Q.2 b)

**Problem.** Probability that a blade is defective is 0.002. Blades are packed 10 per packet. Using Poisson, find the number of packets containing (i) no defective, (ii) one defective, (iii) two defectives, in 10,000 packets.

**Step 1: find m.** n = 10, p = 0.002, so m = np = 10 x 0.002 = **0.02**.

**Step 2: apply the formula.**
- P(0) = e^(-0.02) = **0.9802**, so packets = 0.9802 x 10,000 = **9802**
- P(1) = e^(-0.02) x 0.02 = **0.0196**, so packets = 0.0196 x 10,000 = **196**
- P(2) = e^(-0.02) x (0.02)^2 / 2 = **0.000196**, so packets = 0.000196 x 10,000 = **2**

**Answer:** 9802 packets with no defective, 196 with one, 2 with two.

**Marks tip:** write e^(-0.02) = 0.9802 once, then reuse it. Examiners give full marks for that.

## 1.7 Exponential distribution

**Definition:** It models the waiting time until the next event when events happen at a constant average rate. It is the continuous partner of the Poisson distribution.

**pdf:** f(x) = (1/mu) e^(-x/mu) for x >= 0, where mu is the mean. Equivalently f(x) = lambda e^(-lambda x) with lambda = 1/mu.

**Mean = mu**, **Variance = mu squared**

**The one formula that answers almost every question:** P(X > t) = e^(-t/mu)

**Derivation to write:** P(X > t) = integral from t to infinity of (1/mu) e^(-x/mu) dx = e^(-t/mu). And P(X < t) = 1 - e^(-t/mu).

### Solved: duration of a shower (Dec 2023 Q.1 c)

**Problem.** Duration of a shower is exponentially distributed with mean 5 minutes. Find the probability that a shower lasts (i) 10 minutes or more, (ii) less than 10 minutes, (iii) between 10 and 12 minutes.

**Given:** mu = 5, so lambda = 1/5 = 0.2.

- (i) P(X >= 10) = e^(-10/5) = e^(-2) = **0.1353**
- (ii) P(X < 10) = 1 - e^(-2) = **0.8647**
- (iii) P(10 < X < 12) = e^(-10/5) - e^(-12/5) = e^(-2) - e^(-2.4) = 0.1353 - 0.0907 = **0.0446**

**Check to write in the exam:** answers (i) and (ii) must add to 1. 0.1353 + 0.8647 = 1, correct.

## 1.8 Normal distribution

**Definition:** It is the continuous distribution whose graph is a symmetrical bell curve about the mean. Most of the area lies within three standard deviations of the mean.

**pdf:** f(x) = (1 / (sigma sqrt(2 pi))) e^(-(x - mu)^2 / (2 sigma^2)), minus infinity < x < infinity

**Mean = mu**, **Variance = sigma squared**, and the curve is symmetric about x = mu.

**Standard normal variable:** Z = (X - mu) / sigma. Then use the table value Phi(z), which is the area from 0 to z.

**The four standard results to write:**

| Question asks | Answer |
|---|---|
| P(X < a) where a < mu | 0.5 - Phi(z) |
| P(X < a) where a > mu | 0.5 + Phi(z) |
| P(X > a) where a > mu | 0.5 - Phi(z) |
| P(a < X < b) both sides of mean | Phi(z1) + Phi(z2) |

### Solved: life of electric bulbs (Dec 2023 Q.2 c)

**Problem.** Life time is normal with mean 2000 hours and standard deviation 60 hours. A firm purchases 2500 bulbs. Find the number likely to last (i) more than 2100 hours, (ii) between 1900 and 2100 hours, (iii) less than 1950 hours. Given Phi(1.67) = 0.4525 and Phi(0.83) = 0.2967.

**Step 1: convert to z.**

- For 2100: z = (2100 - 2000)/60 = 100/60 = **1.67**
- For 1900: z = (1900 - 2000)/60 = **-1.67**
- For 1950: z = (1950 - 2000)/60 = -50/60 = **-0.83**

**Step 2: find the probabilities.**

- (i) P(X > 2100) = P(Z > 1.67) = 0.5 - 0.4525 = **0.0475**
- (ii) P(1900 < X < 2100) = P(-1.67 < Z < 1.67) = 2 x 0.4525 = **0.905**
- (iii) P(X < 1950) = P(Z < -0.83) = 0.5 - 0.2967 = **0.2033**

**Step 3: multiply by the number of bulbs (2500).**

- (i) 0.0475 x 2500 = **119 bulbs** (about 118.75)
- (ii) 0.905 x 2500 = **2262 bulbs** (about 2262.5)
- (iii) 0.2033 x 2500 = **508 bulbs** (about 508.25)

**Marks tip:** the question asks for a **number of bulbs**, so the final line must be a count, not a probability.

## 1.9 Solved: find K from a density function (Dec 2023 Q.2 a)

**Problem.** A random variable x has the density function P(x) = K x^2 for -3 <= x <= 3, and 0 elsewhere. Find K, then P(1 <= x <= 2) and P(x <= 2).

**Step 1: total area = 1.**
Integral from -3 to 3 of K x^2 dx = K [x^3/3] from -3 to 3 = K (27/3 + 27/3) = K (18) = 1

Therefore **K = 1/18**.

**Step 2: P(1 <= x <= 2).**
Integral from 1 to 2 of (1/18) x^2 dx = (1/18)[x^3/3] from 1 to 2 = (1/54)(8 - 1) = **7/54 = 0.1296**

**Step 3: P(x <= 2).** The density is non zero only from -3 to 3, so integrate from -3 to 2.
(1/18)[x^3/3] from -3 to 2 = (1/54)(8 + 27) = **35/54 = 0.6481**

**Memory line:** *For a pdf, the whole area is 1. Find K from that, then integrate between the limits asked.*

## 1.10 Formula sheet for Module 1 (revise this page last)

| Distribution | P(X = x) or f(x) | Mean | Variance |
|---|---|---|---|
| Binomial | nCx p^x q^(n-x) | np | npq |
| Poisson | e^(-m) m^x / x! | m | m |
| Exponential | (1/mu) e^(-x/mu) | mu | mu squared |
| Normal | bell curve, use Z = (X - mu)/sigma | mu | sigma squared |

**Three lines that answer most 7-mark questions:** sum P(x) = 1 to find k; m = np to convert binomial to Poisson; P(X > t) = e^(-t/mu) for exponential.

## 1.11 Quick revision lines

- Random variable = real valued function on the sample space.
- Discrete adds, continuous integrates.
- Variance = E(X squared) - [E(X)] squared, for both types.
- Poisson is the limiting case of binomial when n is large and p is small.
- Exponential has mean = standard deviation (both equal mu). That is a common one-mark question.
- Normal curve is symmetric, so P(X < mu) = P(X > mu) = 0.5.
