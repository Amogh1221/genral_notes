# Probabilistic IR: Binary Independence Model (BIM) and BM25
### End-term preparation notes: theory, derivation, all numericals with solutions

---

## Contents
1. [Core concepts](#1-core-concepts)
2. [Derivation (Eq. 1 to Eq. 9)](#2-derivation-of-the-bim-ranking-formula)
3. [Formula sheet](#3-formula-sheet)
4. [How to solve any BIM numerical (recipe)](#4-recipe-for-any-bim-numerical)
5. [Numerical 1: "cat dog"](#5-numerical-1-query--cat-dog)
6. [Numerical 2: "machine learning"](#6-numerical-2-query--machine-learning)
7. [Numerical 3: "neural network training"](#7-numerical-3-query--neural-network-training)
8. [Numerical 4: Absent terms / full odds formula ("python programming tutorial")](#8-numerical-4-using-absent-terms-full-odds-formula)
9. [Cold-start case (IDF) + numericals](#9-cold-start-case-no-relevance-data)
10. [BM25: theory, derivation, numericals](#10-bm25--best-match-25)
11. [BIM vs BM25 table](#11-bim-vs-bm25)
12. [Extra practice problems (with answers)](#12-extra-practice-problems)
13. [Likely theory questions with model answers](#13-likely-theory-questions-with-model-answers)
14. [Common mistakes](#14-common-mistakes)
15. [Key takeaways](#15-key-takeaways)

---

## 1. Core concepts

### What is BIM?
The **Binary Independence Model (BIM)** is a foundational **probabilistic IR model**. It ranks documents by their **estimated probability of relevance** to a query. It is the direct ancestor of **BM25**, which is still used in Elasticsearch, Lucene and Solr.

### The name, broken down
| Word | Meaning |
|---|---|
| **Binary** | A term is only *present (1)* or *absent (0)* in a document. Term frequency and document length are **ignored**. |
| **Independence** | Terms are assumed to occur **independently** of each other, *given relevance*. This "naive" assumption (same as Naive Bayes) makes the model tractable. |

### Core idea in one line
Look at words that appeared **often in relevant documents** and **rarely in non-relevant documents**; use them as strong clues to rank new documents.

### Analogy (good for understanding)
Predicting which students pass an exam:

| Habit | Outcome | Verdict |
|---|---|---|
| Studied daily | Mostly passed | Strong clue |
| Skipped class often | Mostly failed | Strong clue |
| Wore a blue shirt | 50/50 | Useless clue |

BIM does the same with **words** (habits) and **relevant/non-relevant documents** (pass/fail).

### Key notation
| Symbol | Meaning |
|---|---|
| `R` | Relevance variable: R=1 relevant, R=0 non-relevant |
| `q` | Query |
| `x = (x1, ..., xM)` | Binary term-presence vector of a document (`xt` = 1 if term t is in the document) |
| `p_t = P(xt=1 \| R=1, q)` | Probability term t appears **given the document is relevant** |
| `u_t = P(xt=1 \| R=0, q)` | Probability term t appears **given the document is non-relevant** |
| `O(R \| q)` | **Prior odds** of relevance |
| `RSV` | Retrieval Status Value = the ranking score |

**Contingency table**

| | Relevant (R=1) | Non-relevant (R=0) |
|---|---|---|
| Term present (xt=1) | p_t | u_t |
| Term absent (xt=0) | 1 - p_t | 1 - u_t |

> **Intuition:** the *gap* between `p_t` and `u_t` decides how useful a term is. A term that is common in both relevant and non-relevant documents is a weak clue, even if it is very common.

---

## 2. Derivation of the BIM ranking formula

### Eq. 1: The goal
```
P(R=1 | x, q)
```
Given a document's word pattern `x` and query `q`, what is the probability that the document is relevant? We rank by this.

### Eq. 2: Bayes' Rule (flip the question)
```
P(R=1 | x,q) = P(x | R=1,q) * P(R=1 | q) / P(x | q)
P(R=0 | x,q) = P(x | R=0,q) * P(R=0 | q) / P(x | q)
```
Computing `P(R=1 | x)` directly is hard. Instead ask: "*if* a document is relevant, how likely is this word pattern?" Both expressions share the same troublesome denominator `P(x | q)`.

### Eq. 3: Switch to odds
```
O(R | x,q) = P(R=1|x,q) / P(R=0|x,q)
           = [P(R=1|q) / P(R=0|q)]  *  [P(x|R=1,q) / P(x|R=0,q)]
```
Dividing the two Bayes' expressions **cancels `P(x | q)`** for free.
- First factor `O(R | q)` = **prior odds** (odds of relevance before seeing any words).
- Example: 4 of 10 documents relevant gives `O(R|q) = 4/6 = 0.667`.

### Eq. 4: Independence assumption (Naive Bayes step)
```
P(x | R=1,q) / P(x | R=0,q)  =  PRODUCT over t=1..M of  P(xt | R=1,q) / P(xt | R=0,q)
```
One huge joint probability becomes many small per-term ratios, multiplied together.

### Eq. 5: Odds with independence plugged in
```
O(R | x,q) = O(R | q) * PRODUCT_{t=1..M}  P(xt | R=1,q) / P(xt | R=0,q)
```

### Eq. 6: Split present from absent terms
```
O(R | x,q) = O(R|q) * PRODUCT_{t: xt=1} [P(xt=1|R=1,q)/P(xt=1|R=0,q)]
                    * PRODUCT_{t: xt=0} [P(xt=0|R=1,q)/P(xt=0|R=0,q)]
```
Every word is either present or absent, so the product splits into two groups.

### Eq. 7: Define p_t and u_t
```
p_t = P(xt=1 | R=1,q)      u_t = P(xt=1 | R=0,q)
```
Then:
```
O(R | x,q) = O(R|q) * PRODUCT_{t: xt=1} (p_t / u_t) * PRODUCT_{t: xt=0} ((1-p_t) / (1-u_t))
```

### Eq. 8: Drop non-query terms
For terms **not in the query**, assume `p_t = u_t` (equally common in relevant and non-relevant documents, like "the"). Their ratio is 1, so they vanish. We only need statistics for **query terms**.

### Eq. 9: RSV (final ranking formula)
```
RSV = SUM over t with xt = qt = 1  of  log[ p_t (1 - u_t) / ( u_t (1 - p_t) ) ]
```
Sum, over every term that is **both in the query AND present in the document**, a per-term weight. Rank documents from highest RSV to lowest.

### Step-by-step: from Eq. 6, 7, 8 to Eq. 9 (frequently asked)

**Step 1.** Substitute `p_t, u_t` into Eq. 6:
`O = O(R|q) * PROD_{xt=1} (p_t/u_t) * PROD_{xt=0} ((1-p_t)/(1-u_t))`

**Step 2.** Restrict both products to **query terms only** (Eq. 8):
`O = O(R|q) * PROD_{qt=1, xt=1} (p_t/u_t) * PROD_{qt=1, xt=0} ((1-p_t)/(1-u_t))`

**Step 3.** Rewrite the absent-term product so it runs over **all** query terms, dividing out the present ones:
```
PROD_{qt=1, xt=0} (1-p_t)/(1-u_t)  =  PROD_{qt=1} (1-p_t)/(1-u_t)  /  PROD_{qt=1, xt=1} (1-p_t)/(1-u_t)
```

**Step 4.** Substitute back and combine the two products over present terms:
```
O = O(R|q) * PROD_{qt=1} (1-p_t)/(1-u_t)   *   PROD_{qt=1, xt=1}  p_t(1-u_t) / [u_t(1-p_t)]
    \_______ constant for this query _____/
```

**Step 5.** The first part is **identical for every document** (given a fixed query), so it cannot change the ranking. **Drop it:**
`O(R|x,q)  ∝  PROD_{xt=qt=1}  p_t(1-u_t) / [u_t(1-p_t)]`

**Step 6.** Take the **log** (strictly increasing, so the ranking is preserved) to turn the product into a sum:
`RSV = SUM_{xt=qt=1} log[ p_t(1-u_t) / (u_t(1-p_t)) ]`

> **Core insight:** every query term contributes to the true odds, present *or* absent. But the absent-term contributions, combined with `O(R|q)`, form one fixed number that is the same for all candidate documents. Ranking only needs *relative* scores, so that number is discarded.

---

## 3. Formula sheet

| Quantity | Formula |
|---|---|
| Prior odds | `O(R\|q) = (#relevant) / (#non-relevant)` |
| p_t | `(# relevant docs containing t) / (# relevant docs)` |
| u_t | `(# non-relevant docs containing t) / (# non-relevant docs)` |
| Term weight | `c_t = log[ p_t(1-u_t) / (u_t(1-p_t)) ]` |
| RSV | `sum of c_t over query terms present in the document` |
| Full odds | `O = O(R\|q) * PROD_{present} (p_t/u_t) * PROD_{absent} ((1-p_t)/(1-u_t))` |
| Odds to probability | `P = O / (1 + O)` |
| Present factor | `p_t / u_t` |
| Absent factor | `(1-p_t) / (1-u_t)` |
| Cold start | `p_t = 0.5`, `u_t ≈ n_t / N`, so `c_t ≈ log(N / n_t) = IDF` |
| BM25 | `Score = SUM IDF(t) * f(k1+1) / ( f + k1(1 - b + b*|D|/avgdl) )` |
| BM25 IDF | `log[ (N - n_t + 0.5) / (n_t + 0.5) ]` |

> **Log base:** the lecture uses **log base 2** in the numericals. The base does not change the ranking, only the scale. Always state the base you use.

---

## 4. Recipe for any BIM numerical

1. **Count** relevant (`S`) and non-relevant (`N-S`) documents. Prior odds `= S / (N-S)`.
2. For each **query term**, compute `p_t` and `u_t` from the tables.
3. Compute weight `c_t = log2[ p_t(1-u_t) / (u_t(1-p_t)) ]`.
4. **RSV** of a new document = sum of `c_t` for query terms it **contains**. Rank by RSV (descending).
5. If the question asks for **probability**: use the full odds formula (include absent-term factors and prior odds), then `P = O/(1+O)`.
6. Check for ties and explain *why* (same sum from different term combinations).

> **Exam tip:** "Rank the documents" means use **RSV**. "Find the probability of relevance" means use the **full odds formula**.

---

## 5. Numerical 1: Query = "cat dog"

### Training data

**Relevant documents (4): R1 to R4**

| Doc | cat | dog |
|---|---|---|
| R1 | 1 | 1 |
| R2 | 1 | 0 |
| R3 | 1 | 1 |
| R4 | 0 | 1 |

**Non-relevant documents (6): N1 to N6**

| Doc | cat | dog |
|---|---|---|
| N1 | 1 | 0 |
| N2 | 0 | 0 |
| N3 | 0 | 1 |
| N4 | 0 | 0 |
| N5 | 1 | 0 |
| N6 | 0 | 0 |

### Step 1: Prior odds
```
O(R|q) = (4/10) / (6/10) = 4/6 ≈ 0.667
```

### Step 2: p_t and u_t
| Term | p_t | u_t |
|---|---|---|
| cat | 3/4 = 0.75 | 2/6 ≈ 0.333 |
| dog | 3/4 = 0.75 | 1/6 ≈ 0.167 |

Both words appear in 75% of relevant docs, but "dog" is much rarer in non-relevant docs (17% vs 33%). A bigger gap between `p_t` and `u_t` means a stronger, more discriminating clue.

### Step 3: Term weights
```
c_cat = log2[ (0.75 * 0.667) / (0.333 * 0.25) ] = log2(6)  ≈ 2.585
c_dog = log2[ (0.75 * 0.833) / (0.167 * 0.25) ] = log2(15) ≈ 3.907
```
(Exact fractions: cat gives `0.5 / 0.0833 = 6`; dog gives `0.625 / 0.04167 = 15`.)

### Step 4: RSV scores for new documents
| Doc | Words present | RSV | Rank |
|---|---|---|---|
| D5 | cat, dog | 2.585 + 3.907 = **6.492** | 1 |
| D6 | dog only | **3.907** | 2 |
| D7 | cat only | **2.585** | 3 |
| D8 | neither | **0** | 4 |

**Final ranking: D5 > D6 > D7 > D8**

### Step 5: Full probability for D5 (complete odds formula)
D5 contains both terms, so there are no absent factors.
```
O(R | x_D5, q) = 0.667 * (0.75/0.333) * (0.75/0.167)
               = 0.667 * 2.25 * 4.5 ≈ 6.75

P(R=1 | D5) = 6.75 / (1 + 6.75) ≈ 0.871  (87%)
```

### Bonus: full probability for D6 (dog only, cat absent)
```
O = 0.667 * (0.75/0.167) * (1-0.75)/(1-0.333)
  = 0.667 * 4.5 * (0.25/0.667) = 0.667 * 4.5 * 0.375 = 1.125

P(R=1 | D6) = 1.125 / 2.125 ≈ 0.529  (53%)
```

---

## 6. Numerical 2: Query = "machine learning"

### Data

**Relevant (5): R1 to R5**

| Doc | machine | learning |
|---|---|---|
| R1 | 1 | 1 |
| R2 | 1 | 1 |
| R3 | 1 | 0 |
| R4 | 0 | 1 |
| R5 | 1 | 1 |

**Non-relevant (5): N1 to N5**

| Doc | machine | learning |
|---|---|---|
| N1 | 1 | 0 |
| N2 | 0 | 0 |
| N3 | 0 | 1 |
| N4 | 0 | 0 |
| N5 | 1 | 0 |

### Solution
Prior odds `O(R|q) = 5/5 = 1`.

| Term | p_t | u_t | Weight c_t = log2[p(1-u)/(u(1-p))] |
|---|---|---|---|
| machine | 4/5 = 0.8 | 2/5 = 0.4 | log2[(0.8*0.6)/(0.4*0.2)] = log2(6) ≈ **2.585** |
| learning | 4/5 = 0.8 | 1/5 = 0.2 | log2[(0.8*0.8)/(0.2*0.2)] = log2(16) = **4.000** |

| Doc | Contains | RSV | Rank |
|---|---|---|---|
| D1 | machine + learning | 2.585 + 4.000 = **6.585** | 1 |
| D3 | learning only | **4.000** | 2 |
| D2 | machine only | **2.585** | 3 |

**Ranking: D1 > D3 > D2.** D2 and D3 each match exactly one term, but D3 ranks higher because "learning" is more discriminating (rarer in non-relevant documents).

### Full probability for D1
```
O(R|q) = 5/5 = 1
O(R | x_D1, q) = 1 * (0.8/0.4) * (0.8/0.2) = 1 * 2.0 * 4.0 = 8.0
P(R=1 | D1) = 8.0 / 9.0 ≈ 0.889  (88.9%)
```

---

## 7. Numerical 3: Query = "neural network training"

### Data

**Relevant (6): R1 to R6**

| Doc | neural | network | training |
|---|---|---|---|
| R1 | 1 | 1 | 1 |
| R2 | 1 | 1 | 0 |
| R3 | 1 | 0 | 1 |
| R4 | 0 | 1 | 1 |
| R5 | 1 | 1 | 1 |
| R6 | 1 | 0 | 0 |

**Non-relevant (6): N1 to N6**

| Doc | neural | network | training |
|---|---|---|---|
| N1 | 1 | 0 | 0 |
| N2 | 0 | 1 | 0 |
| N3 | 0 | 0 | 1 |
| N4 | 0 | 0 | 0 |
| N5 | 1 | 1 | 0 |
| N6 | 0 | 0 | 0 |

### Term statistics and weights
Prior odds `= 6/6 = 1`.

| Term | p_t | u_t | Weight c_t (log2) |
|---|---|---|---|
| neural | 5/6 ≈ 0.833 | 2/6 ≈ 0.333 | log2[(5/6 * 4/6)/(2/6 * 1/6)] = log2(10) ≈ **3.322** |
| network | 4/6 ≈ 0.667 | 2/6 ≈ 0.333 | log2[(4/6 * 4/6)/(2/6 * 2/6)] = log2(4) = **2.000** |
| training | 4/6 ≈ 0.667 | 1/6 ≈ 0.167 | log2[(4/6 * 5/6)/(1/6 * 2/6)] = log2(10) ≈ **3.322** |

### RSV ranking
| Doc | Terms present | RSV | Rank |
|---|---|---|---|
| D1 | neural, network, training | 3.322 + 2.000 + 3.322 = **8.644** | 1 |
| D2 | neural, training | 3.322 + 3.322 = **6.644** | 2 |
| D3 | network, training | 2.000 + 3.322 = **5.322** | 3 (tie) |
| D4 | neural, network | 3.322 + 2.000 = **5.322** | 3 (tie) |

**Why the tie?** `{network, training}` and `{neural, network}` sum to the same total because "neural" and "training" have equal weights. **Why D2 beats both?** Its two matched terms (neural + training) are individually stronger clues than "network".

### Full probability for D1 (all three terms present)
```
O(R|q) = 6/6 = 1
O(R | x_D1, q) = 1 * (5/6)/(2/6) * (4/6)/(2/6) * (4/6)/(1/6)
               = 1 * 2.5 * 2.0 * 4.0 = 20

P(R=1 | D1) = 20 / 21 ≈ 0.952  (95.2%)
```

---

## 8. Numerical 4: Using absent terms (full odds formula)

**Why this matters:** RSV sums weights only for **present** terms; absent-term effects are folded into a discarded constant. To see absent terms contribute, use the **full odds formula**:

```
O(R | x,q) = O(R|q) * PROD_{xt=1} (p_t/u_t) * PROD_{xt=0} ((1-p_t)/(1-u_t))
```

A term's **absence still carries information**: if a term is very common in relevant docs (high `p_t`), a document **lacking** it is evidence *against* relevance (a factor below 1).

### Setup: Query = "python programming tutorial"

**Relevant (5)**

| Doc | python | programming | tutorial |
|---|---|---|---|
| R1 | 1 | 1 | 1 |
| R2 | 1 | 1 | 0 |
| R3 | 1 | 1 | 1 |
| R4 | 1 | 0 | 1 |
| R5 | 0 | 1 | 1 |

**Non-relevant (5)**

| Doc | python | programming | tutorial |
|---|---|---|---|
| N1 | 1 | 0 | 0 |
| N2 | 0 | 1 | 0 |
| N3 | 0 | 0 | 0 |
| N4 | 1 | 0 | 0 |
| N5 | 0 | 0 | 1 |

Prior odds `O(R|q) = 5/5 = 1.0`.

| Term | p_t | u_t | Present factor p/u | Absent factor (1-p)/(1-u) |
|---|---|---|---|---|
| python | 4/5 = 0.8 | 2/5 = 0.4 | 0.8/0.4 = **2.000** | 0.2/0.6 = **0.333** |
| programming | 4/5 = 0.8 | 1/5 = 0.2 | 0.8/0.2 = **4.000** | 0.2/0.8 = **0.250** |
| tutorial | 4/5 = 0.8 | 1/5 = 0.2 | 0.8/0.2 = **4.000** | 0.2/0.8 = **0.250** |

### Ranking three documents, each missing a different term

| Doc | python | programming | tutorial |
|---|---|---|---|
| D9 | 1 | 0 | 1 |
| D10 | 1 | 1 | 0 |
| D11 | 0 | 1 | 1 |

**D9** (present: python, tutorial; absent: programming)
```
O = 1.0 * 2.000 * 0.250 * 4.000 = 2.000   =>  P = 2/3 ≈ 66.7%
```
**D10** (present: python, programming; absent: tutorial)
```
O = 1.0 * 2.000 * 4.000 * 0.250 = 2.000   =>  P = 2/3 ≈ 66.7%
```
**D11** (present: programming, tutorial; absent: python)
```
O = 1.0 * 0.333 * 4.000 * 4.000 = 5.333   =>  P = 5.333/6.333 ≈ 84.2%
```

**Final ranking: D11 > D9 = D10.**
Missing "python" (the weakest clue, common even in non-relevant docs) hurts least. Missing "programming" or "tutorial" (both strong, equally discriminating) hurts equally, since both apply the same penalty factor (x0.25).

### Contrast: RSV (present terms only) on the same documents
Weights: `c_python = log2(6) ≈ 2.585`, `c_programming = log2(16) = 4.000`, `c_tutorial = log2(16) = 4.000`.

| Doc | Present terms | RSV |
|---|---|---|
| D11 | programming, tutorial | **8.000** |
| D9 | python, tutorial | **6.585** |
| D10 | python, programming | **6.585** |

RSV gives the **same ranking order** as the full formula (D11 first, D9 = D10 tied). This is expected: RSV differs from the full odds only by a constant that is the same across all documents for a fixed query. **RSV is sufficient for ranking; the full formula is needed only when an actual probability value is required.**

---

## 9. Cold-start case: no relevance data

When a query is brand new, there are no relevant/non-relevant labels to count from, so we use reasonable guesses.

### Why p_t = 0.5
There is no good proxy for "relevant documents" (unlike non-relevant ones, they are not a large, easily accessible set). With zero evidence, the most defensible choice is the **maximally uninformative guess** `p_t = 0.5` (maximum uncertainty, like a fair coin). Any other value would require justifying a lean toward "term present" or "term absent" in relevant documents, evidence we do not have.

### Why u_t ≈ n_t / N
For almost any specific query, the **overwhelming majority** of the collection is non-relevant, so "the whole collection" and "the non-relevant documents" are nearly the same group:
```
u_t ≈ n_t / N
```
where `n_t` = number of documents containing term t, `N` = total documents.

**Numeric check:** `N = 1,000,000`, `n_t = 40,000`, of which only 200 are truly relevant.
```
True u_t   = (40,000 - 200) / (1,000,000 - 200) = 39,800 / 999,800 ≈ 0.03981
Approx u_t = 40,000 / 1,000,000                 = 0.04000
```
Nearly identical, because relevant docs are a negligible slice.

### The RSV weight collapses to IDF
Substitute `p_t = 0.5`; the two 0.5's cancel:
```
c_t = log[ 0.5(1 - u_t) / (0.5 * u_t) ] = log[ (1 - u_t)/u_t ]  ≈  log(N / n_t)  =  IDF(t)
```
> **Big conclusion:** classic **IDF is not an arbitrary heuristic**. It emerges naturally as the **cold-start special case** of the probabilistic BIM model.

### Numericals on cold start (practice, with solutions)

**Q.** `N = 1000`. Compute the cold-start weight (log2) for a term with (a) `n = 10`, (b) `n = 100`, (c) `n = 500`, (d) `n = 900`.

**Solution** (use `c = log2[(1-u)/u]`, `u = n/N`):
| n | u = n/N | (1-u)/u | c = log2 | Comment |
|---|---|---|---|---|
| 10 | 0.01 | 99 | **6.63** | rare word, high weight |
| 100 | 0.10 | 9 | **3.17** | |
| 500 | 0.50 | 1 | **0** | no information |
| 900 | 0.90 | 0.111 | **-3.17** | negative weight: very common word |

(If you use the approximation `log2(N/n)`: 6.64, 3.32, 1.00, 0.15. The approximation is only valid when `n << N`.)

**Observation:** a term in more than half the collection gets a **negative** weight under the exact formula. This is why some systems clip weights at 0 or use smoothed IDF (see BM25).

---

## 10. BM25 (Best Match 25)

BM25 is BIM's **practical successor**. It fixes BIM's two biggest weaknesses, **ignoring term frequency** and **ignoring document length**, while keeping the same probabilistic foundation.

### The formula
```
Score(D,Q) = SUM_{t in Q}  IDF(t) * [ f(t,D) * (k1 + 1) ] / [ f(t,D) + k1 * ( 1 - b + b * |D|/avgdl ) ]
```

| Symbol | Meaning |
|---|---|
| `IDF(t) = log[(N - n_t + 0.5)/(n_t + 0.5)]` | Inherited from BIM's cold-start weight, **with smoothing** (+0.5) |
| `f(t,D)` | Actual **term-frequency count** of t in D (not just present/absent) |
| `k1` | Controls how quickly TF **saturates** (typically 1.2 to 2.0) |
| `b` | Controls **document-length normalization** strength (typically 0.75). `b=0` means no normalization; `b=1` means full normalization |
| `|D|`, `avgdl` | This document's length, and the collection's average document length |

### How BM25 is derived from BIM (6 steps)

**Step 1: The 2-Poisson model.** Imagine documents fall into an **"elite"** class (genuinely about the topic, using the term frequently) or a **"non-elite"** class (using it rarely, if at all). Each class has its own Poisson distribution over term counts.

**Step 2: Odds as a function of frequency.** Combining the two Poisson likelihoods via Bayes' Rule (same logic as BIM) gives an odds-of-relevance curve that **rises steeply** for the first few occurrences, then **flattens** (saturates).

**Step 3: Approximate the curve.** The true 2-Poisson formula is complex and hard to fit. Robertson and Walker found that the simple function
```
g(f) = f / (f + k1)
```
closely mimics its shape with only one tunable parameter. Check: `g(0) = 0`, `g(k1) = 0.5`, `g(f) -> 1` as `f -> infinity`.

**Step 4: Rescale to match BIM at f = 1.** Multiply by `(k1 + 1)`:
```
f * (k1 + 1) / (f + k1)       (equals 1 when f = 1)
```
So a single occurrence recovers BIM's baseline multiplier of 1.

**Step 5: Attach to BIM's original weight.**
```
RSV_term = log[ p_t(1-u_t) / (u_t(1-p_t)) ]  *  f(k1+1)/(f+k1)
           \________ BIM's weight _________/     \__ saturation __/
```
With the cold-start simplification (`p_t = 0.5`, `u_t ≈ n_t/N`) the BIM weight becomes smoothed `IDF(t)`, which gives BM25's term component.

**Step 6: Document length normalization** (**empirical, NOT derived from Poisson math**). The 2-Poisson model assumes fixed document length, which is unrealistic (longer documents naturally have higher counts). So `k1` is replaced with a length-adjusted version:
```
k1  ->  k1 * ( 1 - b + b * |D|/avgdl )
```
This was added afterwards based on **empirical testing**, not derived from the probabilistic model.

### Numerical 5: BM25 worked example (from lecture)

**Given:** Query = "python programming". `N = 10`, `avgdl = 100`. `IDF(python) = 1.5`, `IDF(programming) = 2.0`. `k1 = 1.5`, `b = 0.75`. Document D has length 150; "python" occurs **4** times, "programming" occurs **1** time.

**Step 1: Length-normalization factor**
```
1 - b + b * |D|/avgdl = 1 - 0.75 + 0.75 * (150/100) = 0.25 + 1.125 = 1.375
```
**Step 2: Denominator constant** `k1 * 1.375 = 1.5 * 1.375 = 2.0625`

**Step 3: "python" contribution** (f = 4)
```
TF part = (4 * 2.5) / (4 + 2.0625) = 10 / 6.0625 ≈ 1.650
contribution = IDF * TF part = 1.5 * 1.650 ≈ 2.475
```
**Step 4: "programming" contribution** (f = 1)
```
TF part = (1 * 2.5) / (1 + 2.0625) = 2.5 / 3.0625 ≈ 0.816
contribution = 2.0 * 0.816 ≈ 1.633
```
**Step 5: Total score**
```
Score = 2.475 + 1.633 ≈ 4.108
```

### Numerical 6: TF saturation (practice)
**Q.** With `k1 = 1.5` and no length effect (`|D| = avgdl`), compute the TF multiplier `f(k1+1)/(f+k1)` for f = 1, 2, 5, 20. What is the limit as f grows?

**Solution:**
| f | f * 2.5 / (f + 1.5) |
|---|---|
| 1 | 2.5 / 2.5 = **1.000** |
| 2 | 5 / 3.5 = **1.429** |
| 5 | 12.5 / 6.5 = **1.923** |
| 20 | 50 / 21.5 = **2.326** |
| infinity | **k1 + 1 = 2.5** (upper bound) |

Going from 1 to 2 occurrences adds 0.43, but going from 5 to 20 adds only 0.40 even though it is 15 more occurrences. That is **saturation**. Maximum possible multiplier = `k1 + 1`.

### Numerical 7: Effect of document length (practice)
**Q.** `k1 = 1.2`, `b = 0.75`, `avgdl = 100`, term frequency `f = 2`. Compute the TF part for a document of length (a) 50 and (b) 200.

**Solution:**
- (a) `|D| = 50`: factor `= 0.25 + 0.75*0.5 = 0.625`; denominator `= 2 + 1.2*0.625 = 2.75`; numerator `= 2 * 2.2 = 4.4`; TF part `= 4.4/2.75 = ` **1.600**
- (b) `|D| = 200`: factor `= 0.25 + 0.75*2 = 1.75`; denominator `= 2 + 1.2*1.75 = 4.1`; TF part `= 4.4/4.1 = ` **1.073**

**Conclusion:** the same term count scores much lower in a long document (1.073) than in a short one (1.600). Long documents are penalized.

### Numerical 8: BM25 IDF (practice)
**Q.** `N = 1000`, `n_t = 10`. Compute `IDF = log2[(N - n_t + 0.5)/(n_t + 0.5)]`.

**Solution:** `(1000 - 10 + 0.5)/(10 + 0.5) = 990.5/10.5 = 94.33`; `log2(94.33) ≈ ` **6.56** (compare with plain `log2(N/n) = 6.64`).

---

## 11. BIM vs BM25

| Feature | BIM (RSV) | BM25 |
|---|---|---|
| Term presence | Binary (0/1) | Actual frequency count |
| Document length | Ignored | Explicitly normalized |
| Term weight source | `log[p_t(1-u_t)/(u_t(1-p_t))]` | Smoothed IDF |
| Repeated-term saturation | N/A | Built in via `k1` |
| Needs relevance judgments? | Yes (or use cold-start guesses) | No (uses IDF, collection statistics only) |
| Practical use today | Mostly pedagogical | Default ranker in Elasticsearch, Lucene, Solr |

**Shared limitation:** both treat query terms **independently**, so correlated terms (e.g., "New York") are not handled well.

---

## 12. Extra practice problems (with answers)

### Problem A: full BIM computation from scratch
**Query = "data mining".** Training set: 4 relevant, 8 non-relevant documents.

| Term | # relevant docs containing it | # non-relevant docs containing it |
|---|---|---|
| data | 3 | 4 |
| mining | 4 | 2 |

Test documents: D1 contains both terms; D2 contains only "data"; D3 contains only "mining"; D4 contains neither.
**(a)** Prior odds. **(b)** p, u, weights. **(c)** RSV ranking. **(d)** P(relevant) for D2.

**Solution**
- **(a)** `O(R|q) = 4/8 = 0.5`
- **(b)**
  - data: `p = 3/4 = 0.75`, `u = 4/8 = 0.5`; `c = log2[(0.75*0.5)/(0.5*0.25)] = log2(3) ≈ 1.585`
  - mining: `p = 4/4 = 1.0`, `u = 2/8 = 0.25`. Here `1 - p = 0`, so the weight is **undefined (division by zero)**. This is the classic zero-probability problem: apply **smoothing** (see note below).
- **Smoothing fix** (add 0.5 to counts, 1 to totals): `p = (s+0.5)/(S+1)`, `u = (n-s+0.5)/(N-S+1)`.
  - data: `p = 3.5/5 = 0.7`, `u = 4.5/9 = 0.5`; `c = log2[(0.7*0.5)/(0.5*0.3)] = log2(2.333) ≈ 1.222`
  - mining: `p = 4.5/5 = 0.9`, `u = 2.5/9 = 0.2778`; `c = log2[(0.9*0.7222)/(0.2778*0.1)] = log2(23.4) ≈ 4.55`
- **(c)** D1 = 1.222 + 4.55 = **5.77**; D3 (mining) = **4.55**; D2 (data) = **1.222**; D4 = **0**. Ranking: **D1 > D3 > D2 > D4**.
- **(d)** D2 (data present, mining absent), smoothed values:
  `O = 0.5 * (0.7/0.5) * (0.1/0.7222) = 0.5 * 1.4 * 0.1385 = 0.097`; `P = 0.097/1.097 ≈ 0.088` (about 8.8%).

> **Note (smoothing):** the lecture examples avoid p=1 or u=0. In an exam, if you hit p=0, p=1, u=0 or u=1, say that the weight is undefined and apply the +0.5 smoothing above.

### Problem B: interpreting weights
**Q.** Term X has `p = 0.6, u = 0.6`. Term Y has `p = 0.9, u = 0.3`. Which is more useful and what is X's weight?

**A.** X: `c = log[(0.6*0.4)/(0.6*0.4)] = log(1) = 0` (useless, like the "blue shirt"). Y: `c = log2[(0.9*0.7)/(0.3*0.1)] = log2(21) ≈ 4.39` (strong clue). **Y is far more useful.** Usefulness depends on the *gap* between p and u, not on how frequent the term is.

### Problem C: a negative weight
**Q.** Term Z has `p = 0.2, u = 0.5`. Compute its weight and interpret.

**A.** `c = log2[(0.2*0.5)/(0.5*0.8)] = log2(0.25) = -2`. **Negative weight:** the term appears *more* in non-relevant documents, so its presence is evidence **against** relevance.

### Problem D: tie reasoning
**Q.** Two terms have weights 3.0, 1.5, 1.5. Document A has terms {1, 2}; Document B has terms {2, 3}. Rank them.

**A.** A = 3.0 + 1.5 = 4.5; B = 1.5 + 1.5 = 3.0. **A > B.**

---

## 13. Likely theory questions with model answers

**Q1. What is the Binary Independence Model? Explain the two assumptions.**
A probabilistic IR model that ranks documents by estimated probability of relevance. *Binary*: documents are 0/1 term-presence vectors (no term frequency, no length). *Independence*: given relevance, terms occur independently (naive assumption), so the joint probability factorizes into a product of per-term probabilities.

**Q2. Why do we use odds instead of probability? (Eq. 3)**
Dividing `P(R=1|x,q)` by `P(R=0|x,q)` cancels the intractable denominator `P(x|q)`, and since odds are a monotonic function of probability, ranking is preserved.

**Q3. Why can we drop terms not in the query? (Eq. 8)**
We assume `p_t = u_t` for non-query terms; their ratio is 1, so they contribute nothing to the odds.

**Q4. Why is the log taken in RSV?**
The log is strictly increasing, so it preserves ranking, and it converts a product of per-term ratios into a **sum** (numerically stable and cheaper).

**Q5. Why can the constant term be dropped in the derivation?**
`O(R|q) * PROD_{qt=1} (1-p_t)/(1-u_t)` is the same for every document for a given query, so it cannot change relative order.

**Q6. Difference between RSV and full probability?**
RSV is a rank-equivalent score (sum over present query terms); it is not a probability. The full odds formula includes the prior odds and absent-term factors and gives `P = O/(1+O)`. Use RSV to rank; use the full formula when a probability is demanded.

**Q7. How does IDF arise from BIM?**
With no relevance data set `p_t = 0.5` (maximum uncertainty) and `u_t ≈ n_t/N` (almost all documents are non-relevant). Then `c_t = log[(1-u_t)/u_t] ≈ log(N/n_t) = IDF`.

**Q8. Why is `p_t = 0.5` chosen in cold start?**
No good proxy exists for relevant documents, and there is no evidence either way, so the maximally uninformative value is chosen.

**Q9. Why is `u_t ≈ n_t/N` a good approximation?**
Relevant documents are a negligible fraction of the collection, so the whole collection is almost the same as the non-relevant set. (Example: 39,800/999,800 = 0.0398 vs 40,000/1,000,000 = 0.04.)

**Q10. What are BIM's weaknesses, and how does BM25 fix them?**
BIM ignores term frequency and document length. BM25 adds a saturating TF function `f(k1+1)/(f+k1)` (from a 2-Poisson approximation) and a length normalization `1 - b + b|D|/avgdl`.

**Q11. Explain the roles of k1 and b.**
`k1` controls TF saturation (higher means TF keeps mattering longer; `k1=0` means binary). `b` controls length normalization (`b=0` none, `b=1` full).

**Q12. Which parts of BM25 are theoretically derived and which are empirical?**
IDF and the TF-saturation shape (Poisson/BIM based, with an approximating function) are probabilistic. **Document length normalization is empirical.**

**Q13. Main limitation shared by BIM and BM25?**
Term independence: correlated terms such as "New York" are treated as independent.

---

## 14. Common mistakes

1. **Mixing up RSV and probability.** RSV is not a probability. Convert via the full odds formula.
2. **Forgetting the prior odds** `O(R|q)` in the full formula (it is a multiplier, not 1, unless #relevant = #non-relevant).
3. **Ignoring absent-term factors** `(1-p)/(1-u)` when computing probability.
4. **Computing p over all documents** instead of over **relevant** documents only (and u over **non-relevant** only).
5. **Using the term's frequency instead of the gap** between p and u to judge usefulness.
6. **Forgetting `P = O/(1+O)`** at the end.
7. **Mixing log bases** (use log2 consistently, as in the lecture).
8. **Saying length normalization in BM25 is derived from probability.** It is empirical.
9. **Dividing by zero** when p or u is 0 or 1: mention smoothing.
10. Treating the BM25 `IDF` as a different thing: it is BIM's cold-start weight with +0.5 smoothing.

---

## 15. Key takeaways

1. BIM ranks documents by estimated **probability of relevance**, built from **Bayes' Rule** and the **odds trick** that cancels the intractable `P(x|q)`.
2. The **independence assumption** lets the model score one query term at a time, then combine scores by multiplication (or addition, via logs).
3. A term's weight depends on the **gap** between `p_t` (relevant docs) and `u_t` (non-relevant docs), not merely on how common the term is.
4. **RSV** sums weights of matching query terms for fast ranking; the **full odds formula** (with absent-term corrections and prior odds) is needed for an actual relevance probability.
5. With no relevance data, BIM's weight reduces to something very close to **IDF**, showing IDF is a special case of a principled probabilistic model.
6. **BM25** extends BIM with a **saturating term-frequency** function (justified by a 2-Poisson model) and an **empirical** document-length correction.
7. **Main limitation:** independence breaks down for correlated terms (e.g., "New York"), and BM25 inherits this weakness.
