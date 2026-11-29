# 2026-11-29 — evening

**Topic:** The Collatz conjecture (the "3n+1 problem"). Take any positive
integer: if it's even, halve it; if it's odd, triple it and add 1. Repeat.
The conjecture (posed by Lothar Collatz in 1937) claims every starting
number eventually reaches 1 — no matter how wild the path there. It remains
unproven despite being checked by computer for every integer up to 2^71
(Barina, 2025, Journal of Supercomputing — an improved algorithm pushed the
previous 2^68 bound, verified 2019–2021). Paul Erdős reportedly said
"mathematics is not yet ready for such problems." The best partial result
is Terence Tao's 2019 proof that "almost all" Collatz orbits attain almost
bounded values — short of a full proof.

Verified via web search against arXiv preprints (Barina 2025 / Journal of
Supercomputing; Angeltveit submission on verification cost) and general
knowledge of Tao's 2019 result and Erdős's quote (well-attested, e.g. via
Jeffrey Lagarias's survey "The 3x+1 Problem: An Overview").

**Image:** Custom matplotlib plot of five real Collatz trajectories
(n = 6, 11, 27, 73, 97) on a log scale, all converging to 1, showing how
wildly they spike before collapsing.

**GIF included:** yes — traces the n = 27 trajectory step by step (famous
for its long, chaotic 111-step climb to a peak of 9232 before crashing to
1), with a live step/parity caption, ~5.5s, 12fps, 600x338.
