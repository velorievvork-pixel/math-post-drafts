# Evening post — 2026-12-16

**Topic:** Buffon's Needle problem. Posed by Georges-Louis Leclerc, Comte de
Buffon, in 1733, and published with a solution in 1777 — widely considered
the first problem in geometric probability. Drop a needle of length L onto
a floor ruled with parallel lines spaced d apart (L ≤ d); the probability
the needle crosses a line is p = 2L / (πd). Rearranging gives an
experimental (Monte Carlo) way to estimate π from the crossing frequency:
π ≈ 2L / (d·p̂). Different topic from the morning post (Kaprekar's constant
6174 — digit games), this one is geometric probability / π estimation.

Static PNG: `buffon_needle.png` — left panel shows needles dropped on a
lined floor (red = crosses a line, blue = doesn't); right panel shows the
π estimate converging toward the true value as the number of simulated
drops increases (log-scale x-axis, 20,000 drops).

GIF: `buffon_needle.gif` — included. ~5.5s, 10fps, 600x338px, 472KB.
Animates 55 needles dropping one at a time onto the ruled floor with a
live running caption (drop count, crossings, π estimate), ending on a
bold "π ≈ 3.235 (true π = 3.14159…)" final frame.

Sources checked: MathWorld "Buffon's Needle Problem"; OEIS wiki "Buffon's
needle problem"; Gorroochurn & Levin, JEHPS Dec. 2013 (history, notes that
whether Buffon himself used it to estimate π is contested — the post
below avoids attributing the π-estimation use to Buffon personally).
