# Evening post — 2026-12-28

**Topic:** Rep-tiles — shapes that can be dissected into smaller copies of
themselves. The term was coined by recreational mathematician Solomon W.
Golomb (as a pun on "reptiles") and popularized by Martin Gardner in his
"Mathematical Games" column in Scientific American, May 1963. The classic
example is the L-tromino (a right-angle shape made of 3 unit squares): it is
"rep-4" — a copy of the L-tromino scaled up by a factor of 2 can be
partitioned exactly into 4 unit-size L-trominoes. The image/GIF illustrate
this with an explicit pinwheel-style dissection (verified directly: the
doubled L-tromino's 12-cell footprint splits into 4 non-overlapping,
3-cell L-shaped pieces covering it exactly).

The rarer fact highlighted in the text: the "Sphinx" — a pentagon formed by
gluing together 6 equilateral triangles (a hexiamond) — is the only known
pentagonal rep-tile whose sub-copies are all equal in size (it's rep-4 and
rep-9, and more generally splits into any n² smaller sphinxes). Most other
known rep-tiles are triangles, quadrilaterals, or hexagons, making the
Sphinx notable as a rare pentagon example.

**Not a repeat:** checked topic lines across the whole repo history
(2026-09-10 through 2026-12-28 morning). "Rep-tile"/"rep-tiles" as a
dedicated topic has not been used before (distinct from previously covered
adjacent dissection/tiling topics: Penrose tiling, Squaring the Square,
Voronoi diagrams, the aperiodic "Hat" monotile, Sierpiński triangle/Pascal's
triangle). The L-tromino and Sphinx hexiamond specifically have not
appeared in any prior post.

**Accuracy check:** Verified via WebSearch (Wikipedia's "Rep-tile" and
"Sphinx tiling" articles, and an arXiv paper on sphinx tilings,
arxiv.org/abs/2304.14388) that: the term was coined by Golomb and
popularized by Gardner in 1963; the sphinx hexiamond is rep-4 and rep-9 and
is one of the few known pentagonal rep-tiles, the only one with equal-size
sub-copies; the sphinx is chiral/asymmetric (dissections can require
mirror-image copies). The specific L-tromino pinwheel dissection into 4
pieces shown in the graphics was independently verified by direct
construction (explicit cell-by-cell check that all 12 unit cells of the
doubled L-tromino are covered exactly once by 4 congruent L-shaped
trominoes), not just cited from a source.

**Static image:** `reptile_l_tromino.png` (1200×675) — left panel shows the
doubled L-tromino colored by its 4 constituent unit L-trominoes (pinwheel
dissection), with a small inset of the single unit tromino and a "×4
(half-size)" label; right panel has the rep-tile definition, the
Golomb/Gardner attribution, and the Sphinx hexiamond fact.

**GIF included:** Yes — `reptile_l_tromino.gif` (600×338, 12fps, 6 frames
after Pillow's duration-preserving dedup, ~26KB, ~3.3s total). Animates the
4 unit L-trominoes being revealed one at a time (grey → colored) inside the
doubled L-tromino outline, with a title ("REP-TILE") and changing caption
text, ending on "4 copies → 1 bigger L-tromino (rep-4)" plus a sub-caption
mentioning the Sphinx hexiamond does the same trick.
