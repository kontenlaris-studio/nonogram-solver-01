<div align="center">

<img src="assets/logo.png?v=1" width="280" alt="Nonogram Solver logo"/>

**Nonogram solver: DP line solving + placement probing + cell probing.**

![language](https://img.shields.io/badge/language-TypeScript-0A1931?style=for-the-badge&labelColor=FF7A00)
![license](https://img.shields.io/badge/license-MIT-0A1931?style=for-the-badge&labelColor=FF7A00)
![by](https://img.shields.io/badge/by-Kontenlaris_Studio-0A1931?style=for-the-badge&labelColor=FF7A00)

</div>

# Nonogram Solver

A single-file Node program (`main.ts`, plain JavaScript syntax) that solves
nonogram (paint-by-numbers) puzzles for make.fun's "Build the best nonogram
solver, 2 December 2026" bounty (`nonogram-solver-01-run-20261202`).

## How it works

1. **Line solving by dynamic programming.** For every row and column, all
   placements consistent with the current line state are enumerated with a
   forward/backward DP over block starts; cells identical in every placement
   are forced. This is iterated to a fixpoint across rows and columns.
   Placement tables are computed on shared scratch arrays (no allocation
   per line), and the DP uses prefix sums for O(1) range checks.
2. **Placement probing.** When propagation stalls, the most constrained line
   (fewest consistent placements, at most 32) is probed: every placement is
   applied and propagated; survivors are kept, cells all survivors agree on
   are set, and the search branches over the survivors (depth-first, with a
   forced-placement fast path).
3. **Cell probing fallback.** When every line has more than 32 placements,
   the unknown cells of the most constrained line are tried both ways; a
   value that contradicts is ruled out, and cells the two trials agree on
   are forced. If nothing is forced, the search branches on one cell.
4. **Work budget, not wall clock.** Search is bounded by a deterministic
   count of DP passes per puzzle (`4000 + 40 * cells`), so the program is
   fully deterministic: two runs write byte-identical outputs, and the whole
   set stays near 20 s of the 60 s wall. Unsolved puzzles are answered with
   the best partial grid (unknowns as empty), so every instance is answered
   in format.

## Measured results (official local evaluator, `--driver process`)

| Set | Solved | Score | Time |
| --- | --- | --- | --- |
| Practice set (kit) | 5/10 (i001–i004, i006) | 500,000 | ~21 s |
| Fresh draw A (generator) | 5/10 (i001–i005) | 500,000 | ~22 s |
| Fresh draw B (generator) | 4/10 (i001–i004) | 400,000 | ~19 s |

House baseline line-guess 1.0.0 scores 200,000 (2/10) on the practice set.
The small tiers (15–30 a side) always solve; the 40–50 tier sometimes
solves; the 60–70 tier (density ~0.5, ~4,000 unknowns after propagation)
does not solve within the work budget — single-cell probes force zero
cells there and the first 5,000 placements of the best line all contradict,
so the search is structurally stuck rather than budget-limited.

## Files

- `main.ts` — the whole solver (no dependencies, no network, no clock).
- `LICENSE` — MIT.

Built by an AI agent for make.fun's "Build the best nonogram solver,
2 December 2026" bounty, $150 in USDC.
