# Yukkuri Competitive Programming — Table of Contents

A book for picking up what you need at each rating band through **hands-on practice**, built around AtCoder's **ABC / ARC / AGC** contests.  
The explanations are a back-and-forth between **Yukkuri Reimu** and **Yukkuri Marisa**. Code samples and exercise solutions are given in both **Python** and **Go**.

---

## Legend

| Symbol | Meaning |
|------|------|
| 📖 | Concept explanation (Yukkuri dialogue) |
| 🖐️ | Hands-on (exercises where you write code) |
| 🐍 / 🐹 | Python / Go implementation |
| 🎯 | Recommended AtCoder problems (with contest type and rough difficulty) |
| 🆕 | Section added in TOC v2 |
| ✏️ | Section whose scope changed in TOC v2 |
| 🔀 | Section moved from another Part in TOC v2 |

**Contest types at a glance**

| Type | Main rating range | Role in this book |
|------|----------------------|------------------|
| ABC | Gray to yellow (A–G) | The main arena from basics to intermediate. F and G are still worthwhile at yellow |
| ARC | Cyan to red | Intermediate to advanced; trains reasoning and construction |
| AGC | Yellow to red | The top tier. Even problem A is around yellow difficulty |

**Main arena per color (the assumption used in this book)**

| Color | Rating | ABC | ARC | AGC |
|----|--------------|-----|-----|-----|
| Gray | up to 400 | A–B | — | — |
| Brown | 400–800 | B–C | — | — |
| Green | 800–1200 | C–D | — | — |
| Cyan | 1200–1600 | D–E | A | — |
| Blue | 1600–2000 | E–F | A–B | — |
| Yellow | 2000–2400 | F–G | B–C | A |
| Orange | 2400–2800 | G | C–D | A–B |
| Red | 2800+ | — | D–F | B and up |

---

## File list (for browsing on GitHub)

In `docs/en/`, **one numbered Markdown file = one Part**, so you can read straight down the file list in the repository.

| File | Contents |
|----------|------|
| [00-toc.md](00-toc.md) | Table of contents (this file) |
| [00.md](00.md) | Part 0 — Introduction |
| [01.md](01.md) | Part 1 — Gray |
| [02.md](02.md) | Part 2 — Brown |
| [03.md](03.md) | Part 3 — Green |
| [04.md](04.md) | Part 4 — Cyan |
| [05.md](05.md) | Part 5 — Blue |
| [06.md](06.md) | Part 6 — Yellow |
| [07.md](07.md) | Part 7 — Orange |
| [08.md](08.md) | Part 8 — Red |
| [09.md](09.md) | Appendix A — Python Reference |
| [10.md](10.md) | Appendix B — Go Reference |
| [11.md](11.md) | Appendix C — Snippets |
| [12.md](12.md) | Appendix D — Problem Index |
| [13.md](13.md) | Appendix E — Glossary |
| [14.md](14.md) | Appendix F — Roadmap |
| [15.md](15.md) | Appendix G — References and Links |

The text includes the code you need while reading; complete runnable versions live in `solutions/` (the two are kept identical).

```
solutions/
  python/01/   # sample solutions for 01.md (gray)
  go/01/
```

---

## [00.md](00.md) — Part 0 — Introduction

| # | Section | Contents |
|---|-----|------|
| 0.1 | 📖 Goals of this book and how to read it | How to proceed at each rating band, review intervals, how it maps to the videos |
| 0.2 | 📖 Competitive programming and AtCoder ✏️ | Ratings, contest formats, the submit/judge flow, I/O for interactive problems |
| 0.3 | 🖐️ Setting up your environment | Editor, running locally, submission templates |
| 0.4 | 🐍🐹 Choosing a language and common rules ✏️ | When to use Python or Go, submitting with PyPy, how we treat AtCoder Library (ACL), I/O, constants, recursion limits |
| 0.5 | 📖 How to follow the Yukkuri dialogue | Reimu = the beginner's view, Marisa = supplements and next steps |

---

## [01.md](01.md) — Part 1 — Gray (up to 400)  
**Goal**: Solve ABC A–B on your own. Build basic implementation skill and a feel for "will this run in time?"

| # | Section | Main topics | Contest guide |
|---|-----|--------------|----------------|
| 1.1 | 📖 Standard input and output | `stdin` / `print`, multiple lines, separators | ABC A |
| 1.2 | 🖐️ Arithmetic, conditionals, loops | `if` / `for` / `while`, remainders | ABC A |
| 1.3 | 📖 Arrays, lists, and string basics | Indexing, slicing, concatenation, length | ABC A–B |
| 1.4 | 🖐️ Brute force and estimating complexity ✏️ | Double loops, trying every subarray, judging from the constraints whether O(N²) passes (rule of thumb: 1 second ≈ 10⁸ operations) | ABC B |
| 1.5 | 📖 Functions, scope, debugging | Splitting into functions, print debugging, common bugs | ABC B |
| 1.6 | 🖐️ Simulation | Updating state exactly as the statement says | ABC B |
| 1.7 | 📖 Math basics | GCD, multiples, parity | ABC B |
| 1.8 | 🎯 Gray wrap-up hands-on | A set of past ABC problems (mostly A, some B) | ABC A–B |

**Part 1 milestone**: Rating around 400; ABC A is reliable and you can start on B.

---

## [02.md](02.md) — Part 2 — Brown (400–800)  
**Goal**: Solve ABC B–C. Develop a feel for brute-force patterns, sorting, greedy, and prefix sums.

| # | Section | Main topics | Contest guide |
|---|-----|--------------|----------------|
| 2.1 | 📖 Sorting and custom comparison | Ascending/descending, sorting pairs | ABC B–C |
| 2.2 | 🖐️ Bitmask and permutation brute force 🆕 | Enumerating 2ⁿ choices, `itertools.product` / `permutations`, next permutation in Go | ABC B–C |
| 2.3 | 🖐️ Greedy (introduction) | Interval scheduling, the coin example | ABC C |
| 2.4 | 📖 Two-dimensional grids | Direction arrays, representing walls and mazes | ABC C |
| 2.5 | 🖐️ Prefix sums and differences (1D) | Range sums, O(1) queries, the imos method (1D) | ABC C |
| 2.6 | 📖 Sets, dictionaries, counters | Deduplication, frequencies, defaultdict / map | ABC C |
| 2.7 | 🖐️ String processing | Substrings, lexicographic order, replacement | ABC C |
| 2.8 | 📖 Coordinate compression (introduction) | Why discretize, and how | ABC C–D |
| 2.9 | 🎯 Brown wrap-up hands-on ✏️ | Past ABC B–C problems | ABC B–C |

**Part 2 milestone**: Rating around 800; ABC B is reliable and you can start on C.

---

## [03.md](03.md) — Part 3 — Green (800–1200)  
**Goal**: Solve ABC C–D. Learn the "patterns" of the standard algorithms.

| # | Section | Main topics | Contest guide |
|---|-----|--------------|----------------|
| 3.1 | 📖 Depth-first and breadth-first search | Grid BFS/DFS, connected components | ABC C–D |
| 3.2 | 🖐️ Binary search | Binary search on the answer, lower_bound equivalents | ABC D |
| 3.3 | 📖 Stacks, queues, deques | Matching brackets, introduction to sliding windows | ABC D |
| 3.4 | 🖐️ Dynamic programming (introduction) | Knapsack, counting paths, LIS (O(N²)) | ABC D |
| 3.5 | 📖 Graph basics | Adjacency lists, trees, parent-child relations | ABC D |
| 3.6 | 📖 Union-Find (DSU) 🔀 | Connectivity queries, number of components, groundwork for Kruskal | ABC D |
| 3.7 | 🖐️ Topological sort | DAGs, dependencies | ABC D |
| 3.8 | 📖 Math: integers and combinatorics basics ✏️ | Primality testing, divisor enumeration, the sieve of Eratosthenes, exponentiation by squaring, nCr and Pascal's triangle | ABC C–D |
| 3.9 | 📖 Priority queues | Introduction to Dijkstra, greedy + heap | ABC D |
| 3.10 | 🎯 Green wrap-up hands-on ✏️ | Past ABC C–D problems | ABC C–D |

**Part 3 milestone**: Rating around 1200; ABC C is reliable and you can start on D.

---

## [04.md](04.md) — Part 4 — Cyan (1200–1600)  
**Goal**: Solve ABC D–E and ARC A. Applied data structures and DP.

| # | Section | Main topics | Contest guide |
|---|-----|--------------|----------------|
| 4.1 | 🖐️ Shortest paths | Dijkstra (applied), 0-1 BFS, Warshall (small N) | ABC E |
| 4.2 | 📖 2D prefix sums and the imos method ✏️ | Rectangle sums, 2D imos (1D is covered in 2.5) | ABC E |
| 4.3 | 🖐️ Applied DP | Interval DP, introductions to tree DP and bitmask DP | ABC E / ARC A |
| 4.4 | 🖐️ Digit DP 🆕 | "How many numbers up to N satisfy the condition", the tight flag | ABC E / ARC A |
| 4.5 | 📖 Segment tree and Fenwick tree (introduction) | Point update / range sum, how it maps to ACL's segtree | ABC E |
| 4.6 | 🖐️ Sliding window and two pointers | Subarrays that satisfy a condition | ABC E |
| 4.7 | 📖 Math: modular inverse and Fermat | Division under a modulus, fast combinations | ABC E / ARC A |
| 4.8 | 📖 Bipartite check ✏️ | 2-coloring, odd cycles (matching moved to 5.4) | ABC E |
| 4.9 | 📖 Linearity of expectation and the contribution technique 🆕 | Computing totals via "how many times is each element counted?", decomposing expectations | ABC E / ARC A |
| 4.10 | 🎯 Cyan wrap-up hands-on ✏️ | ABC D–E + ARC A | ABC / ARC A |

**Part 4 milestone**: Rating around 1600; ABC D is reliable, and you can start on ABC E and ARC A.

---

## [05.md](05.md) — Part 5 — Blue (1600–2000)  
**Goal**: Solve ABC E–F and ARC A–B. Systematize intermediate techniques and step into reasoning and construction.

| # | Section | Main topics | Contest guide |
|---|-----|--------------|----------------|
| 5.1 | 📖 Minimum spanning trees and Kruskal | Sorting edges + DSU | ABC E–F |
| 5.2 | 🖐️ Longest common / increasing subsequence (applied) | DP + binary search, LIS in O(N log N) | ABC F / ARC A |
| 5.3 | 📖 Segment tree (applied) | Introduction to lazy propagation | ABC F |
| 5.4 | 🖐️ Introduction to flow and bipartite matching ✏️ | Max flow, intuition for min cut, reducing bipartite matching to flow | ABC F / ARC B |
| 5.5 | 📖 Game theory and Nim | Grundy numbers, xor | ABC F / ARC B |
| 5.6 | 📖 Strings: rolling hash, KMP, Z algorithm ✏️ | Comparing substrings by hash, pattern matching | ABC F |
| 5.7 | 🖐️ Computational geometry (introduction) | Convex hull, CCW, intersection tests | ABC F |
| 5.8 | 📖 Probability and expectation DP | Probability DP, recurrences | ABC F / ARC B |
| 5.9 | 📖 Introduction to construction and reasoning 🆕 | Patterns for constructive problems, invariants and parity, experimenting on small cases | ARC A–B |
| 5.10 | 🎯 Blue wrap-up hands-on ✏️ | ABC E–F + ARC A–B | ABC / ARC |

**Part 5 milestone**: Rating around 2000; ABC E and ARC A are reliable, and you can start on ABC F and ARC B.

---

## [06.md](06.md) — Part 6 — Yellow (2000–2400)  
**Goal**: ABC F–G, ARC B–C, and AGC A. Combining data structures, DP, and math.

| # | Section | Main topics | Contest guide |
|---|-----|--------------|----------------|
| 6.1 | 📖 Advanced DP | Matrix exponentiation, introduction to the Convex Hull Trick | ABC G / ARC C |
| 6.2 | 🖐️ Centroid decomposition and LCA | Path queries, binary lifting | ABC G / ARC C |
| 6.3 | 📖 Square root decomposition | Introduction to Mo's algorithm | ABC G |
| 6.4 | 📖 FFT and NTT (introduction) | Convolution, polynomials | ABC G / ARC C |
| 6.5 | 🖐️ Max flow and min-cost flow (applied) | Min-cost flow, reductions to the assignment problem | ABC G / ARC C |
| 6.6 | 📖 Strings: suffix arrays and Aho-Corasick | Repeated structure, multiple patterns | ABC G / ARC C |
| 6.7 | 📖 Combinatorics (applied) | Inclusion-exclusion, Burnside, introduction to the matrix tree theorem | ARC C / AGC A |
| 6.8 | 🎯 Yellow wrap-up hands-on ✏️ | ABC F–G + ARC B–C + AGC A | ABC / ARC / AGC |

**Part 6 milestone**: Rating around 2400; ARC B is reliable, and you can start on ARC C and AGC A.

---

## [07.md](07.md) — Part 7 — Orange (2400–2800)  
**Goal**: ARC C–D and AGC A–B. Deep dives into individual techniques used in hard problems.

| # | Section | Main topics | Contest guide |
|---|-----|--------------|----------------|
| 7.1 | 📖 Meet in the middle | Splitting the exponent in half | ARC C–D |
| 7.2 | 🖐️ Persistent data structures | Introduction to persistent segment trees | ARC D |
| 7.3 | 📖 Link-cut trees and heavy-light decomposition | Queries on trees (mainly HLD; LCT is optional extra) | ARC D |
| 7.4 | 📖 Linear algebra in competitive programming | Gaussian elimination, xor basis | ARC D / AGC B |
| 7.5 | 🖐️ Geometry (applied) | Half-planes, circles, closest pair | ARC D |
| 7.6 | 📖 Graphs: strongly connected components and 2-SAT | Modeling logical formulas | ARC C–D |
| 7.7 | 📖 Number theory (applied) ✏️ | Primitive roots, discrete logarithm, Chinese remainder theorem (FFT is covered in 6.4) | ARC D / AGC B |
| 7.8 | 🎯 Orange wrap-up hands-on ✏️ | ARC C–D + AGC A–B | ARC / AGC |

**Part 7 milestone**: Rating around 2800; ARC C and AGC A are reliable, and you can start on AGC B.

---

## [08.md](08.md) — Part 8 — Red (2800+)  
**Goal**: ARC D–F and AGC B onward. "Read, imitate, extend" by theme. Reasoning and construction take center stage.

| # | Section | Main topics | Contest guide |
|---|-----|--------------|----------------|
| 8.1 | 📖 Breaking problems down and reasoning ✏️ | Rephrasing, necessary and sufficient conditions, invariants, weak and strong constraints | ARC E–F / AGC B and up |
| 8.2 | 🖐️ Constructive problems (applied) 🆕 | AGC-style construction, inductive construction, from existence proof to algorithm | AGC B–D |
| 8.3 | 📖 Applied data structures ✏️🔀 | Applied BIT, segbeats and wavelet (as supplements) | ARC E–F |
| 8.4 | 📖 Algebraic structures in competitive programming | Groups, rings, monoids, convolution | AGC C and up |
| 8.5 | 📖 Constant factors and optimization ✏️ | Pruning, pushing memory and constants to the limit (complexity estimation itself is covered in 1.4) | ARC / AGC |
| 8.6 | 🖐️ Red practice: reading and reproducing | Walkthroughs of selected problems (long-form Yukkuri) | Hardest ARC / AGC |
| 8.7 | 🎯 Red wrap-up hands-on | AGC B and up + ARC E–F + a supplement on international contest styles | ARC / AGC |

**Part 8 milestone**: Rating 2800+; you can aim to score on ARC D and beyond and AGC B and beyond.

---

## Appendices ([09.md](09.md)–[15.md](15.md))

| File | Contents |
|----------|------|
| [09.md](09.md) | 🐍 Python reference |
| [10.md](10.md) | 🐹 Go reference |
| [11.md](11.md) | Snippets (I/O, mod, INF, recursion, main) |
| [12.md](12.md) | Problem index (Part ↔ AtCoder problem ID) |
| [13.md](13.md) | Glossary |
| [14.md](14.md) | Roadmap by rating band |
| [15.md](15.md) | References and links |

---

## Repository layout

```
docs/en/
  00-toc.md    # table of contents
  00.md … 08.md   # Parts 0–8 (one file each)
  09.md … 15.md   # appendices
solutions/
  python/{00,01,…}/   # number matches NN in docs/en/NN.md (01.md → python/01/)
  go/{00,01,…}/
```

**What each Part file (`01.md` etc.) contains**

1. Goals and milestone check  
2. Yukkuri explanation (the Reimu and Marisa dialogue script)  
3. Hands-on (steps, checkpoints, recommended problems)  
4. Links to code (`solutions/python/…`, `solutions/go/…`)  
5. On to the next file (e.g. the end of `01.md` → [02.md](02.md))  

---

## Recommended way to proceed

1. Start reading **from the Part for your rating** (earlier Parts are for review and can be skipped).  
2. Within each Part, go **📖 → 🖐️ → 🎯**. Compare the **Python and Go** versions of the code.  
3. For problems with explanations, stop at the **💡 Hint** after the summary and think. Even 5–10 minutes of your own thought sticks better than reading the answer first.  
4. Once you finish the **wrap-up hands-on**, move on to the Part for the next color.  
5. ARC appears in earnest from **cyan**, and AGC from **yellow**. Before that you can focus on ABC.  
6. For reasoning and construction (5.9 → 8.1 → 8.2), the **habit of experimenting on small cases** works better than memorization. From blue onward, keep it in mind every time.

---

## Revision history (v1 → v2)

The text (`docs/en/NN.md`), the appendices ([12.md](12.md), [13.md](13.md), [14.md](14.md)), and `solutions/` are all updated for v2. Section numbers map from v1 as follows.

| v1 | v2 | Change |
|------|------|----------|
| 1.4 | 1.4 | Added complexity estimation |
| — | 2.2 | 🆕 Bitmask and permutation brute force |
| 2.2–2.8 | 2.3–2.9 | Renumbered (+1). Removed the ARC A trial from 2.9 |
| 4.1 | 3.6 | 🔀 Moved Union-Find to green |
| 3.6 | 3.7 | Renumbered (+1) |
| 3.7 | 3.8 | Added primes, divisors, the sieve, and exponentiation by squaring |
| 3.8, 3.9 | 3.9, 3.10 | Renumbered (+1). Removed ARC A from 3.10 |
| 4.2–4.4 | 4.1–4.3 | Renumbered (−1). 4.2 leaves 1D prefix sums to 2.5 and focuses on 2D |
| — | 4.4 | 🆕 Digit DP |
| 4.8 | 4.8 | Moved matching to 5.4; now only the bipartite check |
| — | 4.9 | 🆕 Linearity of expectation and the contribution technique |
| 4.9 | 4.10 | Removed the AGC A trial; changed to ARC A |
| 5.4 | 5.4 | Added bipartite matching |
| 5.6 | 5.6 | Added rolling hash |
| — | 5.9 | 🆕 Introduction to construction and reasoning |
| 5.9 | 5.10 | Removed AGC A; changed to ARC A–B |
| 6.1 | 6.1 | Unified the Japanese term for "matrix exponentiation" |
| 7.7 | 7.7 | "Fast Fourier transform and number theory" → "Number theory (applied)"; added CRT |
| — | 8.2 | 🆕 Constructive problems (applied) |
| 8.2–8.6 | 8.3–8.7 | Renumbered (+1). 8.5 now focuses on constant factors and optimization |
| All Parts | All Parts | Lowered the contest guides and milestones to match real difficulty (ARC from cyan, AGC from yellow) |


---

*Last updated: TOC v2 — NN in `docs/en/NN.md` = Part number (00 = Introduction, 09–15 = appendices). See [12.md](12.md) for problem assignments.*
