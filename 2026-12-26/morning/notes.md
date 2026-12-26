# Morning post — 2026-12-26

**Topic:** Cantor's diagonal argument (1891). Proof that the real numbers
are a strictly larger infinity than the natural numbers (the counting
numbers 1, 2, 3, ...). Assume the reals in (0,1) could be listed as an
infinite sequence s_1, s_2, s_3, ... Build a new number s* whose n-th digit
is the flip of the n-th digit of s_n. Then s* differs from every s_n in at
least the n-th place, so s* cannot be anywhere on the list — contradicting
the assumption that the list contained all reals. Hence the reals cannot
be put in one-to-one correspondence with the naturals: they are
"uncountable," a strictly bigger flavor of infinity (ℵ_0 vs. a larger
cardinality, often called 𝔠, the cardinality of the continuum). Published
by Georg Cantor in 1891 (a simpler, later proof than his original 1874
uncountability argument); works directly with infinite binary sequences
and is the template later used for Cantor's theorem, Turing's halting
problem, and Gödel's incompleteness theorems.

Static PNG: `cantor_diagonal.png` — a 9x9 grid of binary digits
representing nine example sequences s_1...s_9, with the diagonal cell of
each row highlighted in gold. Below the grid, the flipped diagonal digits
are assembled into the new number s*, with a caption explaining why s*
can never appear on the original list.

GIF: `cantor_diagonal.gif` — included. ~3.7s, 10fps, 600x338. Animates the
diagonal being revealed and flipped one digit at a time (one highlighted
cell per frame, building s* digit by digit beneath the grid), holding on
the completed state with the caption "s* differs from every row — it's
not on the list!"

Sources checked: Wikipedia "Cantor's diagonal argument"
(https://en.wikipedia.org/wiki/Cantor%27s_diagonal_argument) and the
MacTutor History of Mathematics archive biography of Cantor
(https://mathshistory.st-andrews.ac.uk/SH/cantor_sh.pdf), both confirming
the 1891 publication date, the binary-sequence formulation, and that this
is distinct from (and simpler than) Cantor's original 1874 uncountability
proof. Standard and uncontested result in set theory.
