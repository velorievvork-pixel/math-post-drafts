# Morning post — 2026-12-08

**Topic:** The 2023 breakthrough on diagonal Ramsey numbers R(k,k).
Ramsey's theorem (1930) says: for any k, there's a smallest number
R(k,k) such that any red/blue coloring of the edges of the complete
graph on R(k,k) vertices must contain a monochromatic clique of size
k (e.g. R(3,3) = 6 — any 2-coloring of K6's edges has a same-colored
triangle). The best known *upper* bound stayed essentially at
R(k,k) ≤ 4^k for 90 years, from Erdős & Szekeres' original 1935 proof.
In March 2023, Marcelo Campos, Simon Griffiths, Robert Morris, and
Julian Sahasrabudhe (arXiv:2303.09521, "An exponential improvement for
diagonal Ramsey", later published in Annals of Mathematics) proved
R(k,k) ≤ (4-ε)^k for some fixed constant ε > 0 — the first improvement
to the base of the exponent since 1935. A 2024 follow-up (Gupta,
Ndiaye, Norin & Wei, arXiv:2407.19026) simplified the proof and pushed
the bound further to roughly 3.8^k. (The still-standing lower bound is
much weaker, around 2^(k/2); pinning down the true growth rate remains
open.)

**Not a repeat:** grepped every `**Topic:**` line across the whole
repo history (2026-09-10 through 2026-12-07, 280+ prior posts).
Ramsey's theorem itself was touched on previously only as "R(3,3)=6 /
the party problem" in an earlier Ramsey post about the small case —
this post is about the 2023/2024 asymptotic upper-bound breakthrough,
which has not been covered before. Distinct from other previously
covered combinatorics/number-theory news posts (Busy Beaver, bounded
prime gaps, sphere packing, the Lonely Runner Conjecture, Mizohata–
Takeuchi, the 2026 Fields Medals).

**Accuracy check:** verified via WebSearch — the Campos–Griffiths–
Morris–Sahasrabudhe paper (arXiv:2303.09521, posted 16 March 2023,
later in Annals of Mathematics), Yuval Wigderson's Bourbaki seminar
exposition (arXiv:2411.09321, giving the explicit numerical
consequence R(k,k) ≤ 3.993^k), and the Gupta–Ndiaye–Norin–Wei
follow-up (arXiv:2407.19026, R(k,k) ≤ 3.8^(k+o(k))). Also confirmed via
Quanta Magazine's "After Nearly a Century, a New Limit for Patterns in
Graphs" (2 May 2023), which covers this exact result and calls it the
first improvement in the exponential growth rate since Erdős and
Szekeres. Direct WebFetch to arxiv.org and quantamagazine.org was
blocked by this session's network policy, so facts were cross-checked
across multiple independent WebSearch results rather than a single
primary-source page read.

**Assets:**
- `ramsey_numbers.png` (1200x675) — two-panel diagram. Left: a 2-colored
  K6 graph (red/blue edges) with a bold monochromatic (all-red)
  triangle highlighted, captioned R(3,3)=6. Right: a bar chart of the
  exponent base of the best known upper bound on R(k,k) by year — 4.0
  (1935, Erdős–Szekeres), 3.993 (2023, Campos–Griffiths–Morris–
  Sahasrabudhe), 3.8 (2024, Gupta–Ndiaye–Norin–Wei) — with a caption
  explaining why a small drop in the base matters enormously at large k.
- `ramsey_numbers.gif` (600x338, 12fps, ~5s of unique animation + a
  short hold, ~349KB) included — animates the R(k,k) ≤ 4^k and
  R(k,k) ≤ 3.8^k curves being traced out together on a log-scale plot
  as k grows from 1 to 60, with an in-frame caption that progresses
  from "Same since 1935" to naming the 2024 bound to a final "already
  ~22x smaller at k=60" readout, so the GIF is self-explanatory without
  the surrounding post text.
