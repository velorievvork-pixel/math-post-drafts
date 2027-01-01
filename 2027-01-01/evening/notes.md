# Evening post — 2027-01-01

**Topic:** The Traveling Salesman Problem (TSP). Given n cities and the
distances between them, find the shortest possible route that visits every
city exactly once and returns to the start. It's the classic example of an
NP-hard problem (via Karp's 1972 proof that the related Hamiltonian cycle
problem is NP-complete): with n cities there are (n-1)!/2 distinct tours,
so brute force is hopeless past a small n. Nicos Christofides' 1976
algorithm guarantees a tour at most 1.5x the optimal length for
"metric" instances (distances obey the triangle inequality) by combining a
minimum spanning tree with a matching on odd-degree vertices — and this
1.5x bound stood as the best known guarantee for 44 years. In July 2020,
Anna Karlin, Nathan Klein, and Shayan Oveis Gharan finally published a
randomized algorithm beating it, guaranteeing (1.5 - epsilon) for some
epsilon > 10^-36 — an almost comically tiny improvement, but the first
proof that Christofides' bound was not the final word.

**Not a repeat:** grepped every `**Topic:**` line across the full repo
history (2026-09-10 through 2026-12-31 evening, 218 prior posts). No
match for "traveling salesman", "travelling salesman", "Christofides",
"Karlin", "Klein", or "Oveis Gharan" anywhere. The P vs NP problem
(covered once, in the abstract) and Karp's NP-completeness work are
related but distinct from this specific, concrete optimization problem
and its 2020 approximation-ratio breakthrough. No morning post existed
for today (2027-01-01) at the time of this run, so there was no
same-day morning topic to avoid.

**Accuracy check:** Verified via WebSearch (search snippets from
lecture notes at cl.cam.ac.uk and courses.grainger.illinois.edu, the AMS
"Sales and Chips" feature column, and arXiv abstracts) that: TSP's
origins trace to an 1832 German traveling-salesman handbook; Karp's 1972
NP-completeness result implies TSP is NP-hard; Christofides published
his 3/2-approximation algorithm in a 1976 CMU technical report (combining
a minimum spanning tree with minimum-weight matching on odd-degree
vertices); and Karlin, Klein & Oveis Gharan's paper (arXiv:2007.01409,
submitted July 2, 2020, later published in Operations Research 2024)
gives a randomized (3/2 - epsilon)-approximation with epsilon > 10^-36,
the first improvement on Christofides' ratio for general metric TSP.
The (n-1)!/2 tour-count formula and the nearest-neighbor/2-opt
algorithm behavior shown in the graphics were verified directly by
running the code (Python), not just cited.

**Static image:** `traveling_salesman.png` (1200x675, dark theme) — left
column: two stacked panels showing the same 16-city instance, top with a
random starting tour full of crossing edges (length 8.78), bottom with
the tour after repeated 2-opt "uncrossing" swaps (length 3.78, 57%
shorter). Right panel: text explaining the problem, the (n-1)!/2 =
653+ billion tour count for n=16, Karp's NP-hardness result, and the
Christofides-1976-to-2020-breakthrough story.

**GIF included:** Yes — `traveling_salesman.gif` (600x338, 12fps, 24
saved frames after Pillow's duration-preserving dedup, ~7.35s total,
~212KB). Animates the same instance's 2-opt local search live: starts on
the crossed random tour (red), steps through each successive edge-swap
that removes a crossing (gold, with the tour length updating each step),
and ends locked on the uncrossed, locally-optimal tour (teal), captioned
"No more crossings — locally optimal."

**Sources:** Cambridge Computer Laboratory "Advanced Algorithms" lecture
notes (cl.cam.ac.uk); UIUC CS598 lecture notes on approximation
algorithms; AMS "Sales and Chips" feature column
(ams.org/publicoutreach/feature-column/tsp); arXiv:2007.01409 ("A
(Slightly) Improved Approximation Algorithm for Metric TSP").
