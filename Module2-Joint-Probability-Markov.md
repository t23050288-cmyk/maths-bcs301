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

---

# Module 2 questions from the two scanned papers

## 2.6 June 2024 Q.3 a: marginal distributions and covariance

The joint table has X = 2, 4, 6 (rows) and Y = 1, 3, 6 (columns):

| X \ Y | 1 | 3 | 6 |
|---|---|---|---|
| 2 | 1/8 | 1/24 | 1/12 |
| 4 | 1/4 | 1/4 | 0 |
| 6 | 1/8 | 1/24 | 1/12 |

**Step 1, check the total:** 1/8 + 1/24 + 1/12 + 1/4 + 1/4 + 0 + 1/8 + 1/24 + 1/12 = 1.

**Step 2, marginal of X** (add across each row):
P(X=2) = 1/8 + 1/24 + 1/12 = 3/24 + 1/24 + 2/24 = 6/24 = **0.25**
P(X=4) = 1/4 + 1/4 + 0 = **0.50**
P(X=6) = 1/8 + 1/24 + 1/12 = **0.25**

**Step 3, marginal of Y** (add down each column):
P(Y=1) = 1/8 + 1/4 + 1/8 = **0.50**
P(Y=3) = 1/24 + 1/4 + 1/24 = 8/24 = **1/3**
P(Y=6) = 1/12 + 0 + 1/12 = **1/6**

**Step 4, expectations:**
E(X) = 2(0.25) + 4(0.5) + 6(0.25) = **4**
E(Y) = 1(0.5) + 3(1/3) + 6(1/6) = 0.5 + 1 + 1 = **2.5**
E(XY) = sum of xy P(x,y) = 2(1)(1/8) + 2(3)(1/24) + 2(6)(1/12) + 4(1)(1/4) + 4(3)(1/4) + 6(1)(1/8) + 6(3)(1/24) + 6(6)(1/12)
= 0.25 + 0.25 + 1 + 1 + 3 + 0.75 + 0.75 + 3 = **10**

**Step 5, covariance:** Cov(X,Y) = E(XY) - E(X)E(Y) = 10 - (4)(2.5) = 10 - 10 = **0**.

**Conclusion:** the covariance is zero, so X and Y are **uncorrelated** here, although they are not independent. Say this line in the exam, it earns the last mark.

## 2.7 June 2024 Q.3 b: the salesman in three cities

The chain is: from A he goes to B (certain). From B he goes to A with probability 2/3 and C with 1/3. From C he goes to A with 2/3 and B with 1/3.

The transition matrix (rows A, B, C) is
```
       A     B     C
A  [   0     1     0   ]
B  [  2/3    0    1/3  ]
C  [  2/3   1/3    0   ]
```

Let the fixed probability vector be (x, y, z), so (x, y, z)P = (x, y, z) and x + y + z = 1.

From the first column: x = (2/3)y + (2/3)z.
From the second column: y = x + (1/3)z.
From the third column: z = (1/3)y.

Substituting z = y/3 into the second equation: y = x + y/9, so x = 8y/9.
Substituting into the first: 8y/9 = (2/3)y + (2/3)(y/3) = 2y/3 + 2y/9 = 8y/9, which is consistent.
Using x + y + z = 1: 8y/9 + y + y/3 = 1, so (8 + 9 + 3)y/9 = 1, giving 20y/9 = 1 and y = 9/20.

Therefore **x = 8/20 = 0.4, y = 0.45, z = 0.15**.

**Answer:** in the long run he sells in city A **40 percent** of the days, in B **45 percent**, in city C **15 percent**.

## 2.8 June 2024 Q.3 c: show P is a regular stochastic matrix and find the fixed vector

P =
```
[  0    1    0  ]
[  0    0    1  ]
[ 1/2  1/2   0  ]
```

**Step 1, stochastic:** all entries are non-negative and every row adds to 1 (0+1+0 = 1, 0+0+1 = 1, 1/2+1/2+0 = 1).

**Step 2, regular:** compute P^2.
Row 1 of P times the columns of P gives (0, 0, 1); row 2 gives (1/2, 1/2, 0); row 3 gives (0, 1/2, 1/2).
So P^2 =
```
[  0    0    1  ]
[ 1/2  1/2   0  ]
[  0   1/2  1/2 ]
```
All entries of P^2 are strictly positive, so P is a **regular** stochastic matrix. (One power with all entries positive is enough.)

**Step 3, fixed vector.** Let (x, y, z)P = (x, y, z):
From column 1: x = z/2. From column 2: y = x + z/2. From column 3: z = y.
With z = y and x = z/2, and x + y + z = 1: z/2 + z + z = 1, so (5/2)z = 1, giving z = 2/5.

**Fixed probability vector = (1/5, 2/5, 2/5) = (0.2, 0.4, 0.4).**

## 2.9 June 2024 Q.4 a: three definitions (short, 6 marks)

**Probability vector:** a row vector whose entries are non-negative and add up to 1, for example (0.2, 0.4, 0.4). It represents a distribution over the states.

**Regular stochastic matrix:** a stochastic matrix P for which some positive power P^k has **all entries strictly positive**. Then the chain settles down to a unique steady state.

**Fixed probability vector:** a probability vector v with **vP = v**. It does not change when multiplied by the transition matrix, so it gives the long run proportion of time spent in each state.

## 2.10 June 2024 Q.4 b: f(x, y) = k(2x + y), 0 <= x <= 2, 0 <= y <= 3

**(i) Find k.** Total probability is 1, so k times the sum of (2x + y) over all 12 pairs equals 1.
For each x, summing over y = 0..3 gives 8x + 6. Summing x = 0, 1, 2: (6) + (14) + (22) = 42.
So 42k = 1 and **k = 1/42**.

**(ii) Show X and Y are dependent.** Compute one cell against the product of its marginals.
P(X = 0, Y = 0) = k(0) = 0.
P(X = 0) = k(6) = 6/42, and P(Y = 0) = k[(0) + (2) + (4)] = k(6) = 6/42.
The product is (6/42)(6/42) = 36/1764 which is not 0. Since P(X=0, Y=0) is not equal to P(X=0)P(Y=0), the variables are **dependent**.

**(iii) P(X >= 1, Y <= 2).** Sum (2x + y) for x = 1, 2 and y = 0, 1, 2:
x = 1 gives 2 + 3 + 4 = 9, and x = 2 gives 4 + 5 + 6 = 15. Total 24.
So P = 24/42 = **4/7 = 0.5714**.

## 2.11 June 2024 Q.4 c: coin tossed thrice, X from the first toss, Y the number of heads

The eight outcomes are equally likely with probability 1/8. X = 0 for a head on the first toss and 1 for a tail. Y is the total number of heads.

E(X) = 1/2 (first toss is equally likely to be head or tail).
E(Y) = 3/2 (three tosses, each a head with probability 1/2).
E(XY): X = 1 only when the first toss is a tail, and then Y counts heads in the other two tosses, whose average is 1. So E(XY) = (1/2)(1) = 0.5.

**Cov(X, Y) = E(XY) - E(X)E(Y) = 0.5 - (0.5)(1.5) = 0.5 - 0.75 = -0.25.**

The negative sign makes sense: a tail on the first toss lowers the expected number of heads.

## 2.12 Dec 2024 Q.3 a: f(x, y) = (1/30)(x + y), x = 0..3, y = 0..2

**Check the constant:** the sum of (x + y) over the 12 pairs is 30, so (1/30) is correct.

**(i) P(x <= 2, y = 1)** = (1/30)[(0+1) + (1+1) + (2+1)] = (1/30)(1 + 2 + 3) = 6/30 = **0.2**.

**(ii) P(x > y).** The pairs with x > y are (1,0), (2,0), (2,1), (3,0), (3,1), (3,2).
Sum of (x + y) over them = 1 + 2 + 3 + 3 + 4 + 5 = 18.
So P = 18/30 = **0.6**.

## 2.13 Dec 2024 Q.3 b: fixed probability vector

P =
```
[   0    1    0  ]
[  1/6  1/2  1/3 ]
[   0   2/3  1/3 ]
```

Let (x, y, z)P = (x, y, z):
Column 1: x = y/6. Column 2: y = x + y/2 + 2z/3. Column 3: z = y/3 + z/3, which gives (2/3)z = y/3, so z = y/2.
With x = y/6 and z = y/2, and x + y + z = 1: y/6 + y + y/2 = 1, so (1 + 6 + 3)y/6 = 1, giving 10y/6 = 1 and y = 0.6.

**Fixed vector = (0.1, 0.6, 0.3).**

## 2.14 Dec 2024 Q.3 c: the three boys throwing a ball

A always throws to B, B always throws to A, and C throws to A or B with equal probability.

The key observation: **no one ever throws the ball to C.** From A the ball goes only to B, from B only to A, and from C only to A or B. So once the ball leaves C it can never come back.

**Answer: the probability that C has the ball after three throws is 0.**

Write this reason in the exam, not just the zero. The examiner is testing whether you noticed the absorbing behaviour.

## 2.15 Dec 2024 Q.4 a: find E(X) and E(Y)

This is the same table as Dec 2023 Q.3 a (X = 1, 2 and Y = -2, -1, 4, 5).
Marginals: P(X=1) = 0.6, P(X=2) = 0.4, and P(Y=-2) = 0.3, P(Y=-1) = 0.3, P(Y=4) = 0.1, P(Y=5) = 0.3.

**E(X) = 1(0.6) + 2(0.4) = 1.4**
**E(Y) = (-2)(0.3) + (-1)(0.3) + 4(0.1) + 5(0.3) = -0.6 - 0.3 + 0.4 + 1.5 = 1.0**

## 2.16 Dec 2024 Q.4 b: show P is regular

P =
```
[  0    0    1  ]
[ 1/2   0   1/2 ]
[  0    1    0  ]
```

Every row adds to 1 and no entry is negative, so P is stochastic.

Now look at powers. P^2 has rows (0, 1, 0), (0, 1/2, 1/2) and (1/2, 0, 1/2), which still contain zeros. P^3 has rows (1/2, 0, 1/2), (1/4, 1/2, 1/4) and (0, 1/2, 1/2), again with zeros. P^4 also still has zeros.

At **P^5 every entry is strictly positive**:
```
[ 1/4   1/2   1/4 ]
[ 1/8   1/2   3/8 ]
[ 1/4   1/4   1/2 ]
```
Since some power of P is entirely positive, P is a **regular stochastic matrix**.

**Exam tip:** you only need to exhibit one positive power. If P^2 and P^3 still show zeros, keep going rather than assuming. Here the first fully positive power is P^5.

## 2.17 Dec 2024 Q.4 c: the gambler's second game

Given: P(win next | win) = 0.6, so P(lose next | win) = 0.4. P(lose next | lose) = 0.7, so P(win next | lose) = 0.3.
The first game is an even chance, so P(W1) = P(L1) = 0.5.

By the law of total probability:
P(W2) = P(W2|W1)P(W1) + P(W2|L1)P(L1) = (0.6)(0.5) + (0.3)(0.5) = 0.3 + 0.15 = **0.45**.
