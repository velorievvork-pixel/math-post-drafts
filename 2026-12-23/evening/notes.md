# Evening post — 2026-12-23

**Topic:** The Thue–Morse sequence. Defined by starting with 0 and
repeatedly appending the Boolean complement of what's come so far:
0 → 01 → 0110 → 01101001 → 0110100110010110 → ... Equivalently,
term t(n) is the parity of the number of 1-bits in the binary
representation of n. The sequence is "cube-free": it never contains
three consecutive repeated blocks (no pattern XXX). It was discovered
by Eugène Prouhet (1851, implicitly), then rediscovered independently
by Axel Thue (1906) and Marston Morse (1921).

**Not a repeat:** checked every `**Topic:**` line across the repo's
full history (2026-09-10 through 2026-12-23 morning, 300+ prior posts,
via grep over all notes.md files) plus the extensive "candidates
considered but not used" lists embedded in many posts. The Thue–Morse
sequence itself returned zero hits as an actual post topic. Ruled out
many adjacent/already-covered topics first: Benford's Law, Collatz
conjecture, Birthday Paradox, Monty Hall, Gabriel's Horn, Ulam spiral,
Ramsey numbers, Moving Sofa problem, sphere packing/Kepler conjecture,
Gömböc, Four Color Theorem, Banach–Tarski, Basel problem, Hilbert's
Hotel, Simpson's paradox, Coin Rotation Paradox, Platonic solids,
Dragon curve, Efron's dice, Hairy Ball theorem, Klein bottle, Penrose
tiling, Sierpinski carpet, Apollonian gasket, Zeckendorf's theorem,
perfect numbers, Look-and-Say sequence, logistic map/Feigenbaum,
twin primes, Mersenne primes, Happy Ending problem, Dehn invariant/
Hilbert's Third Problem, Catenary curve, Fermat's Last Theorem — all
already used. Also distinct from this morning's Josephus Problem post
(binary-rotation elimination puzzle; unrelated construction).

**Accuracy check:** Verified via WebSearch (direct WebFetch to
en.wikipedia.org is blocked by this sandbox's network policy, so facts
were cross-checked across independent search-result summaries of
Wikipedia's "Thue–Morse sequence" article and academic sources) that:
(1) the sequence is built by the doubling-complement rule described
above, with the parity-of-binary-digit-sum equivalent formulation;
(2) it was introduced by Thue in 1906, rediscovered by Morse in 1921,
and is implicit in an 1851 paper by Prouhet; (3) a 2017 IZA working
paper by Cohen-Zada, Krumer & Shapir ("Pace Yourself..." / tiebreak
fairness study) examined roughly 2,600 professional tennis tiebreaks
(1,701 men's + 920 women's, 2012–2015) and found that under the
ABBA-repeating serve order used in real tiebreaks, serving first gives
no statistically significant edge. Independently recomputed the first
8 terms of the sequence in this session via the binary-digit-sum-parity
formula: 0,1,1,0,1,0,0,1 (= A,B,B,A,B,A,A,B), confirming the first four
terms are exactly the ABBA block tiebreaks use. Note a subtlety made
explicit in the post: real tiebreaks simply repeat the fixed ABBA block
forever, which is NOT identical to the true infinite Thue–Morse
sequence (whose next block is the complement BAAB, not a repeat of
ABBA) — the post's right panel states this distinction explicitly so
as not to overclaim. The "table tennis uses this too" idea was checked
and found NOT supported (a different arXiv source on service rules
says table tennis uses plain alternation, not Thue–Morse/ABBA), so it
was left out of the post entirely.

**Assets:**
- `thue_morse.png` (1200×675) — two-panel diagram. Left: the
  doubling-complement construction shown as six growing black/white
  bars (n=1,2,4,8,16,32). Right: the first 8 terms colored as tennis
  serve letters (A/B), with the real tiebreak application, the 2017
  study's finding, and an explicit note on how the real repeating-ABBA
  tiebreak differs from the true (non-repeating) infinite sequence.
- `thue_morse.gif` (600×338, 12fps, ~8.7s runtime, 106 source frames
  merged by the GIF encoder to 121KB) included — animates the
  sequence growing step by step (0 → 01 → 0110 → ... → 32 terms) with
  a live caption per step, ending on a held frame calling out the
  ABBA/tennis connection.

Sources checked: Wikipedia "Thue–Morse sequence" (via WebSearch
snippets); Cohen-Zada, D., Krumer, A., & Shapir, O. (2017), IZA
Discussion Paper No. 10878, on tiebreak serve-order fairness
(iza.org/publications/dp/10878); an arXiv paper on service rules in
racket sports (service order comparison across tennis/table tennis,
arxiv.org/pdf/1808.06922).
