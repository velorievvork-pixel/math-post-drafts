# Evening post — 2026-12-21

**Topic:** Narcissistic numbers (also called Armstrong numbers or plus
perfect numbers) — a number equal to the sum of its own digits, each
raised to the power of the digit count. Example: 153 = 1³ + 5³ + 3³ (a
3-digit number, so each digit is cubed). 9,474 and 548,834 are other
examples. The genuinely surprising fact: there are only finitely many of
them in base 10 — exactly 88 positive narcissistic numbers total (89 if
0 is included), a result found computationally by D. Winter in 1985 and
verified by D. Hoey. The largest one that can ever exist has 39 digits:
115132219018763992565095597973971522401. This follows from a bounding
argument: for an n-digit number the maximum possible digit-power sum is
n × 9^n, which grows far slower than the smallest n-digit number (10^(n-1))
once n gets large enough — so above a certain digit count, no number can
ever catch up to its own digit-power sum again.

**Different topic from this morning's post** (Euclid's proof of the
infinitude of primes). Checked every `**Topic:**` line and the repeated
"different from all prior posts" master lists across the repo's full
history (2026-09-10 through 2026-12-21 morning, 300+ prior posts) —
narcissistic/Armstrong numbers, vampire numbers, and several other
recreational-number candidates were never used (Efron's dice / Kaprekar's
constant / perfect numbers and other digit-related topics were, but this
specific concept was not).

Static PNG: `narcissistic_numbers.png` — dark-themed, shows three worked
examples (153, 9474, 548834) with their digit-power-sum breakdown, plus a
highlighted box at the bottom showing the record-holding 39-digit number
and the "only 88 exist, proven finite, forever" callout.

GIF: `narcissistic_numbers.gif` — included. ~5.3s, 12fps nominal (6
distinct encoded frames with weighted hold durations), 600×338, 31KB.
Builds 153 = 1³+5³+3³ term by term, holds on the verified result, then
ends on a captioned frame: "Only 88 numbers like this exist in base 10 —
proven finite. forever. (largest one has 39 digits)".

Sources checked: Wikipedia "Narcissistic number"; MathWorld
"Narcissistic Number" (mathworld.wolfram.com/NarcissisticNumber.html);
OEIS A005188 (Perfect Digital Invariants / narcissistic numbers). The
153, 9474, 548834 examples and the 39-digit record number were verified
directly with plain Python in this session (summed each digit raised to
the digit count and confirmed equality to the original number).
