# Evening post — 2026-12-02

**Topic:** Descartes' Circle Theorem. In a 1643 letter to Princess
Elizabeth of the Palatinate, René Descartes gave a relation among the
curvatures (k = 1/radius, signed by tangency direction) of four mutually
tangent circles: (k1+k2+k3+k4)^2 = 2(k1^2+k2^2+k3^2+k4^2). Given any
three mutually tangent circles, this quadratic solves for the one or two
circles that complete the tangent quadruple. Repeatedly applying the
"next circle" formula (k_e = 2(k_a+k_b+k_c) - k_d) to fill every
remaining gap produces an Apollonian gasket — an infinite fractal packing
of circles. A striking corollary (Soddy, and later studied via
Apollonian/Descartes circle "quadruples"): if the first four mutually
tangent circles all have integer curvature, every circle generated
afterward does too.

Different topic from this morning's post (Four Color Theorem) — no
repeat.

Sources checked via web search: Wikipedia "Descartes' theorem" /
"Soddy circles"; MathWorld "Descartes Circle Theorem"; Brilliant.org
wiki page; Schwartz & Tabachnikov, arXiv:1811.08030.

**Assets:** static PNG (`descartes_circle_theorem.png`, 1800x1012) —
left panel shows three unit circles mutually tangent plus the inner
(Soddy) circle completing the quadruple, with curvatures labeled and the
theorem's formula; right panel shows a full Apollonian gasket generated
inside a bounding circle via repeated application of the theorem.
Animated GIF (`descartes_circle_theorem.gif`, 600x338, 10fps, ~1.1s x11
frames ~2s playback, ~179KB) included — animates the gasket being built
generation-by-generation from the initial 3 tangent circles, with a
captioned side panel (title, year, generation counter, formula) that
makes the GIF self-explanatory.
