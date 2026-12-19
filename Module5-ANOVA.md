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

---

# Module 5 questions from the two scanned papers

## 8. June 2024 Q.9 a: one way ANOVA on wheat production

A: 14, 16, 18 (3 plots). B: 14, 13, 15, 22 (4 plots). C: 18, 16, 19, 19, 22 (5 plots). Total 12 plots.

Grand total = 48 + 64 + 94 = 206, so the grand mean = 206/12 = 17.1667.

Sum of squares between groups:
SSC = 3(16 - 17.1667)^2 + 4(16 - 17.1667)^2 + 5(18.8 - 17.1667)^2
= 3(1.3611) + 4(1.3611) + 5(2.6678) = 4.0833 + 5.4444 + 13.3389 = **22.8667** with df = 2.

Sum of squares within groups: SSE = **76.8000** with df = 12 - 3 = 9.

| Source | SS | df | MS | F |
|---|---|---|---|---|
| Between varieties | 22.8667 | 2 | 11.4333 | **1.3398** |
| Error | 76.8000 | 9 | 8.5333 | |
| Total | 99.6667 | 11 | | |

Table value F(2, 9) at 5 percent = 4.26. Since 1.3398 < 4.26, we **accept H0**: there is **no significant difference** in production between the three varieties.

## 9. June 2024 Q.10 a: two way ANOVA, doctors and treatments

| Doctor \ Treatment | T1 | T2 | T3 | T4 |
|---|---|---|---|---|
| D1 | 10 | 14 | 19 | 20 |
| D2 | 11 | 15 | 17 | 21 |
| D3 | 9 | 12 | 16 | 19 |
| D4 | 8 | 13 | 17 | 20 |

Grand total = 241, N = 16, grand mean = 15.0625.

| Source | SS | df | MS | F |
|---|---|---|---|---|
| Doctors (rows) | 11.1875 | 3 | 3.7292 | **6.0337** |
| Treatments (columns) | 250.1875 | 3 | 83.3958 | **134.9326** |
| Error | 5.5625 | 9 | 0.6181 | |
| Total | 266.9375 | 15 | | |

Table value F(3, 9) at 5 percent = 3.86.

**Conclusion:** F for doctors = 6.03 > 3.86, so the doctors **differ significantly**. F for treatments = 134.93 which is far above 3.86, so the treatments **differ very significantly** in the days taken to recover. In practice the treatment is the dominant effect.

## 10. June 2024 Q.9 b: Latin square, four varieties of wheat

The layout is
```
C 25   B 23   A 20   D 20
A 19   D 19   C 21   B 18
B 19   A 14   D 17   C 20
D 17   C 20   B 21   A 15
```
Treatment totals: A = 68, B = 81, C = 86, D = 73. Grand total = 308, grand mean = 19.25.

| Source | SS | df | MS | F |
|---|---|---|---|---|
| Rows | 46.5000 | 3 | 15.5000 | **8.8571** |
| Columns | 7.5000 | 3 | 2.5000 | **1.4286** |
| Treatments | 48.5000 | 3 | 16.1667 | **9.2381** |
| Error | 10.5000 | 6 | 1.7500 | |
| Total | 113.0000 | 15 | | |

F(3, 6) at 5 percent = 4.76.

**Conclusion:** treatments differ significantly (9.24 > 4.76), so the **varieties of wheat differ** in yield. Rows also differ significantly (8.86 > 4.76), meaning the plots differ in fertility, which is exactly why the Latin square was used. Columns do not differ significantly (1.43 < 4.76).

## 11. June 2024 Q.10 b: anesthesia and length of hospital stay

This question gives a frequency distribution per group and asks for a chi square test of independence at 1 percent. The method, which is what carries the marks:

**Step 1, form the contingency table** with the length of stay categories as rows and the four groups A, B, C, D as columns, entering the number of patients in each cell. Add row totals and column totals, and let N be the grand total.

**Step 2, expected frequency** for each cell = (row total x column total)/N.

**Step 3, compute** chi-square = sum (O - E)^2/E over all cells.

**Step 4, degrees of freedom** = (r - 1)(c - 1), where r is the number of stay categories and c = 4 groups.

**Step 5, compare** with the table value at 1 percent and conclude: if chi-square exceeds the table value, anesthesia type has a significant effect on the length of stay; otherwise it does not.

**Note on this scan:** the table in the scanned June 2024 paper is not fully legible at any zoom level, so the cell counts cannot be read reliably. The steps above are complete and correct, but enter the counts from your printed paper before computing, and do not copy numbers from anyone else's solution.

## 12. Dec 2024 Q.9 a: one way ANOVA on three wheat varieties

A: 8, 4, 6, 7. B: 7, 6, 5, 3. C: 2, 5, 4, 4. Four plots each, N = 12.

Group totals: A = 25, B = 21, C = 15. Grand total = 61, grand mean = 5.0833.

SSC = 4(6.25 - 5.0833)^2 + 4(5.25 - 5.0833)^2 + 4(3.75 - 5.0833)^2
= 4(1.3611) + 4(0.0278) + 4(1.7778) = 5.4444 + 0.1111 + 7.1111 = **12.6667** with df = 2.

SSE = **22.2500** with df = 9.

| Source | SS | df | MS | F |
|---|---|---|---|---|
| Between varieties | 12.6667 | 2 | 6.3333 | **2.5618** |
| Error | 22.2500 | 9 | 2.4722 | |
| Total | 34.9167 | 11 | | |

F(2, 9) at 5 percent = 4.26. Since 2.5618 < 4.26, we **accept H0**: the yields of the three varieties **do not differ significantly**.

## 13. Dec 2024 Q.9 b: Latin square with five fertilizers

```
A16  B10  C11  D9   E9
E10  C9   A14  B12  D11
B15  D8   E8   C10  A18
D12  E6   B13  A13  C12
C13  A11  D10  E7   B14
```
Treatment totals: A = 72, B = 64, C = 55, D = 50, E = 40. Grand total = 281, grand mean = 11.24.

| Source | SS | df | MS | F |
|---|---|---|---|---|
| Rows | 2.1600 | 4 | 0.5400 | **1.2273** |
| Columns | 66.5600 | 4 | 16.6400 | **37.8182** |
| Treatments (fertilizers) | 122.5600 | 4 | 30.6400 | **69.6364** |
| Error | 5.2800 | 12 | 0.4400 | |
| Total | 196.5600 | 24 | | |

F(4, 12) at 5 percent = 3.26.

**Conclusion:** the fertilizers differ **very significantly** (69.64 is far above 3.26), so the choice of fertilizer matters. Columns also differ significantly (37.82), which shows the plots were not of equal fertility. Rows do not differ significantly (1.23 < 3.26).

## 14. Dec 2024 Q.10 a: two way ANOVA with coding (subtract 40)

Original data (treatments A, B, C, D against plots P, Q, R):
P: 45, 40, 38, 37. Q: 43, 41, 45, 38. R: 39, 39, 41, 41.

Coding by subtracting 40 gives
P: 5, 0, -2, -3. Q: 3, 1, 5, -2. R: -1, -1, 1, 1.

Coded grand mean = 7/12 = 0.5833.

| Source | SS | df | MS | F |
|---|---|---|---|---|
| Plots (rows) | 8.1667 | 2 | 4.0833 | **0.5345** |
| Treatments (columns) | 22.9167 | 3 | 7.6389 | **1.0000** |
| Error | 45.8333 | 6 | 7.6389 | |
| Total | 76.9167 | 11 | | |

Table values: F(2, 6) = 5.14 for plots and F(3, 6) = 4.76 for treatments.

**Conclusion:** plots give 0.5345 < 5.14 and treatments give 1.0000 < 4.76, so **neither the plots nor the treatments differ significantly**. State that the coding does not change F, which is the point of the question.

## 15. Dec 2024 Q.10 b: brands of a powder (one way ANOVA with coding)

The 3 x 4 table of 120 sales, with brands I, II, III against groups A, B, C, D:

| Brand | A | B | C | D | Total |
|---|---|---|---|---|---|
| I | 0 | 4 | 8 | 15 | 27 |
| II | 5 | 8 | 13 | 6 | 32 |
| III | 18 | 19 | 11 | 13 | 61 |
| Total | 23 | 31 | 32 | 34 | 120 |

The totals confirm the paper's figure of 120 sales.

Taking the three brands as the groups, with four observations each:

Grand mean = 120/12 = 10.
SSC = 4(6.75 - 10)^2 + 4(8 - 10)^2 + 4(15.25 - 10)^2 = 4(10.5625) + 4(4) + 4(27.5625) = 42.25 + 16 + 110.25 = **168.5000** with df = 2.
SSE = **205.5000** with df = 9.

| Source | SS | df | MS | F |
|---|---|---|---|---|
| Between brands | 168.5000 | 2 | 84.2500 | **3.6898** |
| Error | 205.5000 | 9 | 22.8333 | |
| Total | 374.0000 | 11 | | |

F(2, 9) at 5 percent = 4.26. Since 3.6898 < 4.26, we **accept H0**: there is **no significant difference in brand preference** at the 5 percent level.

The coding by 10 changes nothing in F, as expected: coded groups are (-10, -6, -2, 5), (-5, -2, 3, -4) and (8, 9, 1, 3), and F comes out as 3.6898 again.
