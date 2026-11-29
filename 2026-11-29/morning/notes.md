# 2026-11-29 — morning

**Topic:** The "hat" aperiodic monotile (the "einstein problem"). In November 2022,
retired print technician and hobbyist David Smith (Yorkshire, UK) discovered a
13-sided polykite shape, built from 8 kites (angles 90°/120°/90°/60°, edge
ratio 1:√3) joined edge-to-edge. Working with Joseph Myers, Craig Kaplan, and
Chaim Goodman-Strauss, they proved ("An aperiodic monotile," arXiv:2303.10798)
that this single shape tiles the plane only aperiodically — never in a
repeating pattern — solving the decades-old "einstein problem" (ein Stein =
"one stone"). A related chiral shape, the "spectre," followed soon after,
tiling without needing mirror-image copies.

Verified via web search against Scientific American, Wikipedia's "Einstein
problem" article, University of Waterloo news coverage, and the arXiv paper.

**Image:** Custom diagram, not a copy of the published figure. I derived the
exact kite geometry (a regular hexagon divides into 6 congruent kites with
angles 90°/120°/90°/60°, edge ratio 1:√3) and then computationally searched
(via shapely, checking for simple/non-self-intersecting, hole-free unions)
for a connected, non-convex arrangement of 8 such kites spanning 3 hexagon
cells — faithfully illustrating the "8 kites joined edge-to-edge" construction
principle described in the sources above, rendered over a faint hexagonal
grid for context.

**GIF included:** yes — the 8 kites assemble one at a time into the final
tile outline, ~5.8s, 12fps, 600x338.
