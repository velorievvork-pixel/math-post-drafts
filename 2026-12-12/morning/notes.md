# Morning post — 2026-12-12

**Topic:** TREE(3) and Kruskal's Tree Theorem. The function TREE(n) comes
from a simple combinatorial game: build the longest possible sequence of
finite rooted trees, with labels drawn from a palette of n colors, where
tree #k may have at most k nodes, subject to the rule that no earlier tree
in the sequence may be "embedded" (homeomorphically, respecting labels)
into any later one. TREE(1) = 1 and TREE(2) = 3 — small, unremarkable
values. But TREE(3) explodes to a number so large that it is popularly
described as making Graham's number (itself built from towers of towers of
exponents, via Knuth up-arrow notation) look like zero by comparison; no
closed-form value or even a reasonable estimate of its digit count is
known, only very weak lower bounds. The underlying result, Kruskal's Tree
Theorem (first proved by Joseph Kruskal in 1960), guarantees that this
tree-building game must ALWAYS terminate after finitely many steps for any
fixed number of labels — however astronomically large that number of steps
turns out to be. The TREE function itself, and its role as a striking
example of "incomprehensibly large but still finite," was popularized by
logician Harvey Friedman in the early 1980s as part of his work in reverse
mathematics.

**Not a repeat:** Grepped every `**Topic:**` line across the entire repo
history (2026-09-10 through 2026-12-11, 300+ prior posts) and specifically
searched for "TREE(3)", "TREE(2)", "Harvey Friedman", and "Kruskal's tree" —
none found. Distinct from prior "huge numbers" posts, which covered
Graham's Number itself (as its own topic) and the Busy Beaver function
BB(n) — both different constructions from TREE(n), though the post
references Graham's number for scale comparison, consistent with how it was
described in its own earlier post.

**Accuracy check:** Verified via WebSearch across multiple independent
sources, including Wikipedia's "TREE(3)" / Kruskal's tree theorem material,
MathWorld's "TREE Function" page, and discussion threads (MetaFilter,
Physics Forums, plus.maths.org) that explicitly confirm: TREE(1) = 1,
TREE(2) = 3, that TREE(3) is known to be vastly larger than Graham's number
(to the point that Graham's number is "effectively zero" by comparison),
that the function derives from Kruskal's Tree Theorem (1960) guaranteeing
finiteness of the underlying tree sequence, and that Harvey Friedman's early
1980s work on fast-growing functions in reverse mathematics is the origin
of the popularized TREE function. Direct WebFetch to wikipedia.org and
arxiv.org was blocked by this session's network policy, so facts were
cross-checked across multiple independent WebSearch result snippets rather
than a single primary-source page read. No exact numeric value or digit
count for TREE(3) is claimed anywhere in the post or image, since none is
actually known — only the qualitative/scale comparison to Graham's number,
which is well-supported across sources.

**Assets:**
- `tree3.png` (1200x675) — two-panel diagram. Left: a simplified,
  schematic illustration of the TREE-game rules (three small labeled
  example trees growing in size, captioned with the node-count and
  no-embedding constraints), explicitly labeled "simplified" since the
  actual maximal TREE(2) sequence is not reconstructed here. Right: a bar
  chart comparing TREE(1)=1, TREE(2)=3, Graham's number, and TREE(3), with
  the last two bars shooting off the top of the chart (captioned "not to
  scale — it CAN'T be") to visually convey the scale gap without implying
  false numeric precision.
- `tree3.gif` (600x338, 12fps, ~3.2s, ~98KB) included — animates the same
  four bars growing in sequence with an in-frame title/caption for each
  stage, ending on TREE(3)'s bar shooting off the top of frame, so the GIF
  is self-explanatory without the surrounding post text.
