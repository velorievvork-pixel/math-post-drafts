# Evening post — 2026-12-26

**Topic:** The Monty Hall problem. A game-show contestant picks one of
three doors (one hides a car, two hide goats). After the pick, the host
(who knows what's behind each door) opens a different door, always
revealing a goat, then offers the contestant the chance to switch to the
remaining unopened door. The counterintuitive but well-established result:
switching wins the car with probability 2/3, while staying wins with only
1/3. Intuition: the contestant's first pick is wrong 2/3 of the time; when
it's wrong, the host's forced reveal means the *other* unopened door must
hide the car, so switching converts that 2/3 chance of an initially-wrong
pick directly into a 2/3 chance of winning by switching. Named after
longtime "Let's Make a Deal" host Monty Hall; the problem became famous
after Marilyn vos Savant's 1990 Parade column answer ("switch") provoked
widespread public disagreement, including from professional
mathematicians, before being settled decisively by probability theory and
simulation. Different topic from this morning's post (Cantor's diagonal
argument), per the avoid-repeats check.

Static PNG: `monty_hall.png` — left panel: a three-door diagram (pick
Door 1, host reveals a goat behind Door 2, switching target Door 3 marked
as the car), with an arrow showing the switch; right panel: a bar chart
comparing P(win | stay) = 1/3 vs P(win | switch) = 2/3.

GIF: `monty_hall.gif` — included. ~5.8s, 12fps, 600x338. A live-updating
line chart simulating 400 random games, plotting the running win rate for
"stay" and "switch" strategies as more games are simulated, converging to
the dashed 1/3 and 2/3 reference lines, holding on a final caption
("Switching wins the car twice as often!").

Sources checked: Wikipedia "Monty Hall problem"
(https://en.wikipedia.org/wiki/Monty_Hall_problem) confirming the 2/3
vs 1/3 result under the standard assumptions (host always opens a
losing door the contestant didn't pick, and always offers the switch);
Scientific American, "See Why Everyone Gets the Monty Hall Puzzle Wrong"
(https://www.scientificamerican.com/article/why-almost-everyone-gets-the-monty-hall-probability-puzzle-wrong/)
and Baeldung's formal-methods writeup
(https://www.baeldung.com/cs/monty-hall-problem), both corroborating the
math and the history (vos Savant's 1990 column). Long-settled, uncontested
result in probability theory — no reliance on any of the unverified
AI-assisted proof claims (Riemann hypothesis, abc conjecture) currently
circulating in math news this week.
