# Evening post — 2026-12-22

**Topic:** The St. Petersburg Paradox. A gamble: flip a fair coin
repeatedly until it lands heads; if that takes n flips, you win $2ⁿ. The
expected value of the game is infinite (each of the infinitely many
outcomes contributes exactly $1 to the sum, since P(heads on flip n) =
1/2ⁿ and the payout is $2ⁿ), yet in practice almost nobody is willing to
pay more than a modest sum to play — the "paradox." The problem was
posed by Nicolas Bernoulli in a letter to Pierre Rémond de Montmort
dated Basel, 9 September 1713 (their correspondence continued through
1716 and 1728). Daniel Bernoulli published the resolution in 1738 in
the Commentarii Academiae Scientiarum Imperialis Petropolitanae
("Papers of the Imperial Academy of Sciences in St. Petersburg" — hence
the paradox's name), arguing that the *utility* of money is not linear
in the amount but grows roughly logarithmically (diminishing marginal
utility), so the gamble's expected *utility* is finite even though its
expected *monetary value* is infinite. This founded expected-utility
theory, a cornerstone of modern economics and decision theory. Sources
differ on whether Nicolas was Daniel's cousin or brother, so the post
avoids asserting the exact family relation.

**Not a repeat:** checked every `**Topic:**` line across the repo's
full history (2026-09-10 through 2026-12-22 morning, 200 prior posts)
for "Petersburg" / "Bernoulli" — two prior posts mention "St.
Petersburg" only in passing (one about the Basel problem referencing
the St. Petersburg Academy where it was first solved; one listing it
among several expected-value puzzles in a "not a repeat" checklist), but
neither made the St. Petersburg Paradox itself the topic. Distinct from
today's morning post (the Wobbly Table Theorem / IVT).

**Accuracy check:** Verified via WebSearch against the Stanford
Encyclopedia of Philosophy's "The St. Petersburg Paradox" entry
(multiple archived editions, plato.stanford.edu/entries/paradox-stpetersburg)
and the Pulskamp translation of the original Bernoulli–Montmort
correspondence (gtfp.cs.rhul.ac.uk/pulskamp/NBernoulli/correspondence_petersburg_game.pdf)
for: the 1713 date and addressee of Nicolas Bernoulli's letter, the
coin-flip/payout formula, why the expected value diverges, and Daniel
Bernoulli's 1738 logarithmic-utility resolution and its publication
venue (the source of the "St. Petersburg" name). Direct WebFetch of
plato.stanford.edu was blocked by this sandbox's network policy, so
facts were cross-checked across independent WebSearch result snippets
rather than a single primary-source page read. The divergence
visualized in the images (each term contributing exactly $1, running
sum growing without bound) was independently computed in this session
with a Python/numpy script, not asserted from memory.

**Assets:**
- `st_petersburg_paradox.png` (1200x675) — two-panel diagram. Left: bar
  chart of P(heads on flip n) = 1/2ⁿ (log scale) overlaid with a line
  for payout = $2ⁿ (log scale), showing the two curves cross so every
  term contributes the same $1. Right: the running partial sum of the
  expected value climbing linearly without bound across 14 terms,
  labeled "E[payout] = ∞", with a shaded band showing roughly what
  people actually pay to play in practice.
- `st_petersburg_paradox.gif` (600x338, 8fps, 25 unique frames / 4.5s
  total with a held final frame) included — animates 25 simulated
  games resolving one at a time (coin flips shown as T/H tokens, most
  recent flips visible), with a running "average payout so far" ticking
  upward, ending held on a caption noting the average never stops
  climbing even though nobody would pay $1,000 to play.
