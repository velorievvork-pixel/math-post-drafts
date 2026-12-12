# Evening post — 2026-12-12

**Topic:** Nim and Bouton's Theorem (1901). Nim is a simple two-player game:
several heaps of stones, players alternate removing any positive number of
stones from a single heap, and in the standard ("normal play") version
whoever takes the last stone wins. Despite its simplicity, Charles L.
Bouton (Harvard) gave a complete mathematical theory of the game in his
1901 paper "Nim, A Game with a Complete Mathematical Theory" (Annals of
Mathematics). The key result: write each heap size in binary and take the
bitwise XOR ("nim-sum") of all the heap sizes. The position is a loss for
the player about to move if and only if the nim-sum is exactly zero;
otherwise the player to move has a winning strategy — always a move that
restores the nim-sum to zero. Nim is historically significant as one of
the earliest combinatorial games to be fully "solved," and its nim-sum/XOR
technique underlies the Sprague–Grundy theory used to analyze many other
impartial games.

**Not a repeat:** Grepped every `**Topic:**` line across the entire repo
history (2026-09-10 through 2026-12-12 morning, 300+ prior posts,
including today's morning post on TREE(3)/Kruskal's Tree Theorem) and
specifically for "Nim", "Bouton", "nim-sum", "Sprague", "Grundy" — none
found. Distinct from previously covered combinatorial-game/paradox posts
(Conway's Game of Life, Parrondo's Paradox, the Monty Hall problem, etc.),
none of which cover Nim or XOR-based game theory.

**Accuracy check:** Verified via WebSearch (Wikipedia's "Nim" article,
Brilliant.org's Nim wiki page, Bouton's original 1901 paper hosted at
webdocs.cs.ualberta.ca, and AMS's "Solving Nim" feature column) that:
Bouton published the complete theory in 1901 in the Annals of Mathematics;
the nim-sum of heap sizes is their bitwise XOR; in normal-play Nim the
player to move wins iff the nim-sum is nonzero, and the winning strategy is
always to move to a position with nim-sum zero. The worked example
(heaps of 3, 4, 5; nim-sum = 3⊕4⊕5 = 2; winning move is to reduce the
3-heap to 1 by removing 2 stones, since 3⊕2=1<3 while 4⊕2=6>4 and
4⊕... fails similarly for the 5-heap) was independently verified by hand
and by script (computed nim-sum and checked which heap reduction restores
it to zero). Direct WebFetch to wikipedia.org was blocked by this
session's network policy, so facts were cross-checked across multiple
independent WebSearch result snippets rather than a single primary-source
page read.

**Assets:**
- `nim.png` (1200x675) — two-panel diagram. Left: the three heaps (3, 4,
  5 stones) drawn as colored dots with a one-line rule reminder. Right: a
  binary table showing each heap's 3-bit binary form, the column-wise XOR
  ("nim-sum" = 2, nonzero), and the resulting winning move (reduce the
  3-heap to 1).
- `nim.gif` (600x338, 12fps requested; Pillow merged duplicate-content
  frames into 12 longer-duration frames, ~8.9s total, ~97KB) included —
  animates the full optimal-play sequence for heaps (3,4,5): the "losing"
  side makes an arbitrary move each turn (highlighted heap outlined in
  gold) and the "winning" side always restores the nim-sum to zero, until
  the last stone is taken. In-frame captions name whose move it is and
  show the live nim-sum, so the GIF is self-explanatory without the
  surrounding post text.
