# Morning post — 2026-12-29

**Topic:** Benford's Law. In many naturally occurring collections of
numbers (populations, river lengths, stock prices, physical constants,
powers of 2...) the leading digit is far from uniformly distributed: '1'
appears as the leading digit about 30.1% of the time, '9' only about
4.6% of the time, following P(leading digit = d) = log₁₀(1 + 1/d). Simon
Newcomb first noticed the pattern in 1881 (observing that the early pages
of logarithm tables were more worn than the later ones); Frank Benford
independently rediscovered and popularized it in 1938 ("The Law of
Anomalous Numbers"). The law is used today as a first-pass screening tool
in forensic accounting and fraud detection (e.g. Mark Nigrini's work),
since fabricated numbers tend to violate it.

Verified via web search: Newcomb 1881 observation, Benford's 1938 paper
and its original title, the log₁₀(1+1/d) formula, and the forensic
accounting / fraud-screening application (Nigrini). Did not claim
courtroom admissibility, since sources only confirm use as an
investigative screening tool, not confirmed case law.

**Static image:** `benford_law.png` (1200×675) — bar chart comparing
Benford's Law's predicted leading-digit frequencies against the actual
leading-digit distribution of the first 2000 powers of 2 (2¹ through
2²⁰⁰⁰), computed via the fractional part of n·log₁₀(2) to avoid
overflow. The two distributions are nearly indistinguishable.

**GIF included:** Yes — `benford_law.gif` (600×338, 12fps, 60 frames,
~370KB). Animates the leading-digit histogram of powers of 2 being built
up live as more powers (2¹ through 2⁶⁰⁰) are accumulated, with the
Benford curve overlaid, converging visibly to log₁₀(1+1/d).
