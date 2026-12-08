# Evening post — 2026-12-08

**Topic:** The E8 lattice and Maryna Viazovska's 2016 sphere-packing proof.
The E8 lattice is a highly symmetric arrangement of points in 8-dimensional
space, built from its 240 "root" vectors (all vectors of the form
(±1,±1,0,0,0,0,0,0) in any two coordinates, plus all vectors (±1/2)^8 with
an even number of minus signs). In 2016, Ukrainian mathematician Maryna
Viazovska proved that the sphere packing built from this lattice is the
*densest possible* packing of non-overlapping equal spheres in 8 dimensions
(density π⁴/384 ≈ 25.37%), using an entirely new technique built on modular
forms and Fourier-analytic "magic functions" rather than classical geometric
methods. Shortly after, she and collaborators (Cohn, Kumar, Miller,
Radchenko) used the same method to settle the analogous problem in 24
dimensions for the Leech lattice. She was awarded the 2022 Fields Medal for
this work — only the second woman to receive it.

**Not a repeat:** Grepped every `**Topic:**` line across the entire repo
history (2026-09-10 through 2026-12-08 morning, ~290 prior posts). Checked
specifically for the E8 lattice, Viazovska, sphere packing in dimensions
other than 3, modular forms, and the Leech lattice — none found. Distinct
from prior, unrelated posts: Kepler's Conjecture (3D sphere packing, Thomas
Hales 1998/2005), the Kissing Number Problem (a different question: how
many spheres can simultaneously touch one sphere, in 3D), and the
Noperthedron/Prince Rupert's Cube post from 2026-11-30 (unrelated
"Rupert property" of polyhedra passing through themselves, not packing
density). The 2026-12-08 morning post covered the 2023 Ramsey number
breakthrough (Campos–Griffiths–Morris–Sahasrabudhe) — a completely
different area of combinatorics.

**Accuracy check:** Verified via WebSearch across multiple independent
sources: the original arXiv preprint "The sphere packing problem in
dimension 8" (Viazovska, arXiv:1603.04246, 2016); Henry Cohn's expository
article "The work of Maryna Viazovska" (arXiv:2207.06913); the IMU's
official 2022 Fields Medal citation for Viazovska (mathunion.org); and the
Max Planck Institute for Mathematics (Bonn) announcement. All sources agree
on: the 2016 date, the π⁴/384 density value, the 240-root/240-kissing-number
structure, the modular-forms method, the follow-up 24D Leech lattice result
with Cohn/Kumar/Miller/Radchenko, and the 2022 Fields Medal. (Direct
WebFetch to quantamagazine.org and arxiv.org was blocked by this session's
network policy; facts were cross-checked across multiple independent
WebSearch result snippets instead of a single primary-source page read.)
The E8 root system construction (240 roots: 112 of type (±1,±1,0^6) plus
128 of type (±1/2)^8 with even sign count) and its Coxeter-plane projection
structure (8 concentric rings of 30 points, matching Coxeter number h=30
and the 8 exponents 1,7,11,13,17,19,23,29 of E8) are standard textbook Lie
theory facts, verified computationally in this session (built the roots and
Bourbaki simple-root system, computed the Coxeter element as a product of
reflections, confirmed its eigenvalues land on e^(2πi·m/30) for the known
exponents, and projected onto the eigenvector for m=1 — the resulting 240
points split into exactly 8 rings of 30, as expected).

**Assets:**
- `e8_sphere_packing.png` (1200x675) — two-panel static image. Left: the
  actual 240 shortest vectors of the E8 lattice, computed from first
  principles and projected onto the lattice's Coxeter plane, forming the
  classic 8-ring "flower" pattern. Right: a bar chart of the best proven
  sphere-packing density by dimension (1D trivial, 2D hexagonal 1940/42,
  3D Kepler 1998/2005, 8D E8 2016, 24D Leech 2016/17), with the 8D bar
  highlighted, plus a short caption on Viazovska's method and Fields Medal.
- `e8_lattice.gif` (600x338, 12fps, 6s, ~1.23MB) — the same 240-point E8
  Coxeter-plane projection, rigidly rotating (a legitimate operation: the
  Coxeter plane is invariant under rotation, so every rotated frame is an
  equally valid snapshot of the same 2D shadow), with in-frame captions
  cycling through: "240 shortest vectors, projected to 2D" → "Densest
  possible sphere packing in 8 dimensions" → "Proved by Maryna Viazovska,
  2016" → "She won the 2022 Fields Medal for it" — so the GIF is
  self-explanatory without the surrounding post text.
