# Morning post — 2026-12-13

**Topic:** The "Hat" aperiodic monotile (the "einstein problem"). For decades
mathematicians sought a single shape ("monotile") that tiles the infinite
plane completely yet *never* repeats periodically under any translation —
the "einstein problem" (German "ein stein" = "one stone," a pun, unrelated
to the physicist). Robert Berger's original 1966 aperiodic set needed
20,426 Wang tiles; Raphael Robinson got this down to 6 in 1971; Roger
Penrose famously found a 2-tile set in 1974. Whether a single tile could
ever force aperiodicity alone was open for ~50 years. In November 2022, UK
hobbyist David Smith discovered a 13-edged polykite shape — the "hat" —
while experimenting in a tiling program. With Craig Kaplan, Joseph Samuel
Myers, and Chaim Goodman-Strauss, he gave a computer-assisted proof
(preprint March 2023, arXiv:2303.10798; peer-reviewed in Combinatorial
Theory, June 2024) that the hat forces only hierarchical, non-repeating
tilings — the first true "einstein." The hat is built from 8 copies of a
single kite shape (a quadrilateral from the standard 12-kite dissection of
a regular hexagon), giving a 13-edge outline with edges in ratio 1 : √3 : 2.
The same team soon found the "spectre" tile, which is aperiodic using
rotations alone (no mirror images needed), closing the problem completely.

**Not a repeat:** Grepped every `**Topic:**` line across the entire repo
history (2026-09-10 through 2026-12-12, 300+ prior posts) and searched for
"hat", "einstein", "monotile", "Penrose tiling", "aperiodic" — none found.
Distinct from previously covered combinatorics/geometry posts (Borsuk-Ulam,
Nim, TREE(3)/Kruskal's theorem, Ramsey numbers, E8/sphere packing, Prince
Rupert's Cube, Conway's Game of Life) — none of which cover tiling theory.

**Accuracy check:** Verified via WebSearch across multiple independent
sources (Wikipedia's "Einstein problem," the arXiv preprint 2303.10798,
University of Waterloo's project announcement, and the Bielefeld tilings
encyclopedia page for the hat substitution system), which agree on: David
Smith's November 2022 discovery, the March 2023 preprint and June 2024
Combinatorial Theory publication, the author list, the hat's construction
from 8 kites (13-edge outline, edge lengths in ratio 1:√3:2 — confirmed
independently by computing the shape's own edge lengths below), and the
follow-up chiral "spectre" tile. Historical tile-count figures (Berger
20,426 in 1966, Robinson 6 in 1971, Penrose 2 in 1974) were cross-checked
against Wikipedia's "Aperiodic set of prototiles" article and are the
commonly cited standard figures (sources note some variance in Berger's
own later reductions, e.g. to 104, but 20,426 is the standard figure for
his original 1966 set). Direct WebFetch to wikipedia.org and
cs.uwaterloo.ca was blocked by this session's network policy, but WebFetch
to raw.githubusercontent.com succeeded: the exact hat-tile geometry
(construction from 3 hexagons' centers/vertices/apothem-midpoints into 13
vertices) was taken from the open-source `vmagnin/hat_polykite` Fortran
implementation (GPLv3), which itself implements the construction from the
original paper. This construction was independently verified by script in
this session: it reproduces a regular hexagon exactly (all 6 circumradii
and side lengths equal to 1.000000), and the resulting 13-vertex hat
polygon has edge lengths of exactly 0.5, 0.866=√3/2, and 1.0 (i.e. 1, √3,
2 once doubled) in the expected alternating pattern — matching the
"edge lengths 1, 2, √3" description independently found via WebSearch
(tilings.math.uni-bielefeld.de), and the rendered silhouette visually
matches the well-known "hat"/shirt-like outline from press coverage.

**Assets:**
- `hat_tile.png` (1200x675) — two-panel diagram. Left: the actual hat
  polygon, computed from first principles via the hexagon/kite
  construction above (not freehand-drawn), filled solid, with the
  underlying triangular/hexagonal construction grid shown faintly behind
  it. Right: a log-scale bar chart of the smallest known aperiodic
  prototile-set size by year (1966 Berger 20,426 → 1971 Robinson 6 → 1974
  Penrose 2 → 2023 Hat 1), with the final bar highlighted.
- `hat_history.gif` (600x338, 12fps, ~7.1s, ~36KB) included — animates the
  same bar chart revealing one historical milestone at a time (1966 →
  1971 → 1974 → 2023), then transitions into the hat polygon itself being
  traced and filled in, ending on the caption "Solved, 2023: the Hat", so
  the GIF is self-explanatory without the surrounding post text.
