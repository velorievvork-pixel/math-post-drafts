# Evening post — 2026-12-11

**Topic:** The Borsuk–Ulam theorem. States that any continuous function
from the surface of an n-sphere to n-dimensional Euclidean space must
send some pair of antipodal (exactly opposite) points to the same
value. The classic popular corollary (n=2): at any given moment, there
exist two antipodal points on Earth's surface with exactly the same
temperature and the same barometric pressure simultaneously, assuming
both fields vary continuously. The simplest case (n=1, points on a
circle such as the equator) follows from the intermediate value
theorem: define g(θ) = f(θ) − f(θ+π); since g(θ+π) = −g(θ), g must
cross zero somewhere, giving a matching antipodal pair. History: the
problem was posed/conjectured by Stanisław Ulam (reportedly at the
Scottish Café in Lwów); the first proof is due to Karol Borsuk, 1933
("Drei Sätze über die n-dimensionale euklidische Sphäre," Fundamenta
Mathematicae 20, 177–190). Some sources note a related statement
already appears in work of Lyusternik & Shnirelman (1930), though
accounts differ on exactly what was shown there vs. in Borsuk's 1933
paper.

**Not a repeat:** grepped every `**Topic:**` line across the repo's
full history (2026-09-10 through 2026-12-08, ~290+ prior posts) plus
searched for "Borsuk", "Ulam", "antipodal" — not previously covered.
Distinct from other previously covered topology/fixed-point posts
(none on this specific theorem found).

**Accuracy check:** verified via WebSearch cross-referencing Wikipedia's
"Borsuk–Ulam theorem" summary (via search snippets), MathWorld-style
survey sources, and a biographical note on Ulam, which agree on: the
theorem statement, the temperature/pressure popularization (noting it
assumes continuity of the fields, which is an idealization), Ulam's
authorship of the question, Borsuk's 1933 proof and publication
details, and the Lyusternik–Shnirelman 1930 priority note. Direct
WebFetch to en.wikipedia.org was blocked by this session's network
policy, so facts were cross-checked across multiple independent
WebSearch result snippets instead of a single primary-source page read.

**Assets:**
- `borsuk_ulam.png` (1200x675) — two-panel diagram. Left: Earth's
  equator as a heat-colored circle with a matching antipodal pair A, A'
  marked and connected by a dashed diameter. Right: a plot of
  g(θ) = temp(θ) − temp(θ+π) over the half-circle, showing it must
  cross zero (the intermediate-value-theorem argument for why the
  antipodal match is guaranteed).
- `borsuk_ulam.gif` (600x338, 12fps, ~6.2s, ~545KB) included — animates
  a point and its antipodal partner sweeping around the equator while
  the g(θ) curve traces out live, ending on the zero-crossing with an
  in-frame "MATCH FOUND" caption, so the GIF is self-explanatory
  without the surrounding post text.
