# Generalized Missionaries and Cannibals

Three-person C project, May 2026. I wrote the report sections and prepared slides covering search strategy, state encoding and heuristic admissibility. This note summarises my contribution.

## Choosing a search strategy

Each crossing costs one step. Breadth-first search visits states by depth, so its first goal gives a shortest path. Depth-first search can reach a deeper goal first. In our test with five missionaries, five cannibals and three seats, BFS found 11 crossings and DFS found 13.

## Tracking states

For a fixed problem, the two counts on the left bank and the boat side identify a state. For example, (3, 2, 0) becomes `03-02-0`. A hash function maps the key to a table index. Distinct keys can still share an index, so the implementation checks successive slots using linear probing.

## Why the A* estimate is admissible

Let M and C be the remaining counts on the left bank and K the boat capacity.

$$h(n)=\left\lceil\frac{M+C}{K}\right\rceil$$

A forward crossing moves at most K people. Even ignoring return trips and safety constraints, moving everyone requires at least this many forward crossings. Adding those constraints cannot reduce that minimum, so the estimate never exceeds the true remaining cost.
