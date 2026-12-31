# Evening post — 2026-12-31

**Topic:** 2027 will be a prime year, and it has a twin. 2026 = 2 × 1013
(composite), but 2027 is prime. More strikingly, 2029 is prime too — 2027
and 2029 differ by exactly 2, making them a twin prime pair. The last
prime year was 2017 (a 10-year gap with no prime year in between: 2018
through 2026 are all composite), and the next prime year after 2029 is
2039. Posted on New Year's Eve for timeliness.

**Not a repeat:** Morning post today was Kaprekar's constant (6174) — a
different topic. Grepped all 217 prior `**Topic:**` lines across the
repo's full history (2026-09-10 through this morning); none mention
"2027", "prime year", "twin prime" in this specific numeric framing
(the general Twin Prime Conjecture was covered once in the abstract,
weeks ago — this post is a concrete, timely instance of it, not a
repeat of that theorem explainer).

**Accuracy check:** Verified entirely by direct computation (Python,
trial division + sympy.isprime/factorint cross-check), not by citing an
unverified source:
- 2026 = 2 × 1013 (composite)
- 2027 is prime
- 2029 is prime, and 2029 − 2027 = 2 (twin primes)
- 2017 is prime; 2018–2026 are all composite (10-year gap)
- 2039 is the next prime after 2029
- 2025 = 3⁴ × 5², 2028 = 2² × 3 × 13² (shown in the image for contrast)

**Static image:** `prime_year_2027.png` (1200×675, dark theme) — left
panel: a grid of years 2016–2040 as circles, color-coded prime (teal),
twin-prime (gold), or composite (navy), with 2026 marked by a dashed
ring ("tonight") and a bracket over 2027/2029 labeled "twin primes!".
Right panel: factorizations for 2025–2029 plus three callout facts
(10-year gap since 2017, the twin-prime distance of 2, and the next
prime year 2039).

**GIF included:** Yes — `prime_year_2027.gif` (600×338, 12fps, 9 saved
frames after Pillow's duration-preserving dedup, ~65KB). Years
2024–2030 pop in one at a time left to right (caption: "Counting toward
the new year..."), then holds on 2027/2029 highlighted gold with a
"diff = 2" bracket and the caption "2026 → 2027: a prime new year".

**Sources:** Primality and factorizations computed directly via Python
trial division and cross-checked with sympy.isprime / sympy.factorint
(no external citation needed for pure arithmetic facts).
