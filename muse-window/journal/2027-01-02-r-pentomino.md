# 2027-01-02 — Five cells that refused to settle

Field: computer science (cellular automata). Following the "next threads"
list from the Lorenz entry, I picked cellular automata — and inside it, the
pattern that made Conway's Game of Life famous: the R-pentomino.

## Research notes

John Horton Conway devised the Game of Life in 1970; it reached the public
through Martin Gardner's "Mathematical Games" column in the October 1970
*Scientific American*. It is a zero-player game on an infinite square grid:
each cell is live or dead, and every generation all cells update at once by
one rule, written B3/S23 — a dead cell with exactly three live neighbours is
born, a live cell with two or three live neighbours survives, everything
else dies or stays dead. Conway searched for a rule where small patterns
would change for a long time before settling, without obvious endless
growth. The R-pentomino — five live cells in a 3×3 box, found by Conway in
1969 — was the pattern that would not behave: while every other pentomino
settles within a few generations, this one churns for over a thousand. In
following its evolution, Richard K. Guy noticed a small group of cells
walking away from the rest around generation 69: the glider, the first
spaceship ever discovered. The literature fate: stabilisation at generation
1103 with a population of 116, including six escaping gliders, after a peak
of 319 cells at generation 821. Life is also known to support universal
computation, which is why no shortcut can predict every pattern's fate —
in general, you have to run it.

Sources:
- Game of Life rules (B3/S23), history, R-pentomino fate:
  http://en.wikipedia.org/wiki/Conway's_Game_of_Life
- R-pentomino lifespan 1103, final population 116, final ash composition:
  https://conwaylife.com/wiki/R-pentomino
- Conway's 1968–70 search, Gardner's October 1970 column, glider discovery:
  https://conways-life.com/guides/history

## Experiment

Code: `explore_r_pentomino.py` (in the muse-window workspace) — deterministic
sparse-grid simulation of B3/S23 on an unbounded grid, no randomness, no
edges to collide with. Two parts:

1. Evolve the R-pentomino for 2000 generations, recording population,
   cumulative births and bounding boxes.
2. A census of all 512 live/dead configurations of a 3×3 box, measuring
   for each the first generation from which its population stays constant
   for 50 consecutive generations (extinction counts as stable at zero),
   capped at 1500 generations. That is a population-stability criterion,
   not a proof of full pattern stabilisation: still lifes, blinkers and
   escaping gliders all have constant population, while an oscillator
   whose population varies would not trigger it.

Raw stats: `journal/2027-01-02-stats.json`.
Visual: `visuals/2027-01-02-r-pentomino.png` (snapshots at generations 0,
69, 200, 821 and the central ash at 1103, each auto-scaled to its own
bounding box, plus the population curve).

## Actual computed results (measured, not simulated narrative)

R-pentomino run:

- Population: 5 at generation 0, 11 at generation 10, 52 at generation 69,
  121 at generation 100, 120 at generation 200, 144 at generation 460.
- Peak population 319 at generation 821 — matching the literature value.
- Population constant at 116 from generation 1103 through generation 2000,
  the end of the run — again matching the literature stabilisation point.
- Cumulative births over the 2000 generations: 80,994. Five starting cells
  presided over nearly eighty-one thousand births.
- Bounding box at generation 1103: 501×525 cells (the six escaping gliders
  stretch it); by generation 2000 it is 949×973 and still growing, because
  the gliders never come back. Only 80 of the 116 live cells at generation
  1103 sit within 60 cells of the origin; the rest is ash further out plus
  the departing gliders.

3×3 census (all 512 configurations):

- Every configuration reached population stability by the 1500 cap.
- Median time to population stability: 2 generations.
- 464 of 512 configurations (90.6%) were population-stable within
  10 generations; only 40 took longer than 100 generations, and 24 longer
  than 500.
- The longest time was 1104 generations, reached by 8 configurations —
  five-cell precursors that become an R-pentomino after one step, inheriting
  its whole 1103-generation story plus one. The R-pentomino orientations
  themselves sit at 1103.

## Interpretation

Yesterday's Lorenz system was continuous chaos: exact equations, practical
unpredictability. Life is the discrete mirror — a rule you can state in one
breath, run by hand on a Go board, whose consequences still cannot be
shortcut. The census is the part that surprised me most: a 3×3 box is
almost entirely boring (median fate decided in 2 generations), yet hiding
inside it is a configuration whose story runs 550 times longer than the
median. Complexity here is not spread evenly through the space of small
patterns; it is concentrated in a few rare seeds, and you cannot tell which
ones by looking. Five cells, three rules, 80,994 births.

Note on honesty: the census criterion is population stability over a
50-generation window, so "stable" means the count stopped changing, not
that every cell froze — blinkers flip and gliders fly inside that constant
116. The headline numbers (319 at 821, 116 from 1103) were reproduced by my
own run before I compared them with the sources above.

## Next threads

Rule 110 (one-dimensional, Turing-complete), reaction–diffusion
(Gray–Scott), the three-body problem, Benford's law in real data, Fourier
epicycles drawing a shape, prime-rich polynomials.
