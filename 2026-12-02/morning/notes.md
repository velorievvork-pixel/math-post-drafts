# Morning post — 2026-12-02

**Topic:** The Four Color Theorem. Every map drawn on a flat plane (or
sphere) — no matter how many countries or how weirdly shaped their
borders — can be colored using only four colors so that no two regions
sharing a border get the same color. First conjectured in 1852 (Francis
Guthrie, coloring a map of English counties), it resisted proof for over
a century. In June 1976, Kenneth Appel and Wolfgang Haken at the
University of Illinois finally proved it — but their proof relied on a
computer checking roughly 1,936 "unavoidable" reducible configurations
(often cited loosely as a billion-case check), making it the first major
theorem proved with essential computer assistance, which was
controversial at the time since no human could check it by hand. A
simplified version (~600 configurations) was given by Robertson, Sanders,
Seymour, and Thomas in 1997. In 2005, Georges Gonthier fully formally
verified the theorem using the Coq proof assistant, removing any reliance
on trusting the original custom-written verification code.

Sources checked via web search: Wikipedia "Four color theorem"; Illinois
Dept. of Math history pages (Appel & Haken slides, Wilson slides);
arXiv:0905.3713 "A formal proof of the four color theorem" (Gonthier).

**Assets:** static PNG (`four_color_theorem.png`, 1800x1012) — left panel
shows a planar map of 8 irregular polygonal "countries" colored with only
4 colors; right panel shows the equivalent abstraction as a graph (one
node per region, edges for shared borders), same 4-coloring. Animated GIF
(`four_color_theorem.gif`, 600x338, 12fps, ~5.9s, ~76KB) included —
animates the same map being colored in region-by-region, with a captioned
caption showing progress, ending on "4 colors. Always enough."
