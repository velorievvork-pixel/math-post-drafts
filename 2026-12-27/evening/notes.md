# Evening post — 2026-12-27

**Topic:** Braess's Paradox. Discovered by German mathematician Dietrich
Braess in 1968 (published "Über ein Paradoxon aus der Verkehrsplanung").
In a network where selfish agents choose routes to minimize their own
travel time (Nash/Wardrop equilibrium), adding a new edge/road to the
network can *increase* every agent's travel time at the new equilibrium,
even though no existing option got worse. Classic textbook numeric
example (Easley & Kleinberg, "Networks, Crowds, and Markets"; also
covered by Roughgarden's "price of anarchy" work): 4,000 drivers from S
to T via two routes S-A-T and S-B-T, with one "congestion-sensitive" leg
(time = flow/100) and one "constant" leg (time = 45) on each route.
Equilibrium splits drivers 2,000/2,000, giving 65 minutes each. Adding a
free/instant shortcut edge A->B makes S->A->B->T the dominant strategy
for everyone; at the new equilibrium all 4,000 drivers take it, giving
4000/100 + 0 + 4000/100 = 80 minutes — worse for all, despite the
"free" new road. Real-world analogue (in reverse): NYC closed 42nd
Street in Manhattan for Earth Day 1990 (decision by transportation
commissioner Lucius J. Riccio) and congestion in the area *improved*
rather than worsening, consistent with Braess's paradox running in
reverse when a road is removed. Seoul's Cheonggyecheon highway removal
is a similarly cited (though more complex) real case. Sources:
Wikipedia ("Braess's paradox"), Wolfram MathWorld ("Braess's Paradox"),
Brilliant.org wiki ("Braess' Paradox"), and secondary coverage of the
Easley–Kleinberg textbook example (via WebSearch), cross-checked for the
65→80 minute figures.

**Not a repeat:** grepped every `**Topic:**` line across the repo's
full history (Sept 2026 – today); only a single incidental mention of
"Banach–Tarski" existed from 2026-10-17, unrelated to this topic.
Braess's Paradox itself has never been the main topic.

**GIF included:** Yes — a ~6s animation (braess_paradox.gif, 600x338,
72 frames @ 12fps, ~384KB) showing cars flowing along the two original
routes, a shortcut edge growing in, all cars rerouting onto it, and an
on-screen travel-time counter climbing from 65 to 80 minutes, with
captions.

**Static image:** braess_paradox.png — two-panel before/after network
diagram (dark theme) with edge cost labels, flow highlighting, and the
65 → 80 minute equilibrium travel times, plus a one-line note on the
real-world NYC 42nd Street example.
