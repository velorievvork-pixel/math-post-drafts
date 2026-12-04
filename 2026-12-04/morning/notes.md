# Morning post — 2026-12-04

**Topic:** Parrondo's Paradox. Discovered by physicist Juan Parrondo in
1996 and formalized by Gregory Harmer and Derek Abbott in their 1999
Nature paper "Losing strategies can win by Parrondo's paradox" (Nature
402, p.864, DOI 10.1038/47220): two gambling games that are each losing
on their own can be combined — by alternating between them — into a
winning game. Classic coin-flip version: Game A is a single biased coin
with win probability p_A = 1/2 − ε. Game B uses two coins depending on
the player's current capital modulo 3: if capital is a multiple of 3,
use a bad coin (p = 1/10 − ε); otherwise use a good coin (p = 3/4 − ε).
With ε = 0.005 and M = 3 (Parrondo's and Harmer/Abbott's original
parameters), both A and B are losing games played alone, yet randomly
alternating between them produces a game whose expected capital trends
upward over time. The effect arises because Game B's win probability is
coupled to the player's capital, which Game A perturbs — so A and B
cannot be treated as independent, and mixing them changes the
distribution over capital states that Game B "sees." The result was
inspired by/modeled on a flashing Brownian ratchet and has since been
applied as a toy model in physics, biology, and economics (though it
doesn't translate into a practical casino-beating strategy).

**Not a repeat:** Grepped every `**Topic:**` line across the full repo
history (2026-09-10 through 2026-12-03, ~100+ prior posts). Nothing on
Parrondo's paradox, "losing games combine to win," or flashing
ratchets has been covered before. Distinct from other probability
topics already used (Monty Hall, Birthday Paradox, Simpson's Paradox,
Buffon's Needle, Bertrand's Paradox, Efron's Dice, Benford's Law, 100
Prisoners, Secretary Problem).

**Accuracy check:** Verified via WebSearch across Wikipedia's
"Parrondo's paradox" summary, the Harmer & Abbott Nature 402 (1999)
citation/DOI, and a follow-up search confirming the exact original
parameter values (p_A = 1/2−ε, p_B1 = 1/10−ε, p_B2 = p_B3 = 3/4−ε,
ε = 0.005, M = 3) attributed to Parrondo's original choice and used in
Harmer & Abbott's analysis. Direct WebFetch to en.wikipedia.org was
blocked by this session's network policy — facts relied on WebSearch
result snippets, cross-checked across independent sources (Wikipedia,
Nature/IDEAS RePEc bibliographic record, Science News coverage).

**Assets:** static PNG (`parrondos_paradox.png`, 1200x675) — line plot
(averaged over 400 simulated players) of cumulative capital over 600
coin tosses for Game A alone (losing, red), Game B alone (losing,
yellow), and a 50/50 random mix of A and B each toss (winning, teal),
using the exact classic parameters above, with the game rules captioned
on the chart. Animated GIF (`parrondos_paradox.gif`, 600x338, 12fps,
~6.5s, ~487KB) included — the three lines draw in over time with an
in-frame caption that progresses from "two losing games drift downward"
to "mixing them makes capital climb" to "Losing + losing = winning.
Parrondo, 1996."
