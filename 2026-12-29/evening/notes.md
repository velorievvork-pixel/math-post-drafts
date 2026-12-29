# Evening post — 2026-12-29

**Topic:** Pancake sorting. The problem: given a stack of n differently-sized
pancakes, the only allowed move is a "flip" — insert a spatula anywhere in
the stack and flip everything above it. What's the fewest flips needed, in
the worst case, to sort any stack by size (P(n))? It was posed (under the
pseudonym "Harry Dweighter," a pun on "harried waiter") by Jacob E. Goodman
in the American Mathematical Monthly in 1975. In 1979, Christos Papadimitriou
and his Harvard undergraduate collaborator — a young Bill Gates — published
"Bounds for Sorting by Prefix Reversal" in Discrete Mathematics, proving
17n/16 ≤ P(n) ≤ (5n+5)/3; this is widely reported as the only technical paper
Gates ever published. The exact value of P(n) is known only for small n (P(19)
= 22, per Cibulka's later work); P(20) and beyond remain open.

Verified via web search: Goodman/"Harry Dweighter" 1975 origin, the
Gates–Papadimitriou 1979 paper title and bounds (17n/16 and (5n+5)/3), the
"only Gates paper" claim, and the OEIS A058986 initial terms
(0,1,3,4,5,7,8,9,10,11,13,...) plus P(19)=22 exact-value status.

**Static image:** `pancake_sorting.png` (1200×675) — a 7-panel walkthrough
showing a 5-pancake stack [3,5,1,4,2] being sorted into [1,2,3,4,5] via the
actual greedy flip algorithm (6 flips), with each flip's reversed-prefix size
labeled, plus the P(n) sequence and the Gates/Papadimitriou bound footnote.

**GIF included:** Yes — `pancake_sorting.gif` (600×338, 12fps, 49 frames,
~4.1s, ~242KB). Animates the same 5-pancake stack through its 6-flip sorted
sequence, with each flip shown as the top portion lifting (spatula line) and
settling back down, captioned with the flip size each step and a title card.

**Not a repeat:** checked all 213 prior topic lines plus a full-text grep
across every notes.md back to 2026-09-10 for "pancake sort/number", Bill
Gates, Collatz, Morley, Riemann Hypothesis, Fibonacci, Sierpinski,
Banach–Tarski, Tower of Hanoi, birthday paradox, Graham's number,
Hales-Jewett, sphere eversion, Hilbert's Hotel, Gömböc, look-and-say,
doomsday rule, hairy ball, incompleteness, continuum hypothesis, P vs NP,
Cantor, instant insanity, friendship theorem, ham sandwich, Brouwer, Arrow's
impossibility, Grandi's series, Penrose stairs — none covered pancake
sorting. Morning's topic today was Benford's Law, so no overlap either.
