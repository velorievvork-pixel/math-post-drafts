# Morning post — 2026-12-15

**Topic:** The Stern–Brocot tree. An infinite binary tree, built entirely
from "mediants," that contains every positive rational number exactly once
— automatically in lowest terms, with no duplicates. Construction: start
with boundary fractions 0/1 and 1/0 ("infinity"); the mediant of any two
neighboring fractions a/b and c/d is simply (a+c)/(b+d) (add numerators,
add denominators — never cross-multiply). The root of the tree is the
mediant of 0/1 and 1/0, which is 1/1. Its left child is the mediant of
0/1 and 1/1 (= 1/2); its right child is the mediant of 1/1 and 1/0
(= 2/1); and so on recursively forever. Two remarkable facts: (1) the
mediant of two fractions always lies strictly between them, and (2) if
the two parent fractions are "Farey neighbors" (ad − bc = ±1, as every
pair generated this way turns out to be), the mediant is automatically
already in lowest terms — no simplification ever needed. The tree was
described independently by German mathematician Moritz Stern in 1858 and
by French clockmaker Achille Brocot in 1861, who used the same
construction practically, to design gear trains whose tooth-ratios
closely approximated a desired (often irrational) ratio using small
integers. A closely related structure, the Calkin–Wilf tree (Neil
Calkin & Herbert Wilf, 2000), rearranges the same fractions via a
bit-reversal permutation and connects them to Stern's own "diatomic
sequence" — leading some historians to argue it should be credited to
Stern and Eisenstein as well.

**Not a repeat:** Grepped every `**Topic:**` line across the repo's full
history (2026-09-10 through 2026-12-14, 187 prior posts) and specifically
for "Stern-Brocot", "Stern–Brocot", "Calkin-Wilf", "mediant", and "Farey"
— no matches found. Also cross-checked a shortlist of other candidate
topics (Collatz conjecture, Benford's Law, moving sofa problem, Gömböc,
Banach–Tarski, Ulam spiral, Buffon's needle, Basel problem, taxicab
number 1729, Goldbach conjecture, Mersenne primes, Sierpinski, Apollonian
gasket, Hilbert's Hotel, Four Color theorem, Simpson's paradox) against
the `**Topic:**` lines — all were already covered one or more times, which
is why this more niche but classic topic was chosen instead. Also
considered recent (Nov–Dec 2026) AI-assisted math news (a claimed Riemann
Hypothesis proof, a claimed abc conjecture proof, an invariant-subspace
counterexample) but those are contested/unverified as of this run (per
Quanta Magazine and other coverage), so a well-established classical
result was used instead to keep the post strictly accurate.

**Accuracy check:** Verified via WebSearch across independent sources
(Wikipedia's "Stern–Brocot tree" and "Calkin–Wilf tree" articles, and the
arXiv paper "An arborist's guide to the rationals" by Katherine Stange,
arXiv:1403.2928) that: Stern (1858) and Brocot (1861) independently
described the tree; Brocot was a clockmaker who applied it to gear-train
design; the mediant construction (a+c)/(b+d) from boundary fractions 0/1
and 1/0 generates the tree with 1/1 at the root; every mediant lies
strictly between its parents and is automatically in lowest terms for
Farey-neighbor parents; and the Calkin–Wilf tree (Calkin & Wilf, 2000) is
a bit-reversal permutation of the same tree, linked to Stern's diatomic
sequence. The worked example (mediant of 2/5 and 3/4 = 5/9, with
2/5 < 5/9 < 3/4) and the full tree down to depth 3 were independently
computed by script in this session (exact integer arithmetic via the
recursive mediant construction), not typed from memory, confirming the
labels shown in both images. Direct WebFetch to wikipedia.org was blocked
by this session's network policy, so facts were cross-checked across
multiple independent WebSearch result snippets instead of a single
primary-source page read.

**Assets:**
- `stern_brocot.png` (1200x675) — two-panel diagram. Left: the Stern–
  Brocot tree computed and rendered exactly (not hand-drawn) down to
  depth 3, each node labeled with its fraction, colored by depth, laid
  out left-to-right by true numeric value so the binary-search-tree
  property is visible. Right: the mediant rule stated algebraically, a
  worked numeric example (2/5, 3/4 → 5/9) with a number-line showing the
  mediant landing strictly between its parents, and brief history.
- `stern_brocot.gif` (600x338, 12fps, 30 frames, ~2.5s unique growth +
  hold, ~176KB) included — animates the tree growing one level at a
  time from the root (1/1) down through depth 4, with an in-frame title
  and a caption that updates per level (e.g. "Each child is a new
  mediant: 1/2 and 2/1 appear"), so the GIF is self-explanatory without
  the surrounding post text.
