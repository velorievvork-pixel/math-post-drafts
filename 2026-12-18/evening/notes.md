# Evening post — 2026-12-18

**Topic:** Recamán's sequence (OEIS A005132). Defined by a(0) = 0, and for
n > 0: a(n) = a(n-1) - n if that value is non-negative and not already in
the sequence, otherwise a(n) = a(n-1) + n. Sent to Neil Sloane in 1991 by
Colombian mathematician Bernardo Recamán Santos; the "Recamán" name was
given by Sloane, not Recamán himself. Sloane originally conjectured every
non-negative integer eventually appears in the sequence, but later
withdrew that conjecture as unproven/uncertain — it remains open.
Visualized as alternating semicircular arcs above/below a number line
connecting consecutive terms (blue = subtract, orange = add); the shape
has also been sonified (turned into audio) by others online.

**Not a repeat:** grepped every `**Topic:**` line across the repo's full
history (2026-09-10 through 2026-12-16, ~190+ post folders) — Recamán's
sequence was never used. Also note: this is the first draft for
2026-12-18; there is no 2026-12-18/morning folder, and 2026-12-17 has no
folder at all (the routine appears to have missed a run) — flagged to the
user separately.

Static PNG: `recaman_sequence.png` — first 70 terms as alternating
semicircle arcs over a number line, color-coded by subtract (blue) vs.
add (orange), with the recurrence formula captioned below the title.

GIF: `recaman_sequence.gif` — included. 5s, 10fps, 600x338, ~320KB.
Draws the first 30 arcs one at a time with a per-step caption showing the
arithmetic (e.g. "n=11: a(n) = 11 + 11 = 22"), ending on a held frame
captioned "Open question: does every number eventually appear?"

Sources checked: OEIS A005132 and OEIS wiki "Recamán's sequence"
(https://oeis.org/A005132, https://oeis.org/wiki/Recam%C3%A1n's_sequence);
MathWorld "Recamán's Sequence"; Wikipedia "Recamán's sequence" —
corroborated the recurrence, the 1991 Recamán→Sloane correspondence, and
that the "every integer appears" claim is an open conjecture (withdrawn
by Sloane, not proven).
