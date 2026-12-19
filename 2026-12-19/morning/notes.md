# Morning post — 2026-12-19

**Topic:** The Knight's Tour. A sequence of knight moves on a chessboard
that visits every one of the 64 squares exactly once. Earliest known
reference is 9th-century India, where a knight's-tour pattern on a
half-board appears as a poetic figure in Rudrata's Sanskrit text
*Kavyalankara*. Leonhard Euler gave the first systematic mathematical
analysis in 1759. A *closed* tour (shown here) additionally ends a
knight's-move away from its starting square, so it can be looped
indefinitely; per Wikipedia (citing enumeration work descending from
Wegener/McKay), there are 26,534,728,821,064 distinct directed closed
tours on a standard 8×8 board (about half that many if you don't count
direction, i.e. ~13.27 trillion undirected). In graph theory the problem
is a Hamiltonian-path instance on the graph of legal knight moves — but
unlike the general (NP-hard) Hamiltonian path problem, a valid knight's
tour can actually be found in linear time.

**Not a repeat:** checked every `**Topic:**` line across the repo's full
history (2026-09-10 through 2026-12-18, 190+ prior posts) — the knight's
tour itself was never used, though a related but distinct topic ("God's
Number" for the Rubik's Cube, solved cube positions) appeared on
2026-11-01. No overlap in subject matter.

Static PNG: `knights_tour.png` — a valid closed knight's tour (generated
with Warnsdorf's-rule + backtracking in Python, verified closed) drawn as
a color-gradient path over an 8×8 board, start/end square marked, with
history/count caption below.

GIF: `knights_tour.gif` — included. ~6.3s (64 move-frames at ~12fps plus
a held final frame), 600×338, ~570KB. Traces the knight's path one move
at a time with a live "move N of 64" caption, ending on a held frame
captioned "Closed tour complete: returns to start in one last knight's
move."

Sources checked via WebSearch (no WebFetch access to Wikipedia in this
sandbox — en.wikipedia.org is not on the network allowlist): Wikipedia
"Knight's tour" (via search snippets), Plus Magazine "The knight's tour",
ChessBase "Euler and the Knight's Tour", and a search specifically on the
Rudrata/9th-century/Hamiltonian-path claims — all corroborated the 9th
century origin (Rudrata's *Kavyalankara*), Euler's 1759 analysis, the
Hamiltonian-path framing, and the ~26.5 trillion directed closed tour
count (sources note some disagreement on exact enumeration figures
depending on definition, so the post describes it as "over 26 trillion").
