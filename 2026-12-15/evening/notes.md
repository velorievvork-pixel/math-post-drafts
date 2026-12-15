# Evening post — 2026-12-15

**Topic:** Pell's equation, x² − N y² = 1 (solve in whole numbers). A
1,400-year relay race: Brahmagupta (628 CE) found a way to combine two
solutions into a bigger one; Bhaskara II (1150) perfected the cyclic
"chakravala" method and used it to solve the notoriously hard case N = 61
(smallest solution x = 1,766,319,049, y = 226,153,980); Fermat posed that
same N = 61 as a challenge to European rivals in 1657, apparently unaware
India had solved it five centuries earlier; and in the 1770s Euler
mislabeled the whole family of equations after John Pell, an English
mathematician who did very little actual work on it (he mainly revised a
translation of a book discussing Lord Brouncker's solution) — the name
stuck anyway and historians still call it a misattribution. Also shown:
for small N (here N = 2), the solutions (3,2), (17,12), (99,70), ...
come directly from the continued-fraction convergents of √2.

**Not a repeat:** Morning post today (2026-12-15) covered the
Stern–Brocot tree / mediants / Farey neighbors — a different topic
entirely. Grepped every `**Topic:**` line across the repo's full history
(2026-09-10 through 2026-12-15 morning, 188 prior posts) for "Pell",
"chakravala", "Brahmagupta", "Bhaskara" — no matches found. Also checked
nearby candidate topics (Gödel's incompleteness, the Ham Sandwich
theorem, the Happy Ending problem, Fermat's Last Theorem, Arrow's
Impossibility theorem, Gabriel's Horn, the Galton board) and all of those
were already covered previously, confirming Pell's equation was a fresh
and good choice.

**Accuracy check:** Verified via WebSearch across independent sources
(Wikipedia's "Pell's equation" article, MacTutor History of Mathematics
"Pell's equation", and course/lecture notes from Waterloo and Berkeley
math circles) that: Brahmagupta's 628 CE work is the earliest known
treatment and included a composition method; Bhaskara II's 1150
Bijaganita gives the first complete chakravala algorithm and solves
N = 61; Fermat posed N = 61 as a challenge in 1657 (to Frénicle, among
others); and Euler's attribution to John Pell is considered a historical
mix-up (possibly confusing Pell with Lord Brouncker, whose solution
Pell's revised translation of Rahn's "Teutsche Algebra" discussed).
The specific numbers x = 1,766,319,049, y = 226,153,980 for N = 61, and
the continued-fraction convergents of √2 (1, 3/2, 7/5, 17/12, 41/29,
99/70, ...) with their Pell solutions (3,2), (17,12), (99,70), (577,408),
were independently computed and checked by exact-integer Python script in
this session (x² − N·y² == 1 verified directly), not typed from memory.
Direct WebFetch access was unavailable in this session's network policy,
so facts were cross-checked across multiple independent WebSearch result
snippets rather than a single primary-source page read.

**Assets:**
- `pell_equation.png` (1200x675) — two-panel diagram. Left: one branch
  of the hyperbola x² − 2y² = 1 plotted exactly (not hand-drawn), with
  the first four non-trivial integer solutions marked and labeled,
  showing they land precisely on the curve, plus a note on the
  continued-fraction connection. Right: title, the equation, and a
  vertical timeline (628 CE → 1150 → 1657 → 1770s) telling the
  Brahmagupta → Bhaskara → Fermat → Euler story, ending with the
  N = 61 fun fact.
- `pell_equation.gif` (600x338, 12fps, ~4.6s after GIF frame
  deduplication, ~26KB) included — animates solution points for
  N = 2 appearing one at a time along the hyperbola (trivial → (3,2) →
  (17,12) → (99,70) → (577,408)), with an in-frame title and a caption
  box that updates per step showing the arithmetic check, so the GIF is
  self-explanatory without the surrounding post text.
