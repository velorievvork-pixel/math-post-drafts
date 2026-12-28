# Morning post — 2026-12-28

**Topic:** The Three Utilities Problem. Classic puzzle: can 3 houses each be
connected to 3 utilities (water, gas, electricity) — 9 lines total — with no
two lines crossing, if everything is drawn flat on a plane? Answer: no, it's
provably impossible. Posed by Henry Dudeney in his 1917 book "Amusements in
Mathematics" (and earlier in The Strand Magazine in 1913), though Dudeney
noted the puzzle was already old (a rival priority claim, via a posthumous
biography, credits Sam Loyd with publishing it around 1900). Formally, the
puzzle is the complete bipartite graph K₃,₃ (6 vertices, 9 edges), and the
impossibility follows from Euler's formula: if K₃,₃ were planar, V − E + F = 2
would force F = 5 faces, but since the graph is bipartite (no triangles)
every face needs at least 4 bounding edges, requiring 2E ≥ 4F, i.e. 18 ≥ 20
— a contradiction. Kuratowski's theorem (1930) later showed K₃,₃ and K₅ are
the two fundamental obstructions to planarity for any graph. The fun twist:
the same puzzle IS solvable without any crossings if drawn on the surface of
a torus (donut shape) instead of a flat plane — there's even enough extra
room on a torus to solve a 4-houses/4-utilities version.

**Not a repeat:** grepped every `**Topic:**` line across the repo's full
history (2026-09-10 through 2026-12-27 evening, 210 prior posts). No match
for "three utilities", "water gas electricity", "K3,3", "Dudeney", or
"Kuratowski" anywhere. Many adjacent graph-theory/topology topics have been
used (Seven Bridges of Königsberg, Four Color Theorem, Euler's Polyhedron
Formula, the Klein bottle, Jordan Curve Theorem, Hairy Ball Theorem,
Borsuk–Ulam) but none overlap with this specific bipartite-planarity result.

**Accuracy check:** Verified via WebSearch against cut-the-knot.org ("3
Utilities Puzzle"), MathWorld ("Utility Graph"), Wikipedia's "Three utilities
problem" article (via search snippets — direct WebFetch to en.wikipedia.org
was blocked by this sandbox's network policy), and university lecture notes
(Towson University) confirming the Euler's-formula counting argument
(5 faces needed, but 2E=18 < 4F=20). Confirmed: Dudeney's 1917/1913
publication and his note that the puzzle predated him; the Sam Loyd rival
priority claim (c. 1900, via posthumous biography); the K₃,₃ graph
formulation; Kuratowski's 1930 theorem naming K₃,₃ and K₅ as the forbidden
subgraphs for planarity; and the torus solvability, including the
4-houses/4-utilities extension. One search result page contained stray
embedded text attempting to inject off-topic instructions — ignored, as it
was clearly not from the user and had no bearing on the task.

**Static image:** `three_utilities.png` (1200×675) — two-panel diagram.
Left: 3 houses (H1–H3) and 3 utilities (Water/Gas/Electric) with all 9
straight-line connections drawn, the one unavoidable crossing highlighted in
red. Right: the problem's history, the Euler's-formula proof sketch, and the
Kuratowski/torus punchline.

**GIF included:** Yes — `three_utilities.gif` (600×338, 12fps, 34 saved
frames after Pillow's dedup, ~275KB). Animates edges being drawn one by one
(revealing the unavoidable red crossing), flashes "IMPOSSIBLE on a flat
plane," then morphs into a donut/torus view with the same 9 connections
routed around the ring. Final caption is deliberately honest that the
flattened 2D rendering still shows apparent overlaps even though the
connections don't truly intersect on the actual curved surface (analogous to
how flight paths "cross" on a flat map of a round Earth).
