# Evening post — 2026-12-04

**Topic:** Bounded gaps between primes, and the 2013 Yitang Zhang
breakthrough toward the Twin Prime Conjecture. In May 2013, Yitang
Zhang — at the time an obscure lecturer at the University of New
Hampshire who had spent years after his PhD working odd jobs
(including for a Subway restaurant chain) with almost no publication
record — proved that there exist infinitely many pairs of primes whose
gap is bounded by a fixed number, N = 70,000,000 (published in Annals
of Mathematics, 2014, vol. 179, pp. 1121–1174). This was a landmark
partial step toward the still-unproven Twin Prime Conjecture (which
asserts infinitely many prime pairs with gap exactly 2). Zhang's result
triggered a rapid open collaborative effort: the Polymath8 project
(led in part by Terence Tao) cut the bound to 4,680 within weeks. Later
in 2013, James Maynard and (independently) Terence Tao found a
different, simpler sieve method reaching a bound of 600. Combining
Zhang's and Maynard-Tao's techniques, the Polymath8b project then
reached the current unconditional record bound of 246 (i.e., infinitely
many prime pairs differ by at most 246) by 2014.

**Not a repeat:** grepped every `**Topic:**` line across the repo's
full history (2026-09-10 through 2026-12-04 morning, ~155 prior posts).
Confirmed no prior post covered Zhang's proof, bounded gaps between
primes, the twin prime conjecture, or the Polymath8/Maynard-Tao story
(distinct from previously covered: Fermat's Last Theorem, Goldbach,
taxicab numbers, Ulam spiral, Benford's Law, Collatz, P vs NP, etc.).

**Accuracy check:** verified via WebSearch, cross-checking Ben Green's
lecture notes, the Polymath8 retrospective paper (arXiv:1409.8361),
and Granville's "Primes in intervals of bounded length" survey
(arXiv:1410.8400 / Bull. AMS) for the bound sequence
70,000,000 -> 4,680 -> 600 -> 246, plus multiple profiles (Quanta,
Nautilus, UNH news, IAS, Wikipedia) corroborating Zhang's Subway/odd
jobs background and UNH lecturer position prior to 2013.

**Assets:** static PNG (`bounded_prime_gaps.png`, 1200x675) — a log
scale bar chart of the four historic bounds (Zhang 70,000,000 ->
Polymath8 4,680 -> Maynard-Tao 600 -> Polymath8b 246) with a dashed
reference line at gap = 2 (the twin prime target). Animated GIF
(`bounded_prime_gaps.gif`, 600x338, 12fps, ~5s, ~327KB) included — bars
shrink in sequence from 70,000,000 down to 246 with an in-frame caption
narrating each step of the collapse, ending on "Record today: 246.
Twin primes need gap = 2."
