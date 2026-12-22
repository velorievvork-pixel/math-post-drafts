# Morning post — 2026-12-22

**Topic:** The Wobbly Table Theorem. A square table with four equal-length
legs, placed on a continuous (not-too-steep) but uneven floor, can always
be rotated in place to a position where all four legs touch the ground —
no shims or folded napkins required. The intuitive argument (rest 3 legs
on the floor and let the 4th leg's height-gap vary continuously as you
rotate; over a 90° turn the gap flips sign, so by the Intermediate Value
Theorem some angle makes it exactly zero) was floated by Martin Gardner
in a 1973 Scientific American column. A rigorous proof for the square
case came much later: CERN physicist André Martin, motivated by wobbly
cafeteria tables, posted "On the Stability of Four-Legged Tables" to
arXiv (math-ph/0510065) in October 2005, proving the rotation always
works as long as the local floor slope isn't too extreme (an initial
bound of about 14° was later extended to roughly 35°). A companion arXiv
paper (math/0511490) gives the simpler IVT-style argument directly for
the square case. Nature covered Martin's result in an October 2005 news
piece, noting he'd first sketched a (flawed) proof at a 1998 summer
school. Follow-up work (Gournay, arXiv:2004.09260, 2020) studies the
same question for non-square ("cyclic quadrilateral") table shapes.

**Not a repeat:** grepped every `**Topic:**` line across the repo's full
history (2026-09-10 through 2026-12-21, 300+ prior posts) for "wobbly",
"wobble", "table theorem", "four-legged" — no match. The Ham Sandwich
theorem, Brouwer's fixed-point theorem, and other IVT-adjacent topics
have appeared before, but this specific application (table balancing)
has not.

**Accuracy check:** Verified via WebSearch across independent sources —
the Harvard Math exhibit page "The wobbly Table Theorem"
(people.math.harvard.edu/~knill), a 2005 Nature news piece
(doi:10.1038/news051024-3), Scientific American's "Strange but True:
Wobbly Tables" retrospective, and the arXiv abstracts/papers themselves
(math-ph/0510065, math/0511490, arXiv:2004.09260) — that: Gardner raised
the intuitive version in 1973; André Martin (CERN) gave the first
rigorous proof for the square case, posted to arXiv in October 2005,
under a bounded-slope condition; a simpler companion IVT argument exists
for the square case; and later work generalized to other cyclic
quadrilateral table shapes. Direct WebFetch access to some of these
pages was unavailable in this sandbox's network policy, so facts were
cross-checked across multiple independent WebSearch result snippets
rather than a single primary-source page read. The specific gap(θ)
sign-change and zero-crossing shown in the images were independently
computed in this session with a Python script (fitting the plane through
3 legs via linear algebra and locating the root by bisection on an
explicit, arbitrary continuous "floor height" function) — not asserted
from memory.

**Assets:**
- `wobbly_table.png` (1200x675) — two-panel diagram. Left: a top-down
  heatmap of a smooth, continuous synthetic "floor height" function with
  a square table's footprint drawn at the computed stable rotation angle
  (≈57° in this example), all four leg markers shown touching down.
  Right: the computed gap(θ) curve for the 4th leg across a 0–90°
  rotation, showing the sign change and the zero-crossing (stable point)
  called out, with an IVT caption and source attribution.
- `wobbly_table.gif` (600x338, ~12.5fps, 60 frames + hold, ~4.8s,
  ~1.2MB) included — animates the table rotating from 0° to the stable
  angle over the same synthetic floor, with the 4th leg's marker colored
  blue/red to show which side of the floor plane it's on, a live
  gap-vs-angle tracker dot on the right panel, and an in-frame caption
  that updates each frame, ending held on "gap = 0 : all four legs
  touch!" so the GIF is self-explanatory without the surrounding post
  text.
