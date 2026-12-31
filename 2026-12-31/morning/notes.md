# Morning post — 2026-12-31

**Topic:** Kaprekar's constant, 6174. Take any 4-digit number whose digits
are not all the same (e.g. 3524). Arrange its digits in descending order,
then ascending order, and subtract the smaller from the larger. Repeat the
process with the result. Every such number reaches 6174 within at most 7
iterations, after which it becomes a fixed point: 7641 − 1467 = 6174,
forever. Discovered in 1949 by D. R. Kaprekar, an Indian schoolteacher and
recreational mathematician. The only 4-digit numbers excluded are repdigits
(1111, 2222, ...), which collapse to 0000 in one step. The same phenomenon
holds for 3-digit numbers, which always converge to 495.

**Not a repeat:** grepped every `**Topic:**` line across the repo's full
history (2026-09-10 through 2026-12-30 evening, 220+ prior posts). No match
for "Kaprekar", "6174", "495 kernel", or "repdigit" anywhere.

**Accuracy check:** Verified via WebSearch (Wikipedia "Kaprekar's routine",
Wikipedia "6174 (number)", plus.maths.org discussion threads) that:
Kaprekar's 1949 discovery; the 7-iteration maximum bound for 4-digit
numbers with at least two distinct digits; repdigits as the sole
exception; and 495 as the analogous constant for 3-digit numbers. The
step-by-step example (3524 → 3087 → 8352 → 6174) and the 400-sample
steps-to-converge histogram (max observed: 7) were computed directly in
Python, not just cited.

**Static image:** `kaprekar_constant.png` (1200×675, dark theme) — left
panel: full worked example starting from 3524, showing each
descending-minus-ascending step down to 6174, plus the 7641−1467=6174
fixed-point check. Right panel: a histogram of steps-to-converge for 400
random 4-digit numbers (digits not all equal), confirming the max is 7.

**GIF included:** Yes — `kaprekar_constant.gif` (600×338, 12fps, 10 saved
frames after Pillow's duration-preserving dedup, ~81KB). Walks through the
3-step example (3524 → ... → 6174) showing the descending/ascending
arrangement and subtraction at each step, then holds on the final
"reaches 6174 within 7 steps — always" caption.

**Sources:** Wikipedia "Kaprekar's routine"; Wikipedia "6174 (number)";
plus.maths.org discussion of Kaprekar's constant.
