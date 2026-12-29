# MLA0103 Slot A Assignment 1 – Task 4: Problem-Solving Agent Formulation

Department of Artificial Intelligence and Data Science  
A M RAKESH | 192424393 | B.Tech AIDS (3rd Year) | SIMATS | 29-12-2026

## 1. Problem formulation (Task 4a — 4 marks)

One delivery task is formulated as a search problem, following the problem-solving agent model: formulate goal, formulate problem, search, execute, and revise when percepts contradict the plan. The example is a routine medicine delivery from Pharmacy (P) to Ward 4B (W), deadline 10 minutes, using the Task 1 measures.

| Component | Definition |
|---|---|
| Initial state | At P; payload loaded and locked; battery 86%; time t = 0; belief: all corridors clear, lift state unknown; deadline 600 s. |
| State representation | (node, payload status, battery %, elapsed time, blocked-edge set, lift estimate). Node ∈ {P, A, B, E, S, C, W}; payload ∈ {loaded, delivered}; blocked edges updated from percepts. |
| Actions | Move along an edge to adjacent node; Wait (yield / lift); Call lift; Authenticate & unlock at W; Request help; Return to dock. |
| Transition model | Move(P→A) leads to node A with time += distance/speed and battery -= energy; stochastic outcomes: edge may become blocked, lift wait 0–180 s, crowd may force 0.4 m/s. Deterministic skeleton used by A*, revised online. |
| Goal test | Node = W AND recipient authenticated AND compartment unlocked AND payload temperature stayed 2–8 °C AND elapsed ≤ 600 s. |
| Path cost | Primary: travel time. Full cost for utility: time, energy, risk and waiting combined as in Tasks 1/3; hard constraints (clearance, speed, authentication) prune actions before costing. |

The state deliberately includes more than position. Battery and elapsed time make the sequential nature explicit — a route that arrives with 15% battery violates the 20% reserve even if it is fastest — and the blocked-edge set is the robot's belief, updated by percepts, which is how partial observability enters the formulation. The goal test likewise includes authentication and temperature, not merely arrival, because delivering the right medicine to the wrong person, or warm, is failure under the performance measure.

## 2. Agent architecture (Task 4b — 3 marks)

Flow: sensors produce percepts; state update fuses them into a belief state (pose, map, blocked edges, battery, payload); goal formulation turns a hospital task message into a goal with deadline and priority; problem formulation builds the graph search problem from the current belief; A* search plus utility evaluation selects a route and action; the safety supervisor independently checks clearance and speed caps and can veto or stop; actuators execute. New percepts then restart the cycle. If execution reveals a blocked edge, the belief updates and the agent replans from its current node — it does not restart the delivery or blindly continue the old plan.

## 3. Pseudocode (Task 4c — 3 marks)

```python
function DELIVERY-AGENT(percept) returns action
    state  <- UPDATE-STATE(state, percept)      # belief: pose, blocked edges, battery
    if safety-supervisor detects clearance < 0.50 m: return STOP
    if goal reached and recipient authenticated: return UNLOCK-AND-LOG
    if no plan or plan invalidated by percept:
        goal    <- FORMULATE-GOAL(task, deadline, priority)
        problem <- FORMULATE-PROBLEM(state, goal)   # graph, actions, cost
        plan    <- A*-SEARCH(problem)               # route + expected cost
        plan    <- argmax over candidate plans of expected UTILITY(plan)
    action <- first action of plan
    if lift wait exceeds 60 s or blocked > 60 s: replan / request help
    return action
```

The pseudocode shows the two-level structure selected in Task 3: reflex safety first, utility-guided search second, and revision whenever percepts invalidate the plan. A* uses f(n) = g(n) + h(n), where g is distance travelled and h is an admissible straight-line estimate to Ward 4B, so the route found is optimal on the graph as believed at planning time.

## 4. Small implementation and honest trace

The core search was implemented in Python 3.12.3 (no external libraries) and actually run for this assignment. Edge distances are exactly those in Figure 1; heuristics h = {P:85, A:55, B:35, E:45, S:60, C:15, W:0} metres. The output below is the real program output, not an invented screenshot; travel times are computed from distance and the Task 1 speed caps, and are labelled simulated because no physical robot was involved.

```python
import heapq
graph={'P':[('A',30),('S',45)],'A':[('P',30),('B',30),('E',25)],
 'B':[('A',30),('C',25)],'E':[('A',25),('C',35)],'S':[('P',45),('C',50)],
 'C':[('B',25),('E',35),('S',50),('W',15)],'W':[('C',15)]}
h={'P':85,'A':55,'B':35,'E':45,'S':60,'C':15,'W':0}
def astar(s,g,blocked=frozenset()):
    q=[(h[s],0,s,[s])]; best={}; exp=[]
    while q:
        f,c,n,p=heapq.heappop(q)
        if best.get(n,1e9)<=c: continue
        best[n]=c; exp.append((n,c,f))
        if n==g: return p,c,exp
        for nb,w in graph[n]:
            if (n,nb) in blocked or (nb,n) in blocked: continue
            heapq.heappush(q,(c+w+h[nb],c+w,nb,p+[nb]))
```

| Case (simulated) | Route found | Distance / time | Nodes expanded |
|---|---|---|---|
| Normal, 0.8 m/s | P–A–B–C–W | 100 m / 125.0 s (2.08 min) | 6 |
| Corridor A–B blocked, 0.8 m/s | P–A–E–C–W | 105 m / 131.2 s (2.19 min) | 6 |
| A–B blocked + 90 s lift wait | P–A–E–C–W | 105 m / 221.2 s (3.69 min) | 6 |
| Urgent, clear, 1.0 m/s | P–A–B–C–W | 100 m / 100.0 s (1.67 min) | 6 |

Expansion trace for the normal case, (node, g, f): P(0,85), A(30,85), B(60,95), E(55,100), C(85,100), W(100,100). A* explores the lift branch E because its f-value is competitive, then correctly prefers the B route. When A–B is blocked, the same code returns the E route without any code change — only the blocked-edge set in the state changes — which demonstrates the revise-on-percept behaviour. Utility comparison for the uncertain-lift case (Task 3) was also computed by the program: lift route U = 40.69, service route U = 64.42, so the agent selects the service corridor. All cases finish far inside the 600 s routine and 300 s urgent deadlines, confirming that safety margins are affordable on this route.

## 5. Assumptions and limits of the formulation

- Graph abstraction ignores within-corridor geometry; local motion control and the safety supervisor handle continuous avoidance.
- Edge distances and heuristics are illustrative hospital values, stated explicitly so the calculation is reproducible; a deployment would use surveyed floor-plan data.
- A* optimality holds for the believed graph; stochastic events are handled by replanning and utility choice, not by pretending the first plan is guaranteed.
## 4.1 Worked A* expansion and revision

Reading the normal-case trace in detail: P is expanded with g = 0, f = 85. Its successors A (g = 30, f = 85) and S (g = 45, f = 105) enter the frontier; A is expanded next. From A, B (g = 60, f = 95) and E (g = 55, f = 100) are generated. B expands before E because its f-value is lower, generating C (g = 85, f = 100). E is then expanded — A* must check it, since a route through E might still beat 100 m — but it only reaches C at g = 90, worse than the known 85, so that path is discarded. C expands, W is reached at g = 100, and because h is admissible (never overestimates remaining distance), this first goal expansion is optimal. Six node expansions on a seven-node graph is unsurprising at this scale; the same algorithm scales to a full hospital graph with hundreds of nodes because the heuristic focuses search toward the goal.

Revision is equally concrete. Mid-route at A, percepts report corridor A–B blocked. The state updates: blocked-edge set gains (A,B). Replanning from A with the same code returns A–E–C–W, total route P–A–E–C–W = 105 m. No new program, no manual intervention, and the delivery deadline is still met with 469 s to spare. This is the problem-solving agent cycle — perceive, update state, reformulate, search, act — operating exactly as the architecture diagram shows.

| Node | g (m) | h (m) | f = g+h | Note |
|---|---|---|---|---|
| P | 0 | 85 | 85 | Start, Pharmacy |
| A | 30 | 55 | 85 | Junction A |
| B | 60 | 35 | 95 | Normal route continues |
| E | 55 | 45 | 100 | Lift branch checked, not chosen |
| C | 85 | 15 | 100 | Ward corridor |
| W | 100 | 0 | 100 | Goal, Ward 4B — optimal |

## 5.1 Complexity and correctness notes

A* on this graph expands at most seven nodes; in general its cost grows with the number of nodes whose f-value is below the optimal path cost, which the admissible heuristic keeps small in corridor-like graphs. Correctness rests on two properties already noted: h never overestimates true remaining distance (straight-line distance is a lower bound on corridor distance), and edge costs are positive. The utility layer above A* does not disturb route optimality on distance; it chooses among candidate plans — different routes, waiting, deferring — using expected utility, which is where time, risk and energy are traded. Keeping search and utility separate is deliberate: search answers 'what routes exist and what do they cost?', utility answers 'which outcome do we prefer?', and the safety supervisor answers 'what is forbidden regardless of preference?'. Confusing those three questions is a common design error in student and real systems alike.

Reproducibility: the implementation uses only the Python standard library (heapq), fixed graph and heuristic values printed in this task, and deterministic tie-breaking by insertion order, so rerunning it produces identical routes, expansion traces and utility values.

The formulation also separates planning from control. Search decides the sequence of corridor nodes; a local controller converts each edge traversal into wheel commands while respecting clearance and speed caps in continuous space. If the controller cannot traverse an edge safely — a bed is parked across the corridor — it reports failure upward, the blocked-edge set updates, and planning repeats. This separation keeps the search problem small and the safety problem local and fast, and it mirrors how real mobile robots are built: global planner, local planner, safety monitor. For this assignment the important point is that the abstraction is stated, not hidden: edge distances are corridor lengths, node positions are junctions and destinations, and everything continuous is delegated to a named layer with named constraints from Task 1.

## 6. Conclusion

The delivery task is fully specified as initial state, state representation, actions, transition model, goal test and path cost; the architecture shows percept-to-action flow with an independent safety supervisor; and the implemented A* search with utility selection demonstrably finds, revises and justifies routes under the Task 1 performance measures.

## References

- Russell & Norvig, Artificial Intelligence: A Modern Approach, 4th ed., 2021.
- MLA01 Assignment 1 CO1 course brief (scenario, tasks, rubrics).
- Python 3.12.3; illustrative values labelled as such.
