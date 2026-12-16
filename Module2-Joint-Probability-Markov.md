# Module 2: Joint Probability Distributions, Correlation and Markov Chains

Covers every Module 2 question of the papers: joint probability table, marginal distributions, covariance and correlation coefficient, stochastic matrix, regular stochastic matrix and the fixed (steady state) probability vector.

---

## 2.1 Joint probability distribution

**Definition:** If X and Y are two discrete random variables defined on the same sample space, the function P(X = x, Y = y) is called the joint probability distribution, and it satisfies:

1. P(x, y) >= 0
2. Sum over all x and y of P(x, y) = 1

It is usually given as a **table**, with X values down the side and Y values across the top.

## 2.2 Marginal distribution

**Definition:** The marginal distribution of X is obtained by adding the probabilities along each **row**; the marginal distribution of Y is obtained by adding down each **column**.

**Memory line:** *Row for X, column for Y. Marginals are the totals in the margin, which is where the name comes from.*

**Conditional distribution:** P(X = x given Y = y) = P(x, y) / P(Y = y).

**Independence:** X and Y are independent if P(x, y) = P(x) P(y) for **every** pair. One pair failing is enough to say they are not independent.

## 2.3 Covariance and correlation coefficient

**Covariance:** Cov(X, Y) = E(XY) - E(X) E(Y)

where E(XY) = sum over all cells of (x times y times P(x, y)).

**Correlation coefficient:**

r = Cov(X, Y) / (sigma_x sigma_y), where sigma_x = square root of Var(X)

**Range and meaning (write this line, it is worth a mark):** -1 <= r <= 1. If r = 0 the variables are uncorrelated. If r is close to +1 or -1 they are strongly linearly related. **Correlation measures only linear relationship**, not cause and effect.

**Variance from a joint table:** Var(X) = E(X squared) - [E(X)] squared, with E(X squared) = sum of x squared times the marginal P(x).

## 2.4 Solved: marginals and correlation coefficient (Dec 2023 Q.3 a)

**Problem.** The joint distribution of X and Y is

| X \ Y | -2 | -1 | 4 | 5 |
|---|---|---|---|---|
| **1** | 0.1 | 0.2 | 0 | 0.3 |
| **2** | 0.2 | 0.1 | 0.1 | 0 |

Find the marginal distributions of X and Y, and the correlation coefficient.

**Step 1: check the total.** 0.1 + 0.2 + 0 + 0.3 + 0.2 + 0.1 + 0.1 + 0 = **1**, so the table is valid.

**Step 2: marginal of X (add rows).**
- P(X = 1) = 0.1 + 0.2 + 0 + 0.3 = **0.6**
- P(X = 2) = 0.2 + 0.1 + 0.1 + 0 = **0.4**

**Step 3: marginal of Y (add columns).**
- P(Y = -2) = 0.1 + 0.2 = **0.3**
- P(Y = -1) = 0.2 + 0.1 = **0.3**
- P(Y = 4) = 0 + 0.1 = **0.1**
- P(Y = 5) = 0.3 + 0 = **0.3**

**Step 4: means.**
- E(X) = 1(0.6) + 2(0.4) = **1.4**
- E(Y) = (-2)(0.3) + (-1)(0.3) + 4(0.1) + 5(0.3) = -0.6 - 0.3 + 0.4 + 1.5 = **1.0**

**Step 5: E(XY).** Multiply each cell's x, y and probability, then add:

| cell | x y P | value |
|---|---|---|
| (1, -2) | 1 x -2 x 0.1 | -0.2 |
| (1, -1) | 1 x -1 x 0.2 | -0.2 |
| (1, 4) | 1 x 4 x 0 | 0 |
| (1, 5) | 1 x 5 x 0.3 | 1.5 |
| (2, -2) | 2 x -2 x 0.2 | -0.8 |
| (2, -1) | 2 x -1 x 0.1 | -0.2 |
| (2, 4) | 2 x 4 x 0.1 | 0.8 |
| (2, 5) | 2 x 5 x 0 | 0 |

Total **E(XY) = 0.9**

**Step 6: covariance.** Cov = 0.9 - (1.4)(1.0) = **-0.5**

**Step 7: variances.**
- E(X squared) = 1(0.6) + 4(0.4) = 2.2, so Var(X) = 2.2 - 1.96 = **0.24**
- E(Y squared) = 4(0.3) + 1(0.3) + 16(0.1) + 25(0.3) = 1.2 + 0.3 + 1.6 + 7.5 = 10.6, so Var(Y) = 10.6 - 1 = **9.6**

**Step 8: correlation coefficient.**
r = -0.5 / square root of (0.24 x 9.6) = -0.5 / square root of 2.304 = -0.5 / 1.5179 = **-0.3294**

**Interpretation to write:** r is negative but close to zero, so X and Y have a weak negative linear relationship.

**Marks tip:** sigma_x = square root of 0.24 = 0.4899 and sigma_y = square root of 9.6 = 3.0984. Writing these two lines separately earns the method marks even if the final division slips.

---

## 2.5 Markov chain: the terms examiners ask for

**Stochastic matrix (transition matrix):** a square matrix whose entries are non negative and **every row sums to 1**. Each entry p(ij) is the probability of moving from state i to state j in one step.

**Markov chain:** a sequence of trials where the probability of the next state depends **only on the present state**, not on the past. This is called the **Markov property**, or memoryless property.

**Regular stochastic matrix:** a stochastic matrix is regular if some power of it has **all entries positive** (no zeros). A regular chain always settles down to a steady state.

**Fixed probability vector (steady state vector):** a row vector pi such that

**pi P = pi** and **sum of the entries of pi = 1**

It gives the long run proportion of time the chain spends in each state.

**Memory line:** *Fixed vector means it does not move: pi times P is still pi, and it adds to one.*

## 2.6 Method to find the fixed probability vector (write these steps)

1. Let pi = (pi1, pi2, pi3) be the fixed vector.
2. Write pi P = pi, which gives one equation per column.
3. Add the condition pi1 + pi2 + pi3 = 1.
4. **Drop one of the equations from step 2** (they are dependent) and solve the rest together.
5. Check by multiplying the answer by P again; it must come back unchanged.

## 2.7 Solved: two state chain

**Problem.** The transition matrix is P = [[0.7, 0.3], [0.4, 0.6]]. Find the fixed probability vector.

**Step 1:** let pi = (pi1, pi2).

**Step 2:** pi P = pi gives
- pi1 = 0.7 pi1 + 0.4 pi2
- pi2 = 0.3 pi1 + 0.6 pi2

From the first: 0.3 pi1 = 0.4 pi2, so pi1 = (4/3) pi2.

**Step 3:** with pi1 + pi2 = 1, (4/3) pi2 + pi2 = 1, so (7/3) pi2 = 1 and **pi2 = 3/7 = 0.4286**, giving **pi1 = 4/7 = 0.5714**.

**Answer:** pi = **(0.5714, 0.4286)**.

**Check:** (0.5714)(0.7) + (0.4286)(0.4) = 0.4 + 0.1714 = 0.5714, unchanged, correct.

## 2.8 Solved: three state chain (the usual 7-mark version)

**Problem.** Find the unique fixed probability vector for the regular stochastic matrix

P = [[0.6, 0.3, 0.1], [0.2, 0.5, 0.3], [0.1, 0.2, 0.7]]

**Step 1:** let pi = (pi1, pi2, pi3) and write pi P = pi.

- pi1 = 0.6 pi1 + 0.2 pi2 + 0.1 pi3
- pi2 = 0.3 pi1 + 0.5 pi2 + 0.2 pi3
- pi3 = 0.1 pi1 + 0.3 pi2 + 0.7 pi3

**Step 2:** simplify the first two and keep pi1 + pi2 + pi3 = 1.

- From the first: 0.4 pi1 = 0.2 pi2 + 0.1 pi3, that is 4 pi1 - 2 pi2 - pi3 = 0
- From the second: 0.5 pi2 = 0.3 pi1 + 0.2 pi3, that is -3 pi1 + 5 pi2 - 2 pi3 = 0
- Third equation: pi1 + pi2 + pi3 = 1

**Step 3:** solving these three together gives

pi1 : pi2 : pi3 = 9 : 11 : 14

With the sum equal to 34, **pi = (9/34, 11/34, 14/34) = (0.2647, 0.3235, 0.4118)**.

**Check to write:** 0.2647(0.6) + 0.3235(0.2) + 0.4118(0.1) = 0.1588 + 0.0647 + 0.0412 = 0.2647, unchanged, so the answer is correct.

**Interpretation:** in the long run the chain is in state 1 about 26.5 percent of the time, state 2 about 32.4 percent, and state 3 about 41.2 percent.

## 2.9 Quick revision lines

- Marginals: add rows for X, add columns for Y.
- Cov(X, Y) = E(XY) - E(X)E(Y).
- r = Cov / (sigma_x sigma_y), and -1 <= r <= 1.
- A stochastic matrix has every row summing to 1.
- Regular means some power is entirely positive, which guarantees a unique fixed vector.
- Fixed vector: pi P = pi and sum pi = 1. Drop one dependent equation before solving.
- Markov property: the future depends on the present only, not on the past.
