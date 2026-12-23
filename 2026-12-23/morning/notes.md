# Morning post — 2026-12-23

**Topic:** The Josephus Problem. According to the historical legend,
when the fortress of Jotapata (Yodfat) fell to Vespasian's army on 20
July 67 CE, the Jewish historian Flavius Josephus hid in a cave with
roughly 40 companions who chose a suicide pact over capture. Per the
math-puzzle retelling of the story (attributed by Wikipedia's "Josephus
problem" article), he arranged the counting-off order so that he and one
companion ended up as the last two survivors: with 41 men killing every
3rd person in the circle, the last two standing land at positions 31
and 16 — independently verified in this session by simulating the
elimination with Python (`f(41, k=3)` → survivor 31, second-to-last
eliminated 16). The general math problem — n people in a circle,
eliminate every k-th, find the surviving position — has a beautifully
clean closed form for the special case k = 2: write n in binary and
rotate the leading bit to the end. Example used in the images: n = 41
(binary 101001) rotates to 010011 = 19, so person #19 survives when
every 2nd person is eliminated — also independently verified by direct
simulation and by the OEIS A006257 formula, both matched.

**Not a repeat:** grepped every `**Topic:**` line and "not a repeat"
candidate lists across the repo's full history (2026-09-10 through
2026-12-22, 300+ prior posts). The Josephus Problem itself returned zero
hits. Checked and ruled out several adjacent-but-distinct topics already
covered: Tower of Hanoi, Zeckendorf's theorem, Langton's Ant, Kaprekar's
constant, Nim/Sprague-Grundy, Conway's Game of Life, Recamán's sequence —
none of these cover the Josephus elimination/binary-rotation problem.
Also checked "Petersen graph" and "Moser's worm problem" as candidates
(also unused) before settling on the Josephus Problem as the best fit for
a visual, historically rich post.

**Accuracy check:** Verified via WebSearch (direct WebFetch to
en.wikipedia.org was blocked by this sandbox's network policy, so facts
were cross-checked across independent WebSearch result snippets of
Wikipedia's "Josephus problem" article, OEIS A006257, and independent
historical sources on the siege of Jotapata/Yodfat) that: Jotapata fell
to Vespasian on 20 July 67 CE after a 47-day siege; Josephus hid in a
cave with about 40 others who pressed for a suicide pact which he argued
against; the "31st and 16th place" detail for the k=3, n=41 version of
the legend is given by Wikipedia; and the k=2 closed-form solution is a
one-bit left cyclic rotation of n's binary representation, with OEIS
A006257 giving the worked example 41 = 101001₂ → 19 = 010011₂. All three
numeric claims (survivor=31 and second-to-last=16 for k=3; survivor=19
for k=2; the binary rotation 101001→010011) were independently
recomputed with a plain Python simulation and with the binary-string
rotation in this session, not asserted from memory. Historical sources
disagree on some narrative details (e.g. exactly how Josephus is said to
have rigged the count), so the post is phrased to attribute that
specific mechanism to "the math-puzzle retelling" rather than asserting
it as settled history.

**Assets:**
- `josephus_problem.png` (1200×675) — two-panel diagram. Left: a
  computed (not hand-drawn) circle of 41 people showing the true
  elimination order for k=2, colored by round (light→dark), with
  survivor #19 highlighted in gold. Right: the binary-rotation formula
  worked out step by step (41 = 101001₂ → rotate → 010011₂ = 19) plus a
  history panel on the Jotapata legend and the 31/16 positions for the
  k=3 version.
- `josephus_problem.gif` (600×338, 12fps, 41 frames, ~383KB) included —
  animates the elimination process one round at a time around the same
  41-person circle, with a live per-round caption, ending on a held
  frame highlighting survivor #19 and the binary-rotation result.

Sources checked: Wikipedia "Josephus problem" (via WebSearch snippets);
OEIS A006257 (https://oeis.org/A006257); historical accounts of the
siege of Jotapata/Yodfat (67 CE) via WebSearch (ethicsofsuicide.lib.utah.edu,
Wikipedia "Siege of Yodfat", myjewishlearning.com).
