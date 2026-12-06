# Morning post — 2026-12-06

**Topic:** Conway's Game of Life and the glider. John Conway's cellular
automaton was introduced to the public in Martin Gardner's "Mathematical
Games" column in the October 1970 issue of Scientific American. It's a
"zero-player game": you set an initial pattern of on/off cells on a grid,
and four simple neighbor-counting rules determine every subsequent
generation with no further input. The glider — a 5-cell pattern — is the
smallest "spaceship": it returns to its own shape every 4 generations,
shifted diagonally by one cell, so it travels forever. In November 1970,
Bill Gosper's MIT group built the "glider gun," proving patterns can grow
without bound, and the Game of Life has since been shown capable of
universal computation (it can simulate any Turing machine).

**Assets:**
- `game_of_life_glider.png` — static 4-panel diagram showing generations
  0–3 of the glider cycle on a dark grid, with a caption.
- `game_of_life_glider.gif` — animated version (600x338, 12fps, 64 frames,
  ~5.3s) showing the glider gliding diagonally across a toroidal grid,
  with title/caption/generation-counter overlay text. GIF included.

**Sources checked:** Wikipedia "Glider (Conway's Game of Life)" and
"Conway's Game of Life" articles; esolangs.org Game of Life page (citing
Scientific American 223, Oct 1970, pp. 120–123); LifeWiki.
