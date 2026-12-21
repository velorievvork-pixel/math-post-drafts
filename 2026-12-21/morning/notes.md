# Morning post — 2026-12-21

**Topic:** Euclid's proof of the infinitude of primes (c. 300 BCE,
*Elements* Book IX, Proposition 20). Given any finite list of primes,
multiply them together and add 1; the result cannot be divisible by any
prime on the list, so either it is itself a new prime or it has a prime
factor not on the list — either way, the list was incomplete. Hence no
finite list of primes can ever contain all of them. Surprising detail:
these "Euclid numbers" (product of the first n primes, plus 1) are not
always prime themselves — the first five (3, 7, 31, 211, 2311) are
prime, but the sixth, 2×3×5×7×11×13 + 1 = 30031, is composite
(= 59 × 509). The proof never actually needs the constructed number to
be prime, only that it forces a prime outside the original list to exist.

**Not a repeat:** grepped every `**Topic:**` line across the full repo
history (2026-09-10 through 2026-12-20, 190+ prior posts) for
"Euclid"/"prime"/"infinit" — Euclid's theorem on the infinitude of primes
itself was never used (related but distinct prime topics appeared:
twin primes, Goldbach, the Sieve of Eratosthenes, bounded prime gaps,
the Prime Number Theorem, the largest known Mersenne prime — none of
which cover this specific classical proof).

Static PNG: `euclid_primes.png` — a dark-themed table walking through
2, 2×3, 2×3×5, ... up to 2×3×5×7×11×13, each plus-1 result marked
PRIME (green) or showing its new prime factors (red), with the
conclusion and the "Euclid numbers aren't always prime" caveat below.

GIF: `euclid_primes.gif` — included. ~6.9s, 13 distinct held frames
(~12fps nominal), 600×338, ~87KB. Reveals each row of the table in
sequence (showing "+ 1 = ?" briefly before the computed result), ending
on a held frame with the full table and the caption "A prime outside
any finite list always exists — so the primes never run out."

Sources checked: David Joyce's translation/commentary of Euclid's
*Elements* Book IX Prop. 20 (mathcs.clarku.edu); Chris Caldwell's Prime
Pages note "Euclid's Proof of the Infinitude of Primes" (primes.utm.edu);
Wikipedia "Euclid's theorem"; R. Meštrović's arXiv survey "Euclid's
theorem on the infinitude of primes: a historical survey of its proofs
(300 B.C.–2022)". The 30031 = 59 × 509 factorization and the full
Euclid-number sequence were verified directly with SymPy in this
session.
