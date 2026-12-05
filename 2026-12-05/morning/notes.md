# Morning post — 2026-12-05

**Topic:** The Lonely Runner Conjecture. Posed by Jörg Wills in 1967
(independently reformulated by T. W. Cusick around 1973–74 as a "view
obstruction" problem; the "lonely runner" name was coined by Luis
Goddyn in 1998). Setup: n+1 runners start together on a circular track
of unit length and run forever at distinct constant speeds (equivalent
to one stationary runner plus n others with distinct nonzero speeds).
The conjecture claims that every runner is eventually "lonely": there
is some time at which all the other runners are at least 1/n of the
track's length away from it. It is trivial for small cases, was proved
for n=4 in 1972, and for n=7 (i.e. 7 "other" runners) in 2007–2008 by
Javier Barajas and Oriol Serra. It then stood at n=7 for well over a
decade. In a burst of activity in Sept–Dec 2025, Rosenfeld proved the
n=8 case, and the n=9 and n=10 cases followed shortly after
(Trakulthongchai / Rosenfeld); a 2026 preprint by Sungkawichai &
Trakulthongchai gives a computer-assisted proof reaching n=11–13. The
general conjecture (all n) remains open.

**Not a repeat:** grepped every `**Topic:**` line across the repo's
full history (2026-09-10 through 2026-12-04, ~165+ prior posts) — the
Lonely Runner Conjecture has not been covered before. Distinct from
other previously-covered open-problem posts (Kakeya, Collatz, P vs NP,
Riemann Hypothesis, Goldbach, twin primes/bounded gaps, Mizohata–
Takeuchi, sphere packing, etc.).

**Accuracy check:** verified via WebSearch across multiple independent
sources — MathWorld's "Lonely Runner Conjecture" page, Wikipedia
summary (via search snippets; direct WebFetch to en.wikipedia.org and
quantamagazine.org was blocked by this session's network policy),
arXiv abstracts/papers (Barajas & Serra "The lonely runner with seven
runners" 0710.4495; Rosenfeld 2509.14111; Trakulthongchai 2511.22427;
Sungkawichai & Trakulthongchai 2604.23906; the 2512.01912 "nine
runners" paper), and a Quanta Magazine article referenced via search
("New Strides Made on Deceptively Simple Lonely Runner Problem," March
2026). Cross-checked the 1967 Wills origin date, the 1998 Goddyn
naming, the 2007/2008 seven-runner proof, and the recent 8/9/10/
11-13 runner progress across at least three independent sources each.
Some very recent/largest-n claims are still unreviewed preprints,
which the post and image note explicitly ("recent arXiv preprints").

**Assets:**
- `lonely_runner_conjecture.png` (1200x675) — two panels. Left: a
  circular track with 7 runners (one stationary, 6 moving at distinct
  integer speeds) at a snapshot time where the stationary runner is
  "lonely" (all others ≥ 1/7 of the track away), with the lonely zone
  shaded. Right: a step chart of the historical record (largest n
  proven) by year, from 4 (1972) to 7 (2008) to the 2025–2026 burst
  reaching 13.
- `lonely_runner_conjecture.gif` (600x338, 12fps, ~7s, ~611KB)
  included — animates the same 7-runner track as runners move around
  it in real time, with a live readout of the minimum gap to the
  stationary runner that turns green and reads "LONELY!" whenever the
  gap crosses the 1/7 threshold, making the concept self-explanatory
  without the surrounding post text.
