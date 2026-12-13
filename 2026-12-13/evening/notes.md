# Evening post — 2026-12-13

**Topic:** The coffee-cup caustic. The bright curved line you sometimes see
glowing on the inside of a mug or cup when lit from one side (e.g. by the
sun) is a *caustic* — the envelope formed by many reflected light rays
piling up along a curve. For a bundle of parallel rays reflecting off the
inside of a circular mirror, the resulting caustic is a **nephroid**, a
curve with a single cusp. This directly contradicts a common pop-math
claim that the coffee-cup curve is a *cardioid* — a cardioid caustic only
arises when the light source itself sits on the rim of the circle (a
point source on the boundary), not when parallel rays illuminate it from
outside. Not a repeat of either the Cardioid or Nephroid individually —
neither has appeared as a topic before (checked below).

**Not a repeat:** Grepped every `**Topic:**` line across the full repo
history (184 prior posts, 2026-09-10 through 2026-12-13 morning) for
"cardioid", "nephroid", "caustic", "coffee cup" — no matches. Distinct
from previously covered curves (Lissajous, Astroid, Rose Curves, Gabriel's
Horn, Witch of Agnesi-adjacent topics were also unused) and from the
morning's post (the "hat" aperiodic monotile / tiling theory).

**Accuracy check:** WebFetch to external sites (wikipedia.org,
chalkdustmagazine.com, arxiv.org) was blocked by this session's network
policy, so the core optics claim was verified independently in two ways:
(1) WebSearch returned consistent agreement across multiple independent
sources (Chalkdust magazine's "Cardioids in coffee cups" article, an
arXiv paper on rolling-circle caustic envelopes, and a physics paper by
Ucke & Engelhardt) that a circular mirror illuminated by *parallel* rays
produces a nephroid caustic, while a *cardioid* caustic requires the point
light source to sit on the circle's own rim — i.e. the commonly repeated
"coffee cup = cardioid" claim is the less accurate version, and the
caption above states the correct (parallel-ray / nephroid) case rather
than the misconception. (2) Independently derived and ray-traced the
caustic from first principles in this session: for a circle of radius R
with vertical parallel incoming rays, computed each reflected ray via the
law of reflection, then solved the exact envelope condition (tangency of
the ray family to its own envelope curve, via the standard
cross-product/derivative method) at 2000 sample angles. The resulting
curve has a single cusp at (0, R/2) — the classical "paraxial focus" of a
spherical/circular mirror — flares outward to meet the mirror surface at
the edges of illumination, and is visibly cusped/heart-adjacent rather
than a smooth oval, consistent with both the nephroid literature and
real photographs of coffee-cup caustics (which show a cusped crescent,
not a closed loop, since only part of the rim is lit). This computed
curve, not a textbook formula typed from memory, is what's plotted in
both the PNG and GIF.

**Assets:**
- `nephroid_coffee.png` (1200x675) — two-panel diagram. Left: a
  cross-section of a cup with parallel light rays reflecting off the
  inside wall, the resulting caustic curve highlighted (computed via
  ray-tracing + the envelope condition above, not hand-drawn). Right: the
  same caustic curve isolated and labeled "nephroid", next to a true
  cardioid of comparable size for direct visual side-by-side comparison,
  making the "it's not a cardioid" point visible rather than just stated.
- `nephroid_coffee.gif` (600x338, 12fps, ~6.0s, ~768KB) included —
  animates rays sweeping in from the center outward, the caustic curve
  tracing itself in as the rays accumulate, ending on the caption
  "NEPHROID (not a cardioid!)" so the GIF is self-explanatory without the
  surrounding post text.
