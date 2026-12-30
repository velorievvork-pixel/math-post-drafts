# Evening post — 2026-12-30

**Topic:** The Euler brick and the (still unsolved) "perfect cuboid" problem.
An Euler brick is a rectangular box whose three edges and three face
diagonals are all integers. The smallest known example, found by Paul
Halcke in 1719, has edges 44, 117, 240 and face diagonals 125, 244, 267.
No "perfect cuboid" — an Euler brick whose body (space) diagonal is also
an integer — has ever been found, and no one has proven that none can
exist. Computer searches have ruled out small cases: if a perfect cuboid
exists, its odd edge must exceed 2.5×10^13 and its space diagonal must
exceed 9×10^15. Several informal/unrefereed preprints (math.GM category on
arXiv) have claimed proofs of non-existence over the years, but none has
been peer-reviewed or accepted by the mathematical community, so the
problem remains genuinely open as of today.

**Not a repeat:** Morning's post today (2026-12-30) covered the Game of
Hex / Hex Theorem — no overlap. Grepped every `**Topic:**` line across the
full repo history (2026-09-10 through today, 180+ prior posts): no match
for "Euler brick", "perfect cuboid", or "Halcke" anywhere. Pell's equation,
Pythagorean triples (via Garfield's proof), and Descartes' Circle Theorem
have appeared before but are unrelated to this specific box/diagonal
problem.

**Accuracy check:** Verified via WebSearch (Wikipedia "Euler brick",
MathWorld "Euler Brick", and several arXiv search results) that: Paul
Halcke found the smallest Euler brick (44, 117, 240 / 125, 244, 267) in
1719; the perfect cuboid problem is still open; current computer-search
bounds are odd edge > 2.5×10^13 and space diagonal > 9×10^15. Checked the
2022/2024 arXiv preprint "There is no Perfect Cuboid" (arXiv:2206.06160,
math.GM) specifically and confirmed it is an unrefereed preprint in the
non-peer-reviewed "General Mathematics" category with no journal
publication or community endorsement found — so the post explicitly notes
the problem is still open rather than claiming it's solved. Independently
verified the arithmetic: 44²+117²=125², 44²+240²=244², 117²+240²=267², and
√(44²+117²+240²) ≈ 270.60 (not an integer).

**Static image:** `euler_brick.png` (1200×675, dark theme) — left panel: a
3D wireframe box with edges labeled 44/117/240, the three face diagonals
drawn as colored dashed lines labeled 125/244/267, and the (non-integer)
space diagonal shown as a dotted white line with its ≈270.60 value noted;
right panel: text explaining the Euler brick / perfect cuboid problem and
its open status.

**GIF included:** Yes — `euler_brick.gif` (600×338, 12fps, 60 frames,
~5s, ~543KB). Rotates the same wireframe box while sequentially tracing
and labeling each of the 3 integer face diagonals (125, 244, 267), then
reveals the non-integer space diagonal (≈270.60) with a closing caption
noting the perfect cuboid remains unknown.

**Sources:** Wikipedia "Euler brick"; MathWorld "Euler Brick"
(mathworld.wolfram.com/EulerBrick.html); arXiv:2206.06160 "There is no
Perfect Cuboid" (checked for peer-review status, not cited as a solved
result).
