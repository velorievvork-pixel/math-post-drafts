# Evening post — 2026-12-20

**Topic:** The Sierpiński triangle hidden inside Pascal's triangle. Reduce
every entry of Pascal's triangle mod 2 (odd → mark, even → blank) and the
Sierpiński gasket fractal appears automatically, with no fractal machinery
built in by hand. By Lucas' theorem, C(n,k) is odd exactly when the binary
digits of k are a subset of the binary digits of n (i.e. (k & n) == k),
which gives a one-line bitwise test for marking the odd entries. The
self-similarity follows because, for every n, the first 2^(n+1) rows of
the triangle contain exactly three scaled copies of the first 2^n rows —
taking the limit over all rows yields the fractal.

Sources: standard result discussed in multiple references, including
arXiv:math/0610932 ("Sierpinski's triangle and the Prouhet-Thue-Morse
word") and arXiv:1708.07429 ("Quantum Pascal's Triangle and Sierpinski's
carpet"), plus general combinatorics references (e.g. arXiv:2108.04902).

**GIF included:** yes — rows of Pascal's triangle filling in one at a time
(bitwise-AND test marking odd entries), with title/caption overlay,
revealing the Sierpiński triangle at the end.

**Different topic from this morning's post** (Kakeya needle problem / the
2025 Wang–Zahl proof) — avoids repeating.
