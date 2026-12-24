# Morning post — 2026-12-24

**Topic:** The Boolean Pythagorean Triples problem. Can the positive
integers be 2-colored (e.g. red/blue) so that no Pythagorean triple
(a, b, c with a² + b² = c²) has all three members the same color? Ron
Graham posed this question (building on earlier Ramsey-theory work) and
in the 1980s offered a $100 prize for its resolution. In May 2016,
Marijn Heule, Oliver Kullmann, and Victor Marek answered it with a
massive SAT-solver computation (Cube-and-Conquer method, ~800 cores,
about 2 days): every set {1, ..., 7824} CAN be 2-colored with no
monochromatic Pythagorean triple, but {1, ..., 7825} CANNOT — every
possible 2-coloring of the numbers up to 7825 contains at least one
monochromatic triple. The resulting proof certificate (in DRAT format)
was approximately 200 terabytes, at the time the largest mathematical
proof ever produced (a compressed 68 GB certificate was released so
others could verify/reconstruct it). Graham subsequently paid Heule the
$100.

**Not a repeat:** grepped every `**Topic:**` line across the repo's full
history (2026-09-10 through 2026-12-23, 202 prior posts) for "Pythagorean
triples", "Boolean Pythagorean", "Heule", "SAT solver" — no match. A
different, unrelated post used "Garfield's proof of the Pythagorean
theorem" (a geometric dissection proof of a² + b² = c² itself), which is
a distinct topic from this 2-coloring/Ramsey-theory problem about
Pythagorean *triples*. Also distinct from previously-used Ramsey-theory
posts (Ramsey's Theorem/R(3,3), the Happy Ending problem, Schur-adjacent
discrepancy topics were not used), the Collatz conjecture, and other
SAT/computer-proof topics (Four Color Theorem, Kepler's Conjecture, the
Busy Beaver function) — none overlap with this specific result.

**Accuracy check:** Verified via WebSearch (direct WebFetch access to
some sources was unavailable in this sandbox's network policy, so facts
were cross-checked across independent WebSearch result snippets) against
the original arXiv paper (arXiv:1605.00723, "Solving and Verifying the
Boolean Pythagorean Triples Problem via Cube-and-Conquer"), the UT
Austin news article on the result, Wikipedia's "Boolean Pythagorean
triples problem" article, and Marijn Heule's own public-facing project
page (cs.utexas.edu/~marijn/ptn) that: the problem was first posed in
the 1980s with a $100 prize from Ron Graham; the 2016 proof (Heule,
Kullmann, Marek) found a valid coloring up to 7824 and showed 7825 is
impossible; the computation ran on a cluster of ~800 cores over about 2
days using the Cube-and-Conquer SAT method; the resulting DRAT proof was
nearly 200 terabytes (with a 68 GB compressed certificate released); and
Graham paid out the $100 prize to Heule afterward. The small-scale
illustration in this post's images (a valid 2-coloring of 1..100 with
zero monochromatic Pythagorean triples among the 52 triples with c ≤ 100)
was independently found and exhaustively verified in this session with a
plain Python local-search script (not asserted from memory, and NOT a
claim about the actual 7824-scale SAT-solver certificate, which is far
too large to reproduce here) — the post's images make clear this is a
small illustrative example, not the record-scale proof itself.

**Assets:**
- `boolean_pythagorean.png` (1200×675) — two-panel diagram. Left: a
  10×10 grid of the integers 1–100 colored red/blue per the
  session-verified valid coloring, with a few example triples
  (3²+4²=5², 6²+8²=10², 9²+40²=41²) connected by lines to show they
  always split across both colors. Right: the problem statement, the
  7824-vs-7825 result, the $100 Graham prize story, and the ~200
  terabyte proof-size callout.
- `boolean_pythagorean.gif` (600×338, 12fps, 47 frames, ~366KB)
  included — animates the 1–100 grid filling in with the verified
  coloring, then reveals six example triples one at a time (each
  shown split red/blue, never monochromatic), ending on a held caption
  stating that at 7,825 no coloring works, proved by a 2016 SAT solver
  with a 200 TB proof.

Sources checked: arXiv:1605.00723 (Heule, Kullmann, Marek, "Solving and
Verifying the Boolean Pythagorean Triples Problem via Cube-and-Conquer");
UT Austin CS news, "Marijn Heule Uses Texas Advanced Computing Center's
Stampede Supercomputer to Solve 200-Terabyte Math Problem"
(cs.utexas.edu/news/2016); Wikipedia, "Boolean Pythagorean triples
problem"; Marijn Heule's public project page (cs.utexas.edu/~marijn/ptn).
