# Morning post — 2026-12-30

**Topic:** The Game of Hex and the "no draws possible" theorem. Hex was
invented by Danish mathematician/poet Piet Hein in 1942 and independently
rediscovered by John Nash around 1948–49 at Princeton (it was briefly
called "Nash" or "John" there). The Hex Theorem states that any fully
filled Hex board has exactly one winning connection — a draw is
mathematically impossible — and this result is equivalent to Brouwer's
Fixed-Point Theorem (shown by David Gale). Separately, Nash gave a
non-constructive "strategy-stealing" argument proving the first player
always has a winning strategy on any board size, even though no explicit
winning strategy is known for large boards.

Image: a randomly-colored 9×9 Hex board rendered with matplotlib, with
the actual winning chain (found via BFS over hex adjacency) highlighted
in gold, demonstrating the theorem live on a random fill-in.

GIF included: yes — a ~8s animated version fills the same board
cell-by-cell and then highlights the winning chain with a pulsing glow.

Sources consulted: Wikipedia "Hex (board game)"; cut-the-knot.org "Hex
Can't End in a Draw".
