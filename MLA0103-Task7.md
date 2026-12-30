# MLA0103 Slot A Assignment 1 – Task 7: Informed Search and Heuristics

Department of Artificial Intelligence and Data Science  
A M RAKESH | 192424393 | B.Tech AIDS (3rd Year) | SIMATS | 30-12-2026

## 1. From blind to informed search

Informed search uses a heuristic function h(n), an estimate of the cheapest cost from node n to the goal, to order the frontier toward promising nodes. The hospital robot has exactly the raw material for such an estimate: a floor plan, so straight-line or corridor distance to the ward is known even when crowd and lift delays are not. This task uses the same worked graph as Task 6 — start S, goal G, optimal path S-C-F-G with cost 9 — so every improvement over blind search is measurable on identical data. The heuristic values are h(S)=8, h(A)=7, h(B)=5, h(C)=4, h(D)=6, h(E)=3, h(F)=1, h(G)=0.

| Node | h(n) | True remaining cost h*(n) | Admissible? h ≤ h* |
|---|---|---|---|
| S | 8 | 9 (S-C-F-G) | Yes |
| A | 7 | 10 (A-E-G) | Yes |
| B | 5 | 6 (B-E-G) | Yes |
| C | 4 | 5 (C-F-G) | Yes |
| D | 6 | 9 (D-G) | Yes |
| E | 3 | 4 (E-G) | Yes |
| F | 1 | 2 (F-G) | Yes |
| G | 0 | 0 | Yes |

The heuristic is admissible — it never overestimates the true remaining cost — and also consistent (monotone): for every edge u→v with cost c, h(u) ≤ c + h(v). Checking the tight cases: h(S)=8 ≤ 4+h(C)=8; h(B)=5 ≤ 2+h(E)=5; h(C)=4 ≤ 3+h(F)=4; h(F)=1 ≤ 2+h(G)=2; all other edges hold with slack. Consistency implies admissibility and guarantees that f-values along any path never decrease, so graph-search A* never needs to re-expand a closed node. In hospital terms, admissibility is the promise that the map-based estimate never claims the ward is farther than it truly is; an overestimating heuristic would be like a signpost that lies, and optimality would be lost.

## 2. Greedy best-first search

Greedy best-first search expands the node with the smallest h(n) only, ignoring cost already spent g(n). Trace: expand S (h=8), generating A(7), B(5), C(4); expand C(4), generating F(1), G(0); expand G(0) and return S-C-G, cost 12 after expanding just three nodes. It is the fastest trace in Tasks 6–7 and it is wrong by 3 cost units (33% over optimal), because h(G)=0 made the expensive direct edge C-G look irresistible while the cheaper F route, whose first step has h(F)=1, was never explored. Greedy search is neither complete in infinite spaces with loops (graph version is complete on finite graphs) nor optimal. Its hospital analogue is a robot that always heads for the corridor that looks closest to the ward on the map and discovers too late that it leads to a slow lift lobby. Speed of search is worthless if the route found wastes the deadline margin it was meant to protect.

## 3. A* search

A* expands by f(n) = g(n) + h(n), the estimated total cost of a solution through n. With an admissible heuristic, tree-search A* is optimal; with a consistent heuristic, graph-search A* is optimal and expands each node at most once. Worked trace, showing (node, g, h, f) at expansion: S(0,8,8) generates A(2,7,9), B(5,5,10), C(4,4,8); expand C(4,4,8), generating F(7,1,8), G(12,0,12); expand F(7,1,8), improving G to (9,0,9); now the frontier holds A f=9, G f=9, B f=10; the alphabetical tie-break expands A next (generating D f=11, E f=11, neither competitive), then G is expanded, returning S-C-F-G, cost 9 — optimal. A* expanded only 5 nodes (S, C, F, A, G) against UCS's 8 on the same graph, because h steered it away from the A and B branches whose f-values (9 and 10) could not beat the solution being built. That is the entire value of information: same guarantee as UCS, half the expansions here, and typically far larger savings on a hospital-sized graph.

Two analytical facts complete the picture. First, A* expands every node with f(n) < C* and no node with f(n) > C*, so its efficiency depends on heuristic accuracy: with h = 0 it degenerates to UCS, and with h = h* (perfect) it expands only nodes on an optimal path. Second, weighted A*, f(n) = g(n) + W·h(n) with W > 1, trades optimality for speed with a bounded error: the returned cost is at most W × C*. With W = 1.5 on this graph the bound is 13.5, and in practice weighted A* would still find 9 or 12 quickly. For an urgent hospital delivery, a bounded-suboptimal route found immediately can be rationally preferable to an optimal route found late — provided the bound is stated and the deadline check uses it.

## 4. Heuristic design for the hospital

- Straight-line (Euclidean) distance to the ward divided by maximum speed: admissible for time, because no route is shorter than the straight line and no motion exceeds the speed cap.
- Manhattan distance on a grid-like floor plan: admissible and usually tighter than Euclidean where corridors run orthogonally.
- Relaxed-problem heuristics: ignore people, doors and lift waits and solve the empty-hospital routing exactly; the relaxed optimum never exceeds the true cost, so it is admissible by construction.
- Pattern databases / landmark heuristics: precompute exact costs from landmark junctions to all nodes; admissible and strong, at the price of memory and precomputation when the floor plan changes.
The governing principle is dominance: of two admissible heuristics, the one with larger values everywhere (closer to h*) expands fewer or equal nodes. But a heuristic must also be cheap to compute per node; an expensive h that saves expansions yet costs more time than it saves is a net loss for a robot deciding in real time. Effective branching factor b* is the standard summary: if A* expands N nodes to depth d, b* solves N = 1 + b* + … + b*d; a good hospital heuristic should drive b* close to 1, meaning search proceeds almost straight to the ward.

## 5. Memory-bounded informed search: RBFS and SMA*

A*'s weakness is memory: the frontier can grow exponentially, which matters on an embedded robot computer. Recursive best-first search (RBFS) mimics A* with linear memory by keeping, for each node on the current path, the f-value of the best alternative sibling (the backed-up f-limit). When the current subtree's f exceeds that limit, RBFS backtracks and switches to the alternative, regenerating forgotten nodes if it later returns. On the worked graph RBFS would descend S-C-F-G directly, since f stays at 8, 8, 8, 9 along that path and never exceeds the alternatives A(9) and B(10) — optimal, with O(d) memory. Its cost is re-expansion: with a weak heuristic it can thrash between subtrees, regenerating nodes many times.

SMA* (simplified memory-bounded A*) uses all memory available: it expands best-f nodes like A*, and when memory fills it drops the worst leaf, backing its f-value up to its parent so the forgotten subtree can be regenerated if it later looks best. SMA* is complete if memory can hold the shallowest solution path, and optimal if it can hold the shallowest optimal path; with too little memory it may still find a solution but lose optimality, and in pathological cases it can oscillate. For the hospital robot the practical reading is: use A* on the corridor graph (hundreds of nodes, trivial memory), reserve SMA*/RBFS thinking for finer state spaces — for example, time-expanded planning with lift states — where the frontier could genuinely explode.

## 5.1 Why admissibility and consistency give optimality

The optimality proof is short and worth stating. Suppose A* with admissible h were about to expand a suboptimal goal G2 with g(G2) = C2 > C*. Consider an optimal path; somewhere on it sits a frontier node n that has been generated with optimal g(n) (initially S itself). For that node, f(n) = g(n) + h(n) ≤ g(n) + h*(n) = C*, because admissibility gives h(n) ≤ h*(n) and g(n) + h*(n) is the optimal total. So the frontier always contains a node with f ≤ C* < C2 = f(G2), and A* expands minimum f first — therefore G2 can never be expanded before that node, contradiction. Hence the first goal expanded has cost C*. Consistency strengthens this for graph search: h(u) ≤ c(u,v) + h(v) rearranges to g(u) + h(u) ≤ g(u) + c(u,v) + h(v), i.e. f never decreases along a path, so the first expansion of any state is via its cheapest path and closed nodes never reopen. Without consistency, an admissible-but-inconsistent heuristic can force re-expansions; the worked heuristic here was checked edge by edge precisely to avoid that.

The contour picture follows: A* expands all nodes with f < C*, some with f = C*, none with f > C*. On the worked graph C* = 9, and indeed the expanded nodes S(8), C(8), F(8), A(9), G(9) all satisfy f ≤ 9, while B(10), D(11) and E(11) were never expanded. UCS, by contrast, expands the g-contour g < 9, which includes B, D and E. A better heuristic shrinks the f-contour toward the optimal path itself; a perfect heuristic h = h* gives f = C* exactly on optimal-path nodes and f > C* elsewhere, so A* walks straight to the goal. Effective branching factor quantifies this on real problems: if A* expands N = 5 nodes to solution depth d = 3 here, b* solves 5 = 1 + b* + b*2 + b*3, giving b* ≈ 1.28 — far below the raw branching factor 3, and the standard evidence that a heuristic is doing real work.

## 5.2 Weighted A* and RBFS on the worked graph

With W = 1.5, fW(n) = g(n) + 1.5h(n): S scores 12; successors A = 2+10.5 = 12.5, B = 5+7.5 = 12.5, C = 4+6 = 10; expand C, generating F = 7+1.5 = 8.5 and G = 12; expand F, improving G to 9; expand G and return the optimal 9 anyway, within the guaranteed bound 1.5 × 9 = 13.5. Weighted A* often returns optimal or near-optimal routes much faster on large graphs; the bound is what makes the trade honest for an urgent delivery, because the deadline check can be run against 13.5-style worst case rather than hope. RBFS on this graph descends S-C-F, keeping the best alternative f-limit at each level — at S the alternative is A with f = 9; at C the alternative is G with f = 12; F's child G has f = 9, below every limit, so no backtracking occurs and memory stays O(d). Thrash would appear only if the heuristic misled RBFS into a subtree whose f kept rising past its limit, forcing repeated regeneration — the known price of linear memory.

| Strategy | Expands by | Complete | Optimal | Expanded here / result |
|---|---|---|---|---|
| Greedy best-first | h(n) | Finite graphs only | No | 3 nodes, cost 12 |
| A* (admissible h) | g(n)+h(n) | Yes | Yes | 4 nodes, cost 9 |
| Weighted A* (W=1.5) | g(n)+1.5h(n) | Yes | Within 1.5×C* | Few nodes, cost ≤ 13.5 bound |
| RBFS | f with backed-up limit | Yes | Yes (admissible h) | Path only in memory, cost 9 |
| SMA* | f, bounded memory | If path fits | If optimal path fits | A*-like until memory fills |

## 6. Conclusion

Informed search converts map knowledge into efficiency without surrendering guarantees — if the heuristic is admissible. Greedy search shows the danger of using h alone (cost 12 in 3 expansions); A* shows the correct combination f = g + h (optimal cost 9 in 5 expansions, half of UCS); weighted A*, RBFS and SMA* show the controlled ways to trade optimality or memory when the robot's time and hardware demand it. For the hospital agent, A* over the corridor graph with a distance-based admissible heuristic is the default planner, integrated with the agent architecture in Task 8.

## References

• Russell, S. and Norvig, P., Artificial Intelligence: A Modern Approach, 4th ed., Pearson, 2021 — problem-solving agents, uninformed and informed search, heuristics, RBFS and SMA*.

• Course context: MLA0103 Artificial Intelligence and Expert Systems (Slot A), Assignment 1 hospital-agent scenario and performance measures from Tasks 1–5.

• Worked-graph traces were computed and cross-checked with a short Python program for this submission; hospital values carried from earlier tasks are design targets, and illustrative values are labelled as such.

Individual contribution: this is an individual submission; analysis, calculations and writing are the student's own work.

