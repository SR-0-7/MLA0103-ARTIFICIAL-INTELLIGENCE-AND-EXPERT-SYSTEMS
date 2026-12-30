# MLA0103 Slot A Assignment 1 – Task 6: Uninformed Search Strategies

Department of Artificial Intelligence and Data Science  
A M RAKESH | 192424393 | B.Tech AIDS (3rd Year) | SIMATS | 30-12-2026

## 1. What uninformed search means

Uninformed (blind) search strategies know only the problem definition — initial state, actions, transition model, goal test and path cost — and nothing about which non-goal state is closer to the goal. That is exactly the situation of the hospital robot in Tasks 1–5 when no reliable estimate of remaining travel time is available: the corridor graph is known, but crowd and lift delays are not. The five classical strategies differ only in the order in which frontier nodes are expanded, yet that single choice decides completeness, optimality, and time and space cost. This task defines each strategy, works all five on one shared graph so the traces are directly comparable, and derives the analytical complexity sums. Notation: b = maximum branching factor, d = depth of the shallowest goal, m = maximum depth of the state space, C* = cost of the optimal solution, and ε = minimum positive step cost.

| Node | Successors (node: cost) | Node | Successors (node: cost) |
|---|---|---|---|
| S | A:2, B:5, C:4 | D | G:9 |
| A | D:3, E:6 | E | G:4 |
| B | E:2, F:7 | F | G:2 |
| C | F:3, G:8 | G | — (goal) |

All six S-to-G paths are: S-A-D-G = 2+3+9 = 14; S-A-E-G = 2+6+4 = 12; S-B-E-G = 5+2+4 = 11; S-B-F-G = 5+7+2 = 14; S-C-F-G = 4+3+2 = 9; S-C-G = 4+8 = 12. The optimal path is therefore S-C-F-G with cost 9, while the shallowest goal depth is d = 2 (S-C-G). Keeping both facts in view is the whole lesson of this task: fewest steps and least cost are different objectives, and only some strategies optimise each. Successors are generated in the order listed above and ties are broken alphabetically; goal test is applied when a node is expanded (removed from the frontier), which is the convention that makes the optimality proofs work.

## 2. Breadth-first search (BFS)

BFS expands the shallowest frontier node first, using a FIFO queue. It is complete whenever b is finite, and optimal when every step cost is equal, because the first goal expanded is at minimum depth. On the worked graph: expand S, generating A, B, C at depth 1; expand A, generating D, E; expand B, generating F (E already seen); expand C, generating G at depth 2 (F already seen); the frontier is now D, E, F, G, and after D, E and F are expanded, G is expanded and the search returns S-C-G, cost 12. BFS has found the shallowest solution, exactly as promised, but not the cheapest: it never compared the 8-cost edge C-G with the 3+2 route through F, because depth, not cost, ordered its frontier. In a hospital where every corridor segment took the same time, BFS would be optimal; with unequal corridor lengths it is not.

## 3. Depth-first search (DFS)

DFS expands the deepest frontier node first, using a LIFO stack (or recursion). On the worked graph it dives S, then A, then D, then G, returning S-A-D-G, cost 14 after expanding only four nodes — the fastest trace here and the worst answer. That is DFS in miniature: very low memory, often quick to find a solution, but neither optimal nor, in an infinite or cyclic space without cycle checking, even complete. Graph-search DFS with an explored set is complete on finite graphs, but its answer still depends entirely on successor ordering; had C been generated before A, the same algorithm would have returned S-C-G. For the hospital robot, pure DFS corresponds to committing to the first corridor that leads anywhere, which is unacceptable when a medicine deadline and battery budget must be respected.

## 4. Uniform-cost search (UCS)

UCS expands the frontier node with the lowest path cost g(n) from the start, using a priority queue. It is complete when step costs are bounded below by ε > 0, and optimal because goals are expanded in increasing order of cost: the first goal expanded must have cost C*. Worked trace, showing (node, g) at expansion: S(0) generates A(2), B(5), C(4); expand A(2), generating D(5), E(8); expand C(4), generating F(7), G(12); expand B(5) (alphabetical tie-break over D), improving E to 7 via B and generating F(12), which does not improve F(7); expand D(5), generating G(14), no improvement; expand E(7), improving G to 11; expand F(7), improving G to 9; expand G(9) and return S-C-F-G, cost 9 — optimal. Note how UCS patiently expands E and F before accepting any goal, even though a goal of cost 12 was already in the frontier: that patience is precisely what buys optimality, and also what costs time and memory.

## 5. Depth-limited search (DLS) and iterative deepening (IDS)

DLS is DFS with a depth cutoff ℓ: nodes at depth ℓ are not expanded. With ℓ = 2 on the worked graph, DLS explores S-A-D, S-A-E, S-B-E, S-B-F, S-C-F and S-C-G; G is generated at depth 2 and, under the expand-time goal test with the cutoff applied to expansion of non-goal nodes, the search can return S-C-G, cost 12 — but it can never discover S-C-F-G at depth 3, so it is incomplete for the optimal solution and, if ℓ < d, incomplete outright. With ℓ = 1 it fails completely, reporting cutoff although solutions exist. Choosing ℓ well requires knowing d in advance, which is usually what we do not know.

IDS removes that guesswork by running DLS with ℓ = 0, 1, 2, … until a goal is found. Here ℓ = 0 expands S only; ℓ = 1 expands S, A, B, C; ℓ = 2 expands S, A, D, E, B, F, C, G and returns S-C-G. IDS is complete and, for equal step costs, optimal in depth like BFS, while using only linear memory like DFS. The repeated re-expansion of upper levels looks wasteful but is analytically cheap, as shown next, because most nodes sit at the deepest level. For weighted costs, the analogue is iterative deepening on cost threshold rather than depth; plain IDS, like BFS, optimises steps, not cost, so on this graph it returns cost 12, not 9.

## 6. Analytical complexity

| Strategy | Complete? | Optimal? | Time | Space |
|---|---|---|---|---|
| BFS | Yes (finite b) | Yes if step costs equal | O(bd+1) | O(bd+1) |
| DFS (graph) | Yes on finite graphs | No | O(bm) | O(bm) |
| UCS | Yes if ε > 0 | Yes | O(b1+⌊C*/ε⌋) | O(b1+⌊C*/ε⌋) |
| DLS (limit ℓ) | No if ℓ < d | No | O(bℓ) | O(bℓ) |
| IDS | Yes (finite b) | Yes if step costs equal | O(bd) | O(bd) |

BFS sum. BFS generates level by level: 1 + b + b2 + … + bd nodes before the goal level, and in the worst case the goal is the last node generated at depth d+1, giving 1 + b + … + bd+1 = (bd+2 − 1)/(b − 1) = O(bd+1). Every generated node must be stored, so space is also O(bd+1) — the real limitation. With b = 3 and d = 10 that is about 177,147 nodes at the deepest level alone; a hospital graph with hundreds of junctions makes naive BFS memory-hungry very quickly.

IDS sum. IDS with limit d generates the depth-d level once, depth d−1 twice, …, depth 1 d times: N = (d+1)·1 + d·b + (d−1)·b2 + … + 1·bd. For b = 10, d = 5: N = 6 + 50 + 400 + 3,000 + 20,000 + 100,000 = 123,456, against BFS's 111,111 — only about 11% overhead for reducing memory from O(bd) to O(bd). The overhead shrinks as b grows, because the deepest level dominates the sum. This is why IDS is the default uninformed strategy when the solution depth is unknown and memory matters.

UCS bound. UCS expands every node with g(n) < C*, so its cost depends on cost, not depth: in the worst case O(b1+⌊C*/ε⌋) nodes. On the worked graph C* = 9 and ε = 2, so the bound is b1+4 = 35 = 243 — a loose worst case; the actual trace expanded 8 nodes. But the bound exposes the weakness: many cheap steps (small ε) or a costly optimal route make UCS expand an enormous equal-cost contour, exactly as BFS expands level contours. Neither strategy uses any knowledge of where the goal lies; that is the gap informed search (Task 7) fills.

## 6.1 Frontier, explored set, tree search versus graph search

Every strategy above maintains a frontier of generated but unexpanded nodes and, in graph search, an explored set of expanded states. The frontier discipline is the strategy: FIFO gives BFS, LIFO gives DFS, minimum g gives UCS. The explored set is what prevents the hospital robot from planning in circles — corridor junction A reached cheaply once should not be re-expanded when reached again expensively. Tree search omits the explored set and can revisit the same junction through exponentially many distinct paths; on a grid-like hospital floor with cycles at every junction, that redundancy is fatal. Graph search keeps, for each state, the cheapest known g and discards a new path to that state only when it is no cheaper, which is exactly the bookkeeping shown in the UCS trace when F(12) and G(14) were generated but did not replace F(7) and the improving G values. One subtlety matters for optimality: with UCS and consistent costs, the first time a state is expanded its g is final, so it can be closed permanently; closing a state merely when it is first generated is a common student error and can lock in a suboptimal route, as would have happened here if G had been closed at cost 12 when first generated from C.

Bidirectional search deserves mention as the main uninformed variant not in the required five. Searching forward from S and backward from G simultaneously, each side to depth d/2, costs O(bd/2) instead of O(bd) — with b = 3 and d = 10, roughly 35 = 243 nodes per side instead of 59,049. The catch is practical: backward search needs predecessor generation (which junctions can reach this one?) and an efficient test for the two frontiers meeting. On a hospital graph with one-way corridors and lift rules, predecessors are computable from the same map, so bidirectional UCS is a legitimate option for long routes; but meeting in the middle with weighted costs requires care to preserve optimality, and the added complexity is rarely justified when a good heuristic is available.

## 6.2 Numerical comparison at hospital scale

| Scenario | BFS nodes | IDS nodes | DFS memory | Reading |
|---|---|---|---|---|
| b=3, d=6 | 1+3+…+37 ≈ 3,280 | ≈ 3,600 generated | O(18) path nodes | All trivial; choose by optimality needed |
| b=3, d=10 | ≈ 265,720 generated | ≈ 290,000 generated | O(30) | BFS memory now the constraint |
| b=4, d=12 | ≈ 22 million generated | ≈ 24 million generated | O(48) | Blind search impractical; heuristic essential |

These sums explain the design arc of Tasks 6–8. Uninformed strategies are complete and, for UCS, optimal, but their cost grows exponentially in solution depth or in C*/ε because they expand contours blindly. A hospital floor is not deep in graph terms — perhaps 8–15 junctions per delivery — yet even there, blind expansion wastes the robot's decision-time budget and battery. The correct conclusion is not that uninformed search is useless; it is the guaranteed fallback and the measuring stick. The correct conclusion is that any available directional knowledge, however rough, should be used, which is precisely what a heuristic formalises in Task 7.

## 7. Choosing among the five, and conclusion

- Equal step costs, shallow goal, memory available: BFS. Unknown depth, tight memory: IDS. Unequal costs and optimality required: UCS. Very deep space, any solution acceptable, good successor ordering: DFS/DLS with a justified limit.
- For the hospital robot, corridor lengths and lift waits are unequal, so BFS/IDS depth-optimality is the wrong guarantee; UCS gives cost-optimality but expands blindly in all directions, including away from the ward.
Conclusion: on one graph, BFS and IDS return cost 12, DFS returns 14, DLS depends entirely on its limit, and only UCS returns the optimal 9 — at the price of expanding nodes with no sense of direction. Uninformed search is therefore the correct baseline and the correct fallback, but a hospital agent with a map should estimate remaining cost and search informed, which is Task 7.

## References

• Russell, S. and Norvig, P., Artificial Intelligence: A Modern Approach, 4th ed., Pearson, 2021 — problem-solving agents, uninformed and informed search, heuristics, RBFS and SMA*.

• Course context: MLA0103 Artificial Intelligence and Expert Systems (Slot A), Assignment 1 hospital-agent scenario and performance measures from Tasks 1–5.

• Worked-graph traces were computed and cross-checked with a short Python program for this submission; hospital values carried from earlier tasks are design targets, and illustrative values are labelled as such.

Individual contribution: this is an individual submission; analysis, calculations and writing are the student's own work.

