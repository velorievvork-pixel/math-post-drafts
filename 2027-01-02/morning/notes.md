# Morning post — 2027-01-02

**Topic:** The Ducci sequence (the "four-number game"). Arrange any 4
numbers around a circle; replace each with the absolute difference from
its clockwise neighbor; repeat. No matter the starting numbers, the
sequence always collapses to (0, 0, 0, 0) — usually within a dozen
steps. This holds for any tuple length that is a power of 2 (4, 8, 16,
...), but for other lengths (e.g. 3 or 5 numbers) the sequence can cycle
forever without ever reaching zero. Named for Enrico Ducci (1864–1940);
the first published proof for 4-tuples is by Ciamberlini and Marengoni,
"Su una interessante curiosità numerica," Periodico di Matematiche, 1937.

**Not a repeat:** grepped every `**Topic:**` line across the repo's full
history (2026-09-10 through 2027-01-01 evening, 219 prior posts) plus a
full-text search for "Ducci", "diffy", "four-number game" — no match
anywhere. No morning/ folder existed yet for today at the start of this
run (morning run, ~07:09 UTC), so there was no same-day topic to avoid.

**Accuracy check:** Verified via WebSearch (MathWorld's Ducci Sequence
page via search snippets, Wikipedia "Ducci sequence," John D. Cook's
blog, and a Fibonacci Quarterly paper abstract by Caragiu, Zaharescu &
Zaki) that: the process is named for Enrico Ducci; Ciamberlini and
Marengoni gave the first published proof for 4-tuples in 1937; the
"power of 2" convergence result for integer n-tuples; and that
non-power-of-2 lengths can cycle without reaching zero. All core claims
were also independently verified by direct computation (Python): 20,000
random 4-tuples all reached (0,0,0,0) within at most 12 steps; the
specific example (8,5,3,1) reaches zero in exactly 7 steps; the 3-tuple
(1,2,2) cycles forever (1,2,2)→(1,0,1)→(1,1,0)→(0,1,1)→(1,0,1)→... ;
random 5-tuples and 6-tuples were also found that cycle without
reaching zero; and 3,000 random 8-tuples (power of 2) all reached zero.

**Static image:** `ducci_sequence.png` (1200×675, dark theme) — left
panel: the full step-by-step collapse of (8,5,3,1) down to (0,0,0,0)
across 7 iterations, drawn as shrinking stacked boxes with arrows. Right
panel: explanation of the rule, the power-of-2 condition, the 3-number
counterexample that cycles forever, and the Ducci/Ciamberlini-Marengoni
attribution.

**GIF included:** Yes — `ducci_sequence.gif` (600×338, 12fps, 34 frames,
~68KB). Shows the same (8,5,3,1) example as four numbers on a circle
connected by arrows, stepping through each Ducci iteration with the
step number captioned, and holding on the final all-zero state
highlighted in teal with the caption "Always reaches (0,0,0,0)".

**Sources:** MathWorld "Ducci Sequence"; Wikipedia "Ducci sequence";
John D. Cook's blog post on Ducci sequences; Caragiu, Zaharescu & Zaki,
Fibonacci Quarterly 49(1) (abstract/snippet only).
