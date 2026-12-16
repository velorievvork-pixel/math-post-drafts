# Morning post — 2026-12-16

**Topic:** Kaprekar's constant, 6174. Take any 4-digit number whose digits
aren't all identical. Arrange its digits to form the largest and smallest
numbers possible, subtract (largest − smallest), and repeat. Every such
number reaches 6174 within 7 iterations (often fewer) — and once there,
it's a fixed point: 7641 − 1467 = 6174 forever. Discovered by Indian
mathematician D. R. Kaprekar in 1949. A 2026 arXiv preprint (Chen, Ono,
Schwartz, Thakur) extends the analysis to odd number bases, showing the
same kind of rigid convergence structure persists there too.

Static PNG: `kaprekar_6174.png` — traces the routine for the starting
number 3524 through to 6174 in 3 steps, showing the descend/ascend
subtraction at each stage.

GIF: `kaprekar_6174.gif` — included. ~4.5s animated crossfade walking
through 3524 → 3087 → 8352 → 6174, captioned, ending on a highlighted
"fixed point reached" frame.

Sources checked: Wikipedia "Kaprekar's routine"; arXiv 2606.20439
("Four-digit Kaprekar dynamics in odd bases", 2026).
