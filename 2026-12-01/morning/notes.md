# Morning post — 2026-12-01

**Topic:** Buffon's needle problem. Georges-Louis Leclerc, Comte de
Buffon, posed the question in 1733 (his solution came later, in 1777):
drop a needle of length `l` onto a floor ruled with parallel lines
spaced `t` apart (with `l ≤ t`). The probability the needle crosses a
line is `P = 2l / (π t)`. Rearranging gives an experimental estimator
for π: drop `n` needles, count `h` crossings, and `π ≈ 2ln / (th)`.
(Note: whether Buffon himself used this to *estimate* π is historically
disputed — the famous large-scale experiment was done later, by
Lazzarini in 1901.)

**Assets:**
- `buffon_needle.png` — static diagram: 240 needles dropped onto 14
  ruled lines, colored by crossing (red) vs. not (blue), with the
  formula and the resulting π estimate (π ≈ 3.137) overlaid.
- `buffon_needle.gif` — animated version (included): needles drop in
  progressively over ~6 seconds with a live-updating count and π
  estimate, ending near the true value of π.

**Sources checked:** Wikipedia "Buffon's needle problem"; Gorroochurn &
Levin, "Buffon's needle and the probable error of a mean" (JEHPS,
2013) re: the historical dispute over who first ran the estimation
experiment.
