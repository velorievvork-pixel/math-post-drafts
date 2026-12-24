# Evening post — 2026-12-24

**Topic:** The Erdős Discrepancy Problem. For any infinite sequence of
+1s and -1s, f(1), f(2), f(3), ..., and any step size d, look at the
arithmetic-progression subsequence f(d), f(2d), f(3d), ... and its
partial sums. Erdős conjectured in the 1930s that for ANY such ±1
sequence and ANY fixed bound C, some choice of d and n makes the
partial sum of the first n terms of that progression exceed C in
absolute value — no pattern can keep every progression's partial sum
bounded forever. Erdős offered a $500 prize for a proof. The 2010
Polymath5 project (a crowdsourced online collaboration, suggested by
Tim Gowers) settled the easier case C ≤ 1 but the general conjecture
resisted for decades. In September 2015, Terence Tao solved it
completely in his paper "The Erdős discrepancy problem" (arXiv
1509.05363): his key new ingredient was proving a needed special case
of the Elliott conjecture (about correlations/non-correlation of
multiplicative functions with periodic functions), which he then
combined with a Fourier-analytic reduction developed during Polymath5
and an extension of a Polymath5 argument. Discrepancy is proven to be
unbounded (infinite) for every ±1 sequence. Tao has noted that, by
Erdős tradition, prize checks from Erdős were typically framed rather
than cashed.

**Not a repeat:** grepped every `**Topic:**` line across the repo's
full history (2026-09-10 through 2026-12-24 morning, 313+ prior posts)
for "Erdős discrepancy", "discrepancy problem", "Polymath5",
"Elliott conjecture" — no match. The Boolean Pythagorean Triples
problem (this morning's post) is a related but entirely distinct
Ramsey/SAT-solver result about coloring integers to avoid monochromatic
Pythagorean triples, not about ±1 sequences and arithmetic-progression
partial sums. Other Erdős-named topics previously covered (the Happy
Ending problem / Erdős–Szekeres, the Erdős–Straus-adjacent sum-of-cubes
post, Sylvester–Gallai) are unrelated conjectures. No prior post covers
discrepancy theory, Polymath5, or Tao's 2015 result.

**Accuracy check:** Verified via WebSearch against multiple independent
sources: the original arXiv paper (arXiv:1509.05363, "The Erdős
discrepancy problem," Tao, first posted Sept 17 2015, published in
Discrete Analysis); the AMS Bulletin article "Tao's resolution of the
Erdős discrepancy problem" by Kannan Soundararajan; an AMS "Blog on Math
Blogs" post, "That Time Terence Tao Won $500 From Paul Erdős"; and
Scientific American's coverage of the result. Confirmed: (1) Tao proved
the discrepancy is unbounded/infinite for every ±1 sequence, answering
Erdős's 1930s conjecture; (2) Erdős's prize for this problem was $500;
(3) the Polymath5 project (2010, prompted by Tim Gowers) made partial
progress, resolving the C ≤ 1 case via a Fourier-analytic reduction that
Tao's proof builds on; (4) Tao's proof's key new component was
establishing a logarithmically-averaged special case of the Elliott
conjecture on multiplicative function correlations; (5) the paper
appeared on arXiv in September 2015; (6) Tao's remark about Erdős prize
checks traditionally being framed rather than cashed.

**Assets:**
- `erdos_discrepancy.png` (1200x675) — two-panel diagram. Left: a
  72-cell strip of a simple illustrative period-4 ±1 pattern (NOT
  claimed to be any special/extremal sequence — just a toy example for
  illustration) with every 4th cell outlined in yellow, below it a
  partial-sum chart showing four arithmetic-progression subsequences
  (d=1,2,3,4) over n=1..48, with d=4's partial sum (which is constant
  +1 by this pattern's construction) growing in a straight line past
  dashed guide lines at C=5,10,15 while the others oscillate near zero.
  Right: text explaining the problem statement, the $500 Erdős prize,
  Polymath5, and Tao's 2015 proof via the Elliott conjecture.
- `erdos_discrepancy.gif` (600x338, 12fps, 46 frames, ~245KB) included
  — animates the same d=1,2,3,4 partial-sum curves growing from n=1 to
  n=50, then holds on a caption revealing that the d=4 line escapes
  every bound C while Tao's 2015 theorem guarantees this always happens
  for every possible ±1 sequence, not just this illustrative one.

Sources checked: arXiv:1509.05363 (Tao, "The Erdős discrepancy
problem"); AMS Bulletin, Soundararajan, "Tao's resolution of the Erdős
discrepancy problem" (2018); AMS Blog on Math Blogs, "That Time Terence
Tao Won $500 From Paul Erdős" (2015); Scientific American, "Math Whiz
Solves a Master's Riddle."
