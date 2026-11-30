# Evening post — 2026-11-30

**Topic:** Bertrand's Paradox. Posed by French mathematician Joseph
Bertrand in his 1889 book *Calcul des probabilités*. The question: pick
a "random" chord of a circle — what's the probability it's longer than
the side of the circle's inscribed equilateral triangle? Bertrand gave
three equally reasonable methods for picking a random chord, and they
give three *different* correct answers:
1. **Random endpoints** — pick two uniformly random points on the
   circle's circumference and connect them → P(longer) = 1/3.
2. **Random radius point** — pick a random direction, then a point
   uniformly along that radius, draw the chord perpendicular to the
   radius through that point → P(longer) = 1/2.
3. **Random midpoint** — pick a point uniformly inside the disk and use
   it as the chord's midpoint → P(longer) = 1/4.
The paradox isn't a contradiction — each method is a legitimate but
different probability distribution over "random chords" — it's a
classic illustration that "pick uniformly at random" is ambiguous
without specifying the sampling procedure, which undermines a naive
application of the principle of indifference. Of the three, Method 2
is the only one that is both scale- and translation-invariant.

**Not a repeat:** Checked every `**Topic:**` line across the full repo
history (2026-09-10 through 2026-11-30 morning, ~95+ prior posts,
grepped directly). Nothing on Bertrand's paradox, random-chord
probability, or the principle of indifference has been covered before.
Distinct from previously covered probability topics (Monty Hall,
Birthday Paradox, Simpson's Paradox, Buffon's Needle, Benford's Law,
100 Prisoners, Secretary Problem, St. Petersburg-type expected-value
puzzles weren't covered either) and from geometry/circle topics already
used (Ford Circles, Apollonian Gasket, Dandelin spheres, Reuleaux
triangle, etc. — none involve random-chord selection).

**Accuracy check:** Verified via WebSearch across Wikipedia's "Bertrand
paradox (probability)" article, MIT's 6.041 probability course notes
(web.mit.edu), the MacTutor History of Mathematics biography of Joseph
Bertrand, and an arXiv paper on the principle of indifference
(arXiv:2504.21522). All sources agree on the 1/3, 1/2, 1/4 answers for
the three classic methods, the 1889 publication (*Calcul des
probabilités*; MacTutor gives 1888 for some editions), and that Method
2 (random radius point) is uniquely both scale- and translation-
invariant. Direct WebFetch to wikipedia.org and arxiv.org was blocked
by this session's network policy — facts relied on WebSearch result
snippets, cross-checked across the independent sources above.

**Image:** `bertrand_paradox.png` — three side-by-side circle diagrams,
one per method, each showing ~36 randomly drawn chords (green if longer
than the inscribed triangle's side, red/pink if shorter) plus the
dashed triangle for reference, with each panel's resulting probability
labeled underneath.

**GIF:** `bertrand_paradox.gif` (600x338, 12fps, ~4.9s, ~570KB) — chords
drawn one at a time under Method 1 (random endpoints), with a running
tally converging toward 13/40 = 0.33, close to the true 1/3, captioned
in-frame.
