# Morning post — 2026-12-03

**Topic:** The ternary (weak) Goldbach conjecture. Every odd number
greater than 5 can be written as the sum of three primes
(e.g. 35 = 3 + 13 + 19). This was proved by Harald Helfgott in
2012–2013 (final arXiv version "The ternary Goldbach conjecture is
true," Dec 2013/Jan 2014), combining the circle method, the large
sieve, and exponential sum estimates, plus a computer-assisted
verification (with David Platt) of the conjecture up to roughly
8.875×10^30. This is distinct from — and should not be confused
with — the still-unsolved binary/strong Goldbach conjecture (every
even number > 2 is a sum of two primes), which was already covered
on 2026-10-12.

Checked every `**Topic:**` line across the whole repo (Sept–Dec);
ternary/weak Goldbach has not been covered before. Chosen partly
because it's a solid, well-established, previously-uncovered
result, as opposed to leaning on the more contested/unverified
Riemann-hypothesis news circulating this week.

**Accuracy check:** verified via WebSearch — Helfgott's arXiv papers
(1305.2897, 1312.7748), the 8.875×10^30 numerical verification
(arXiv:1305.3062), and general coverage confirming the proof date
and method.

**Assets:** static PNG (ternary_goldbach.png) + animated GIF
(ternary_goldbach.gif) included. Both show a scatter plot of, for
each odd n, the number of ways to write n = p+q+r as a sum of three
primes — the count grows roughly linearly, illustrating the
conjecture visually (like a "Goldbach comet" for triples). The GIF
builds the scatter plot point-by-point with a live caption showing
the current n and its count of representations.
