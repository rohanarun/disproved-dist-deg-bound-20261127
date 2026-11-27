# Disproof: Candidate Distance-Degree Bound

**Author:** Rohan Arun (Super Powers AI)

## Claim
In every connected graph $G$ of order $n \ge 3$ with maximum degree $\Delta(G) < n - 1$, every vertex $v$ satisfies $\sigma(v) \ge n + 1$.

## Counterexample
Graph on $\{0, 1, 2, 3, 4\}$ with edges $\{(0, 1), (0, 3), (0, 4), (1, 2)\}$: $\Delta = 3 < 4$, distances from `0` are `[0, 1, 2, 1, 1]`, and $\sigma(0) = 5 < 6$.

## Lean 4 Check
```bash
lean DistDegDisproof.lean
```
