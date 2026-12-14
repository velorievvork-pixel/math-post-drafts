# Morning post — 2026-12-14

**Topic:** Tricolorability — the simplest invariant in knot theory, used to
prove the trefoil knot is genuinely knotted (not secretly the unknot in
disguise). Rule: color each arc of a knot diagram with one of 3 colors so
that at every crossing, either all 3 strands meeting there are the same
color, or all 3 are different colors (with more than one color used overall
for a "nontrivial" coloring). This property is preserved by all three
Reidemeister moves (Kurt Reidemeister, 1927 — the local moves that generate
every way two diagrams of the same knot can differ), so it's a genuine knot
invariant. The unknot (a plain loop, no crossings) only admits the trivial
1-color coloring. The trefoil knot — the simplest nontrivial knot, 3
crossings — admits a real 3-coloring (3 arcs, each a different color, all 3
colors meeting at every crossing). Since the unknot can't be 3-colored
nontrivially and the trefoil can, the trefoil cannot be continuously
deformed into the unknot: it's truly knotted. (Tricolorability is a blunt
tool though — it can't tell the figure-eight knot apart from the unknot,
since the figure-eight has no nontrivial 3-coloring either; stronger
invariants like the Jones polynomial, discovered by Vaughan Jones in 1984
— part of why he won the 1990 Fields Medal — are needed for finer
distinctions.)

**Not a repeat:** Grepped every `**Topic:**` line across the entire repo
history (2026-09-10 through 2026-12-13, 300+ prior posts) and searched for
"knot", "trefoil", "tricolor", "Reidemeister", "Jones polynomial" — none
found. This is the first knot-theory post in the series.

**Accuracy check:** Verified via WebSearch across multiple independent
sources (Wikipedia's "Tricolorability" article, Kenyon College's knot
invariants course notes, nLab's "colorable knot" page) confirming: the
3-coloring rule and its definition for knots vs. links, that
tricolorability is invariant under Reidemeister moves (so it's a true knot
invariant), that the trefoil is tricolorable while the unknot is not, and
that tricolorability fails to distinguish the figure-eight knot from the
unknot. Separately verified Vaughan Jones discovered the Jones polynomial
in 1984 and won the 1990 Fields Medal (Kyoto ICM) for work connecting von
Neumann algebras to knot theory. The trefoil diagram itself was computed
from first principles, not hand-drawn: used the standard (2,3)-torus-knot
plane projection x=(2+cos 3t)cos 2t, y=(2+cos 3t)sin 2t, z=sin 3t, then
numerically located its self-intersections (scipy cKDTree nearest-pairs
search on the projected curve) and confirmed exactly 3 crossings, evenly
spaced by 2π/3 in the parameter (matching the trefoil's known 3-fold
symmetry), using the z-coordinate at each crossing to determine which
strand passes under and so where each of the 3 colored arcs should begin
and end.

**Assets:**
- `tricolorable_trefoil.png` (1800x1012) — two-panel diagram. Left: a plain
  circle (the unknot) labeled as only trivially colorable. Right: the
  trefoil knot, computed and rendered as above, with its 3 arcs drawn in 3
  distinct colors and small gaps left at each under-crossing, showing all 3
  colors meeting at every crossing.
- `tricolorable_trefoil.gif` (600x338, 12fps, 37 frames after Pillow merged
  duplicate-content hold frames, ~3s unique animation + hold, ~127KB)
  included — the trefoil's 3 colored arcs trace themselves in one at a time
  over the knot diagram, with in-frame captions progressing from "Trefoil
  knot: 3 crossings" to "Tricolorable -> truly knotted!", so the GIF is
  self-explanatory without the surrounding post text.
