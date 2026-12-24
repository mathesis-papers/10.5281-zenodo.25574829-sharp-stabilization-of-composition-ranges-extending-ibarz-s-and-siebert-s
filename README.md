# Sharp stabilization of composition ranges extending Ibarz's and Siebert's proofs of Kotěšovec's conjecture

**Authors:** Haobo Ma, Wenlin Zhang

We extend the independent proofs by Ibarz and Siebert (xor2k) of 29 November 2026 that, as Kotěšovec conjectured (OEIS A323111, revision 14, second formula, 7 January 2019), the number a(n) of compositions of 2n with range n is asymptotic to n 2^(n−3). For fixed n ≥ 1, the count at sum n+k and range k increases strictly with positive integer k until it reaches a(n) at k ≥ n−2. Lowering the leftmost maximum marks a repeated minimum. For 3 ≤ n−k < k+4 we count the missing marks exactly by identifying a single competing part. Inclusion–exclusion accounts for multiple competitors when n−k ≥ k+4. Counting unique minima gives (n+2)2^(n−3) − a(n) ~ n φ^(n−5)/5, where φ = (1+√5)/2.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25574830](https://doi.org/10.5281/zenodo.25574830)
- Concept DOI: [https://doi.org/10.5281/zenodo.25574829](https://doi.org/10.5281/zenodo.25574829)
- License: CC-BY-4.0
- Version: 3
- Mathesis record: [oeis-a323111-half-total-composition-range](https://mathesis-omega-research.apps.chrono-ai.fun/papers/oeis-a323111-half-total-composition-range?version=3)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Sharp stabilization of composition ranges extending Ibarz's and Siebert's proofs of Kotěšovec's conjecture. Mathesis, version 3. https://doi.org/10.5281/zenodo.25574830

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/66f311268c032a544f5ec96c22e5053d5e68360d/D5/S3/Combinatorics/Compositions/HeinzA323111.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/66f311268c032a544f5ec96c22e5053d5e68360d/D5/S3/Combinatorics/Compositions/HeinzA323111.lean) | No public receipt |
| Theorem (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/66f311268c032a544f5ec96c22e5053d5e68360d/D5/S3/Combinatorics/Compositions/HeinzA323111.lean) | No public receipt |
| Theorem (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/66f311268c032a544f5ec96c22e5053d5e68360d/D5/S3/Combinatorics/Compositions/HeinzA323111.lean) | No public receipt |
| Proposition (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/66f311268c032a544f5ec96c22e5053d5e68360d/D5/S3/Combinatorics/Compositions/HeinzA323111.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
