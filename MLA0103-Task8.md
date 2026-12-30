# MLA0103 Slot A Assignment 1 – Task 8: Agent Types, PEAS and Search Integration

Department of Artificial Intelligence and Data Science  
A M RAKESH | 192424393 | B.Tech AIDS (3rd Year) | SIMATS | 30-12-2026

## 1. Purpose: joining agent types, PEAS and search

Tasks 1–5 specified a utility-based hospital delivery agent, Task 6 analysed blind search, and Task 7 analysed informed search. This task joins the three threads: it compares the five agent types, restates the hospital problem in PEAS form, and shows exactly where search sits inside the agent architecture — which decisions search makes, which it must never make, and how the whole system is judged. The consistent performance measures from Task 1 are used throughout: 0 collisions, clearance ≥ 0.50 m, speed caps 0.8 m/s shared corridor, 0.4 m/s crowded, 1.0 m/s urgent only when clear, routine deadline 10 min, urgent 5 min, payload 2–8 °C with authenticated handover, energy ≤ 0.15 kWh per delivery with ≥ 20% battery reserve.

## 2. The five agent types

| Agent type | Internal state / decision rule | Hospital example | Limitation |
|---|---|---|---|
| Simple reflex | No memory; condition–action rules on current percept | Obstacle closer than 0.50 m → stop; clear → move | Cannot route, remember blockages or prioritise |
| Model-based reflex | Belief state (map, pose, blocked edges) + rules | Avoids corridor marked blocked; slows at blind corners | Rules cannot weigh time vs safety vs energy |
| Goal-based | Explicit goal + search over action sequences | A* route Pharmacy → Ward 4B; replans if blocked | Binary goal; no trade-off among objectives |
| Utility-based | Utility function over outcomes; maximise expected U | Chooses empty 105 m route over crowded 100 m route | Needs calibrated weights and probabilities |
| Learning agent | Performance element + critic + learning element + problem generator | Learns lift-wait and congestion patterns by time of day | Must never learn to violate safety constraints |

The types are cumulative, not rival products. Each adds one capability: memory, then goals, then preferences, then improvement from experience. A real hospital robot therefore contains all five as layers with a strict authority order. The reflex layer can stop the robot instantly and cannot be overruled by any planner. The model-based layer maintains the belief state every other layer reasons over. The goal-based layer (search) proposes routes. The utility layer chooses among candidate plans and tasks. The learning layer adjusts estimates — lift waits, congestion probabilities, heuristic corrections — inside boundaries set by the hard constraints; it is never permitted to learn that a shortcut through a crowd is acceptable because it happened to work twice. That authority order is the safety case in one paragraph.

## 3. PEAS for the integrated agent

| PEAS element | Specification |
|---|---|
| Performance measure | Safety (0 collisions, clearance ≥ 0.50 m, speed caps), delivery success ≥ 98% with 100% correct authenticated handover, on-time ≥ 95% routine / 98% urgent, payload 2–8 °C, energy ≤ 0.15 kWh per delivery, ≤ 1 human intervention per 20 deliveries. Utility U = 40·timeliness + 30·safety margin + 15·integrity + 10·energy + 5·service, subject to hard constraints. |
| Environment | Corridors, wards, pharmacy, laboratory, lifts, charging dock; patients, staff, visitors, wheelchairs, beds, trolleys, other robots. Partially observable, stochastic, sequential, dynamic, continuous, multi-agent (Task 2). |
| Actuators | Drive wheels (move/turn/stop), compartment lock, display, speaker/buzzer, indicator lights, lift-call and network messages, dock connector. |
| Sensors | LiDAR, depth/RGB cameras, ultrasonic proximity, encoders + IMU, temperature and lock sensors, battery monitor, RFID/barcode reader, Wi-Fi positioning, hospital system messages. |

PEAS also fixes what search is allowed to optimise. The performance measure is defined over outcomes in the environment — deliveries completed safely and on time — not over search elegance. A route that is cost-optimal on the graph but requires passing within 0.30 m of a wheelchair user is not a good plan with a small flaw; it is an infeasible plan, because clearance is a hard constraint in the measure. Conversely, search effort itself consumes time and battery, so a planner that deliberates for 60 s to save 6 s of travel has failed the performance measure even though its route is optimal. Rationality (Task 1) is judged on expected outcome given available information and computation, which is why bounded search — weighted A*, time-limited replanning — belongs in the design.

## 4. Where search sits in the architecture

The cycle runs continuously. Sensors produce percepts; state update fuses them into a belief state (pose, corridor graph with blocked edges marked, battery, payload, lift estimate); goal formulation converts a hospital task message into a goal with deadline and priority; problem formulation builds the search problem (initial state, actions, transition model, goal test, path cost, as in Task 4); A* search with an admissible distance heuristic (Task 7) finds candidate routes; utility evaluation scores candidates including waiting, energy and risk, not distance alone; the safety supervisor checks the chosen action against clearance and speed caps and can veto or stop; actuators execute one step, and new percepts restart the cycle. If execution reveals a blocked corridor, the belief updates and search replans from the current node — the agent revises its plan, it does not restart the delivery.

Uninformed search still has two legitimate roles inside this architecture. First, as a fallback: if heuristic data are unavailable or the map is newly changed, UCS guarantees an optimal route using costs alone, and IDS guarantees a shallow solution with linear memory. Second, as a baseline for evaluation: Task 6 showed UCS expanding 8 nodes where A* expanded 5 on the same graph; that comparison, repeated on the real floor plan, is how the value of the heuristic is evidenced rather than asserted. What uninformed search must not do is run the whole robot: DFS-style commitment to the first corridor, or BFS depth-optimality with unequal corridor lengths, both violate the performance measure.

## 5. Integrated worked scenario

Urgent blood sample, Pharmacy to Ward 4B, deadline 5 min; the direct corridor is reported blocked and the lift state is uncertain — the combined case from Task 3. The reflex layer has already stopped the robot at safe clearance when the blockage was sensed. The belief state marks that edge blocked and carries a lift-wait estimate of 0–180 s (expected 90 s) from the learning layer's logged history. Goal formulation sets deadline 300 s and urgent priority. A* over the updated graph returns two candidate plans: lift route 105 m with expected time about 221 s, and service-corridor route 110 m with certain time about 138 s at 0.8 m/s. Utility evaluation (Task 3 calculation) scores them 40.69 against 64.42, so the utility layer selects the service corridor — search found the options, utility made the decision, and neither was allowed to consider squeezing past the blockage. En route, the safety supervisor enforces 0.4 m/s near people and the urgent 1.0 m/s cap only on clear stretches; arrival, authentication and temperature logging complete the goal test. Every step is traceable to a layer, which is what makes post-incident review possible.

| Decision | Made by | Explicitly not made by |
|---|---|---|
| Emergency stop | Reflex safety supervisor | Search or utility (too slow, wrong authority) |
| Is this corridor blocked? | Belief-state update from percepts | Heuristic guess |
| Which routes exist and their costs? | A* search (UCS fallback) | Reflex rules |
| Lift gamble or certain detour? | Utility evaluation with learned probabilities | Shortest-distance alone |
| May speed exceed cap to meet deadline? | Nobody — hard constraint | Utility, however urgent |

## 5.1 The learning element, kept in its place

A learning agent is usually drawn with four components: the performance element (the whole layered agent above, which selects actions), the critic (which compares observed outcomes against the performance measure — actual arrival time versus deadline, actual lift wait versus estimate), the learning element (which updates the estimates and heuristic corrections the performance element uses), and the problem generator (which suggests informative actions, such as occasionally timing an alternative corridor during quiet periods so its cost estimate stays fresh). In the hospital, the critic's data are already produced by the Task 5 logging: every delivery records predicted versus actual time, lift wait, congestion slowdowns and energy. The learning element fits simple, auditable models to those logs — mean lift wait by hour, corridor speed factor by hour — rather than an opaque policy. The problem generator is deliberately conservative: exploration happens only on routine tasks with large deadline margin, never on urgent deliveries, and never by violating clearance or speed caps to gather data. Learning thus improves the inputs to utility and heuristic calculations while the decision structure and hard constraints stay fixed and reviewable.

## 5.2 Rationality, omniscience and failure modes

The integrated agent is rational, not omniscient: it maximises expected performance given its percepts, belief state, learned estimates and computation budget, knowing that people and lifts will sometimes defeat the best decision. Judging it by single outcomes would repeat the Task 1 error of confusing rationality with success. The failure modes below are therefore stated with the layer responsible for preventing or containing each one, which is how the architecture earns trust.

| Failure mode | Containing layer | Residual risk / procedure |
|---|---|---|
| Person steps out from doorway | Reflex supervisor stop; 0.4 m/s near occlusion | Startle/fright; gentle presence signal, resume when clear |
| Corridor blocked mid-route | Belief update + A* replan + utility choice | Delay; log blockage, escalate if > 60 s |
| Lift wait far beyond estimate | 60 s timeout, replan via alternative route | Urgent deadline risk; dispatch second robot |
| Localisation drift / wrong ward | Confidence check; authentication before unlock | Stop-and-request-help; payload never released wrongly |
| Battery below reserve forecast | Utility layer refuses/defers routine task | Service queue; opportunistic charging |
| Network / hospital system outage | Safe stop out of traffic; offline logging | Manual retrieval; temperature record preserved |

Two cross-cutting rules complete the design. First, computation is an action with a cost: replanning must finish inside a time budget (illustratively 1 s on the corridor graph), after which the best plan found so far, or a safe stop, is used — deliberating while blocking a corridor is itself a performance failure. Second, every layer logs its decisions with the percepts that justified them, so a late or aborted delivery can be reconstructed exactly: what was sensed, what was believed, which routes search returned, how utility scored them, and whether the safety supervisor intervened. That audit trail is what separates an accountable hospital system from a clever demo.

## 6. Evaluation, limits and conclusion

The integrated agent is evaluated exactly as in Task 5: pre-registered cases (normal, obstacle, urgent, uncertain lift) against the Task 1 measures, with decision traces showing which layer decided what and why. Known limits remain honest ones: perception can miss glass doors or a fallen patient, localisation can drift, utility weights and learned probabilities can be miscalibrated, and simulation proves decision logic, not physical safety. The mitigations are architectural, not hopeful: sensor fusion, authentication before unlock, hard constraints above utility, no-wait zones at doorways and fire exits, stop-and-request-help on low confidence, and supervised trials before autonomous operation. Privacy and accessibility requirements from Task 5 — on-board processing, no patient names spoken, predictable yielding, gentle presence signals — constrain every layer, including what the learning layer may record.

Conclusion: agent types supply the layered mind, PEAS supplies the contract, and search supplies the route-planning core inside that contract. Reflexes keep the robot safe, the model keeps it oriented, A* keeps its routes optimal, utility keeps its choices rational under uncertainty, and learning keeps its estimates honest over time — each judged, together, by deliveries completed safely, correctly and on time.

## References

• Russell, S. and Norvig, P., Artificial Intelligence: A Modern Approach, 4th ed., Pearson, 2021 — problem-solving agents, uninformed and informed search, heuristics, RBFS and SMA*.

• Course context: MLA0103 Artificial Intelligence and Expert Systems (Slot A), Assignment 1 hospital-agent scenario and performance measures from Tasks 1–5.

• Worked-graph traces were computed and cross-checked with a short Python program for this submission; hospital values carried from earlier tasks are design targets, and illustrative values are labelled as such.

Individual contribution: this is an individual submission; analysis, calculations and writing are the student's own work.

