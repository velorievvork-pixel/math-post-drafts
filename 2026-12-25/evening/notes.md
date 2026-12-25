# Evening post — 2026-12-25

**Topic:** The Borsuk–Ulam Theorem. For any continuous function on a sphere
(e.g. temperature, or temperature-and-pressure jointly as a map to R^2 in
the n=2 case), there must exist a pair of exactly antipodal (diametrically
opposite) points that are mapped to the same value. Concretely: at any
instant, there are two exactly opposite points on Earth's surface with
identical temperature AND identical barometric pressure, simultaneously.
Illustrated the simpler 1D case (temperatures around the equator): define
g(θ) = T(θ) − T(θ+180°); since g(0) = −g(180°), the Intermediate Value
Theorem guarantees g has a zero, i.e. an antipodal equal-temperature pair.
The full 2D sphere result is a genuinely stronger topological theorem
(not just IVT), proved by Karol Borsuk in 1933 (problem posed by/credited
to Stanisław Ulam), with Lusternik and Shnirelmann having an earlier 1930
statement.

**Not a repeat:** Grepped every `**Topic:**` line across the full repo
history (2026-09-10 through 2026-12-24 morning, 300+ prior posts).
"Borsuk-Ulam" had zero matches. Checked many other adjacent candidates
(Mandelbrot set, Julia sets, Monty Hall, Benford's Law, Goldbach, Twin
Primes, Kepler conjecture/sphere packing, Weierstrass function, Conway's
Game of Life, Cantor set/diagonal argument, Graham's number, Napoleon's
theorem, Riemann Hypothesis, Fermat's Last Theorem, Pick's theorem, Nim,
Simpson's paradox, perfect numbers, Ramsey theory, look-and-say sequence,
hyperbolic geometry, Hairy Ball theorem, largest Mersenne prime, Gödel's
incompleteness, Ham Sandwich theorem, Arrow's impossibility, pigeonhole,
kissing number) — all were already used at least once. This morning's post
(2026-12-25 morning) covered the golden ratio / continued fractions /
Hurwitz's theorem, an unrelated topic, so no overlap either.

Static PNG: `borsuk_ulam.png` — two panels. Left: a circle (Earth's
equator) color-mapped by a synthetic continuous temperature function,
with an antipodal pair A/B marked where temperatures match (dashed line).
Right: g(θ) = T(θ) − T(θ+180°) plotted over θ ∈ [0°,180°], crossing zero
at the matching pair, annotated via the Intermediate Value Theorem.

GIF: `borsuk_ulam.gif` — included. 33 frames, 12 fps, 600×338, ~366KB.
Animates a point sweeping along the equator (paired with its antipodal
point) while the g(θ) curve traces out live on the right, ending held on
the moment g(θ)=0 is found, with captions ("Sweeping the equator…" /
"Found it: A and B have identical temperature!").

Note: hit and resolved a subtle Pillow/PIL bug while building the GIF —
using many (10) bit-identical consecutive hold frames at the end caused
Pillow's frame-deduplication during `Image.save(..., save_all=True)` to
corrupt frame ordering on reload. Fixed by using a single hold frame with
a long duration instead of repeating identical frames. (Also learned that
`list(ImageSequence.Iterator(im))` collects references to the same mutable
Image object rather than independent copies — a trap for verification
scripts, not a bug in the saved file itself.)

Sources checked: [Wikipedia, "Borsuk–Ulam theorem"](https://en.wikipedia.com/wiki/Borsuk-Ulam_theorem)
confirms the statement (continuous map from S^n to R^n sends some
antipodal pair to the same value), the Earth temperature/pressure
corollary for n=2, the 1D equator/IVT argument, and the history (Borsuk's
1933 proof, problem credited to Ulam, earlier 1930 Lusternik–Shnirelmann
statement). Harvey Mudd's "Fun Facts" page
(https://math.hmc.edu/funfacts/?p=405) independently corroborates the
Earth example and 1D argument.
