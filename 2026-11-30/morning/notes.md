# Morning post — 2026-11-30

**Topic:** Prince Rupert's Cube. A hole can be cut through a cube large
enough for a *second, slightly larger* cube (about 6% bigger) to slide
straight through the first, leaving both solids intact — a question
originally posed as a wager by Prince Rupert of the Rhine in the 17th
century. John Wallis gave an affirmative construction in 1693 (drilling
along the cube's space diagonal), though it wasn't optimal. The best
possible ratio, side 3√2/4 ≈ 1.0607 (the "Prince Rupert's cube
constant"), was found by Dutch mathematician Pieter Nieuwland; he died
in 1794 and his solution was published posthumously in 1816 by his
mentor Jan Hendrik van Swinden. This property (having a hole big enough
for a same- or larger-size copy to pass through) is called the "Rupert
property," and all five Platonic solids are now proven to have it
(tetrahedron/octahedron by Scriba, 1968; dodecahedron/icosahedron by
Jerrard et al., 2007). Fresh/recent angle: in August 2025, Jakob
Steininger and Sergey Yurkevich constructed the "Noperthedron" (a
90-vertex convex polyhedron) and proved — via a computational argument —
that it does NOT have the Rupert property, disproving a 2017 conjecture
that every convex polyhedron does. It's the first shape ever proven to
lack this property.

**Not a repeat:** Grepped every `**Topic:**` line across the full repo
history (2026-09-10 through 2026-11-29, ~95 prior posts). Nothing on
Prince Rupert's cube, the Rupert property, or the Noperthedron has been
covered before. Unrelated to prior solid-geometry posts (Platonic
solids weren't a topic on their own; Kepler's conjecture/sphere packing,
Euler's polyhedron formula, the Gömböc, and Dandelin spheres are all
distinct phenomena).

**Accuracy check:** Verified via WebSearch across Wikipedia's "Prince
Rupert's cube" / "Rupert property" articles, the arXiv paper "A convex
polyhedron without Rupert's property" (Steininger & Yurkevich,
arXiv:2508.18475, Aug 2025, rev. Jan 2026), MathWorld's "Noperthedron"
entry, Quanta Magazine's Oct 24, 2025 article "First Shape Found That
Can't Pass Through Itself," and Pieter Nieuwland's Wikipedia biography.
All sources agree on: the Wallis 1693 construction, the 3√2/4 ≈ 1.0607
optimal ratio from Nieuwland (published 1816 after his 1794 death), all
five Platonic solids having the Rupert property, and the 2025
Noperthedron as the first known counterexample among convex polyhedra.
(Direct WebFetch to quantamagazine.org, en.wikipedia.org, and arxiv.org
was blocked by this session's network policy — facts relied on
WebSearch result snippets instead, cross-checked across multiple
independent sources.)

**Image:** `rupert_cube.png` — a static diagram showing a unit cube's
hexagonal shadow (projected along its space diagonal) with a square
larger than the cube's own face inscribed inside it, illustrating the
core insight of why a larger cube can pass through. The diagram's own
inscribed square (~1.035, centered/axis-free numerical search) is
smaller than the true optimal Nieuwland ratio (1.0607, which requires a
different, non-space-diagonal projection) — captions are worded so the
diagram illustrates the *concept* without overclaiming it reproduces
the exact optimal construction.

**GIF:** `rupert_cube.gif` (600x338, 12fps, ~8s, ~565KB) — a rotating
wireframe cube (blue) with a larger, offset wireframe cube (pink,
dashed) animated sliding through it, captioned in-frame.
