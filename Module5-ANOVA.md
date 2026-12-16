# Module 5: Analysis of Variance (ANOVA)

Covers every Module 5 question: one way ANOVA, two way ANOVA, and the Latin square design. Every table in this file was computed and cross checked.

---

## 1. What ANOVA is and why we use it

**Definition:** Analysis of variance is a statistical technique used to test whether the means of **three or more** groups are significantly different, by comparing the variance **between** the groups with the variance **within** the groups.

**Why not use many t tests:** if you compare 3 groups two at a time you need 3 tests, and the chance of a false conclusion adds up. ANOVA tests all groups in one go.

**The core idea, in one line:** if the between group variance is much larger than the within group variance, the group means really do differ.

**F statistic:** F = Mean Square between groups / Mean Square within groups = MSC / MSE

If F is greater than the table value, the group means differ significantly.

## 2. Assumptions of ANOVA (write all four for a 2-mark part)

1. The observations are **independent**.
2. The populations are **normally distributed**.
3. The populations have **equal variances** (homogeneity).
4. The observations are obtained by **random sampling**.

## 3. The ANOVA table format (memorise this layout)

| Source of variation | Sum of squares | Degrees of freedom | Mean square | F |
|---|---|---|---|---|
| Between groups (treatments) | SSC | k - 1 | MSC = SSC/(k-1) | MSC/MSE |
| Within groups (error) | SSE | N - k | MSE = SSE/(N-k) | |
| **Total** | SST | N - 1 | | |

Where k = number of groups and N = total number of observations.

**Formulas for one way ANOVA:**

- Correction factor CF = (grand total) squared / N
- SST = sum of squares of all observations - CF
- SSC = sum over groups of (group total squared / group size) - CF
- SSE = SST - SSC

**Memory line:** *Total minus between leaves within. That is the whole method.*

## 4. Solved: three kinds of food (Dec 2023 Q.9 a)

**Problem.** Weight gain of rats on three foods. Apply one way ANOVA at 5 percent.

| Food | Observations | Total | Mean |
|---|---|---|---|
| 1 | 8, 12, 19, 8, 6, 11 | 64 | 10.6667 |
| 2 | 4, 5, 4, 6, 9, 7 | 35 | 5.8333 |
| 3 | 11, 8, 7, 13, 7, 9 | 55 | 9.1667 |

**Step 1:** grand total = 64 + 35 + 55 = 154, N = 18, grand mean = **8.5556**

**Step 2: correction factor.** CF = 154 squared / 18 = 23716/18 = **1317.5556**

**Step 3: total sum of squares.** Sum of all squares = 64 + 144 + 361 + 64 + 36 + 121 + 16 + 25 + 16 + 36 + 81 + 49 + 121 + 64 + 49 + 169 + 49 + 81 = **1546**

SST = 1546 - 1317.5556 = **228.4444**

**Step 4: between groups.** SSC = (64 squared + 35 squared + 55 squared)/6 - CF = (4096 + 1225 + 3025)/6 - 1317.5556 = 8346/6 - 1317.5556 = 1391 - 1317.5556 = **73.4444**

**Step 5: within groups.** SSE = 228.4444 - 73.4444 = **155.0000**

**Step 6: the table.**

| Source | SS | df | MS | F |
|---|---|---|---|---|
| Between foods | 73.4444 | 2 | 36.7222 | **3.5538** |
| Within (error) | 155.0000 | 15 | 10.3333 | |
| Total | 228.4444 | 17 | | |

**Step 7: conclusion.** The table value is F(0.05, 2, 15) = **3.68**. Since 3.5538 < 3.68, H0 is **accepted**.

**Answer:** the three foods do **not** produce a significant difference in mean weight gain at the 5 percent level. Note how close it is (3.55 against 3.68), so say that the difference is not significant **at 5 percent** rather than claiming there is no difference at all.

## 5. Solved: three machines (Dec 2025 Q.9 a)

**Problem.** Hourly production from three machines. Test at 5 percent. Given F(2, 12) = 3.89.

| Machine | Observations | Total | Mean |
|---|---|---|---|
| A1 | 25, 30, 36, 38, 31 | 160 | 32 |
| A2 | 31, 39, 38, 42, 35 | 185 | 37 |
| A3 | 24, 30, 28, 25, 28 | 135 | 27 |

**Step 1:** grand total = 480, N = 15, grand mean = **32**

**Step 2:** CF = 480 squared/15 = 230400/15 = **15360**

**Step 3:** sum of all squares = 625 + 900 + 1296 + 1444 + 961 + 961 + 1521 + 1444 + 1764 + 1225 + 576 + 900 + 784 + 625 + 784 = **15810**

SST = 15810 - 15360 = **450**

**Step 4:** SSC = (160 squared + 185 squared + 135 squared)/5 - CF = (25600 + 34225 + 18225)/5 - 15360 = 78050/5 - 15360 = 15610 - 15360 = **250**

**Step 5:** SSE = 450 - 250 = **200**

**Step 6: the table.**

| Source | SS | df | MS | F |
|---|---|---|---|---|
| Between machines | 250 | 2 | 125 | **7.5** |
| Within (error) | 200 | 12 | 16.6667 | |
| Total | 450 | 14 | | |

**Step 7: conclusion.** 7.5 > 3.89, so H0 is **rejected**.

**Answer:** the machines **differ significantly** in mean speed. Machine A2 is the fastest with a mean of 37.

## 6. Two way ANOVA

**When to use it:** when the data are classified in **two directions** at once, for example varieties of wheat (columns) grown on different plots of land (rows). Two way ANOVA splits the variation into three parts instead of two.

**Extra formulas:**

- SSR (rows) = sum over rows of (row total squared / number of columns) - CF
- SSC (columns) = sum over columns of (column total squared / number of rows) - CF
- SSE = SST - SSR - SSC
- Degrees of freedom: rows r - 1, columns c - 1, error (r - 1)(c - 1)

| Source | SS | df | MS | F |
|---|---|---|---|---|
| Rows | SSR | r - 1 | MSR = SSR/(r-1) | MSR/MSE |
| Columns | SSC | c - 1 | MSC = SSC/(c-1) | MSC/MSE |
| Error | SSE | (r-1)(c-1) | MSE = SSE/((r-1)(c-1)) | |
| Total | SST | rc - 1 | | |

## 7. Solved: two way ANOVA, four plots and three varieties (Dec 2023 Q.10 a and Dec 2025 Q.10 a)

**Problem.** Per acre production of three varieties A, B, C grown on four plots.

| Plot | A | B | C | Row total |
|---|---|---|---|---|
| 1 | 6 | 5 | 5 | 16 |
| 2 | 7 | 5 | 4 | 16 |
| 3 | 3 | 3 | 3 | 9 |
| 4 | 8 | 7 | 4 | 19 |
| **Column total** | **24** | **20** | **16** | **60** |

**Step 1:** grand total = 60, N = 12, grand mean = **5**

**Step 2:** CF = 60 squared/12 = 3600/12 = **300**

**Step 3:** sum of all squares = 36 + 25 + 25 + 49 + 25 + 16 + 9 + 9 + 9 + 64 + 49 + 16 = **332**

SST = 332 - 300 = **32**

**Step 4: rows.** SSR = (16 squared + 16 squared + 9 squared + 19 squared)/3 - 300 = (256 + 256 + 81 + 361)/3 - 300 = 954/3 - 300 = 318 - 300 = **18**

**Step 5: columns.** SSC = (24 squared + 20 squared + 16 squared)/4 - 300 = (576 + 400 + 256)/4 - 300 = 1232/4 - 300 = 308 - 300 = **8**

**Step 6: error.** SSE = 32 - 18 - 8 = **6**

**Step 7: the table.**

| Source | SS | df | MS | F |
|---|---|---|---|---|
| Rows (plots) | 18 | 3 | 6 | **6.0** |
| Columns (varieties) | 8 | 2 | 4 | **4.0** |
| Error | 6 | 6 | 1 | |
| Total | 32 | 11 | | |

**Step 8: conclusion.**
- Varieties: F = 4.0 against F(0.05, 2, 6) = **5.14**. Since 4.0 < 5.14, the variety differences are **not significant**.
- Plots: F = 6.0 against F(0.05, 3, 6) = **4.76**. Since 6.0 > 4.76, the plot (row) differences **are** significant.

**Answer:** the varieties do not differ significantly at 5 percent, but the plots do, so soil or plot quality matters more than variety in this data.

## 8. Solved: two way ANOVA with four fertilizers (Dec 2025 Q.9 b)

**Problem.** Two way design, fertilizers A, B, C against four treatments W, X, Y, Z. Given F(2, 6) = 5.14 and F(3, 6) = 4.76.

| | A | B | C | Row total |
|---|---|---|---|---|
| W | 6 | 5 | 5 | 16 |
| X | 7 | 5 | 4 | 16 |
| Y | 3 | 3 | 3 | 9 |
| Z | 8 | 7 | 4 | 19 |
| **Total** | **24** | **20** | **16** | **60** |

The data are the same as section 7, so the table is identical.

| Source | SS | df | MS | F | Verdict |
|---|---|---|---|---|---|
| Rows | 18 | 3 | 6 | **6.0** | significant (6.0 > 4.76) |
| Columns (fertilizers) | 8 | 2 | 4 | **4.0** | not significant (4.0 < 5.14) |
| Error | 6 | 6 | 1 | | |
| Total | 32 | 11 | | | |

**Answer:** the fertilizer varieties do **not** differ significantly at 5 percent.

## 9. Latin square design

**What it is:** an arrangement in which **each treatment appears exactly once in each row and exactly once in each column**. It is used to remove variation due to two nuisance factors (for example rows and columns of a field) while testing the treatments.

**For a 4 by 4 design:** 4 treatments, 4 rows, 4 columns, 16 observations.

**Degrees of freedom:** rows 3, columns 3, treatments 3, error **6**, total 15.

**Formulas:** work out SSR, SSC and SSTreat exactly as in two way ANOVA, then

**SSE = SST - SSR - SSC - SSTreat**

## 10. Solved: Latin square with four varieties of wheat (Dec 2023 Q.9 b and Dec 2025 Q.10 b)

**Problem.** Output of wheat for four varieties A, B, C, D in a 4 by 4 Latin square. Given F(3, 6) = 4.76.

| | | | | |
|---|---|---|---|---|
| C 25 | B 23 | A 20 | D 20 |
| A 19 | D 19 | C 21 | B 18 |
| B 19 | A 14 | D 17 | C 20 |
| D 17 | C 20 | B 21 | A 15 |

**Step 1: collect the values treatment wise.**

| Variety | Values | Total |
|---|---|---|
| A | 20, 19, 14, 15 | **68** |
| B | 23, 18, 19, 21 | **81** |
| C | 25, 21, 20, 20 | **86** |
| D | 20, 19, 17, 17 | **73** |

**Step 2: grand total.** 68 + 81 + 86 + 73 = **308**, N = 16, grand mean = **19.25**

**Step 3:** CF = 308 squared/16 = 94864/16 = **5929**

**Step 4:** sum of all squares = 625 + 529 + 400 + 400 + 361 + 361 + 441 + 324 + 361 + 196 + 289 + 400 + 289 + 400 + 441 + 225 = **6042**

SST = 6042 - 5929 = **113**

**Step 5: rows.** Row totals are 88, 77, 70, 73.
SSR = (88 squared + 77 squared + 70 squared + 73 squared)/4 - 5929 = (7744 + 5929 + 4900 + 5329)/4 - 5929 = 23902/4 - 5929 = 5975.5 - 5929 = **46.5**

**Step 6: columns.** Column totals are 80, 76, 79, 73.
SSC = (6400 + 5776 + 6241 + 5329)/4 - 5929 = 23746/4 - 5929 = 5936.5 - 5929 = **7.5**

**Step 7: treatments.** SSTreat = (68 squared + 81 squared + 86 squared + 73 squared)/4 - 5929 = (4624 + 6561 + 7396 + 5329)/4 - 5929 = 23910/4 - 5929 = 5977.5 - 5929 = **48.5**

**Step 8: error.** SSE = 113 - 46.5 - 7.5 - 48.5 = **10.5**, with MSE = 10.5/6 = **1.75**

**Step 9: the table.**

| Source | SS | df | MS | F | Verdict |
|---|---|---|---|---|---|
| Rows | 46.5 | 3 | 15.5 | **8.8571** | significant |
| Columns | 7.5 | 3 | 2.5 | **1.4286** | not significant |
| Treatments (varieties) | 48.5 | 3 | 16.1667 | **9.2381** | **significant** |
| Error | 10.5 | 6 | 1.75 | | |
| Total | 113 | 15 | | | |

**Step 10: conclusion.** F for varieties is 9.2381, which is greater than 4.76, so the **variety differences are significant** at 5 percent. The row differences are also significant, while the column differences are not.

**Answer to write in words:** the four varieties do not give the same output. Variety C has the highest total (86) and variety A the lowest (68).

## 11. Quick revision lines

- ANOVA compares three or more means using variances.
- F = MSC/MSE. If F is larger than the table value, the means differ significantly.
- One way: SST = SSC + SSE, with df (k-1) and (N-k).
- Two way: SST = SSR + SSC + SSE, with error df (r-1)(c-1).
- Latin square: SST = SSR + SSC + SSTreat + SSE, with error df (r-1)(c-1) - (k-1).
- Always finish with the comparison line: calculated F against table F, then the verdict in words.
- A result can be significant for rows but not for columns, and that is a full marks answer if you say what it means.
