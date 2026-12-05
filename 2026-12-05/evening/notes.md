# Evening post — 2026-12-05

**Topic:** Arrow's Impossibility Theorem (Kenneth Arrow, 1951) and the
Condorcet voting paradox it builds on (Marquis de Condorcet, 1785).
Setup: with 3 voters ranking 3 candidates as Voter 1: A>B>C, Voter 2:
B>C>A, Voter 3: C>A>B, pairwise majority votes give A beats B (2-1), B
beats C (2-1), and C beats A (2-1) — a cyclic, intransitive social
preference ("rock-paper-scissors" voting) even though every individual
voter's own ranking is perfectly rational/transitive. Arrow's theorem
generalizes this: for 3+ options, no ranked voting/social-choice
procedure can simultaneously satisfy a small set of reasonable fairness
axioms (unrestricted domain, Pareto efficiency, independence of
irrelevant alternatives, non-dictatorship) — some such paradox or
unfairness is unavoidable. Arrow received the Nobel Memorial Prize in
Economic Sciences in 1972, partly for this result.

**Not a repeat:** grepped every `**Topic:**` line across the full repo
history (2026-09-10 through 2026-12-05 morning, 260+ prior posts,
including this morning's Lonely Runner Conjecture post) — Arrow's
Impossibility Theorem / the Condorcet paradox has not been covered
before. Distinct from other previously-covered game/decision-theory
posts (Nash Equilibrium, the Secretary Problem, Parrondo's Paradox,
the Stable Marriage Problem, the 100 Prisoners Problem).

**Accuracy check:** verified via WebSearch against the Stanford
Encyclopedia of Philosophy's "Arrow's Theorem" entry (multiple
archived versions), which gives the classic 3-voter Condorcet-cycle
example and states Arrow's axioms (Unrestricted Domain, Weak Pareto,
Independence of Irrelevant Alternatives, Non-Dictatorship, Social
Ordering) and the theorem's conclusion. The specific numeric example
used in the image (A>B>C / B>C>A / C>A>B producing a Condorcet cycle)
was checked by hand: each pairwise majority is 2-1 as described above.
The 1785 Condorcet date, 1951 Arrow paper, and 1972 Nobel Prize are
well-established historical facts.

**Assets:**
- `arrows_impossibility_theorem.png` (1148x634, landscape) — two
  panels. Left: a triangular "rock-paper-scissors" cycle diagram with
  curved arrows A→B→C→A showing which candidate beats which in
  pairwise majority votes. Right: a table of the three voters' honest,
  individually-rational rankings that produce the cycle.
- `arrows_impossibility_theorem.gif` (600x338, 12fps, ~4.6s loop,
  ~190KB) included — animates the three "beats" arrows being drawn one
  at a time in sequence (A beats B, B beats C, C beats A) with a
  caption under each step, ending on "No option wins every race:
  majority rule cycles!" so the paradox is clear without reading the
  post text.
