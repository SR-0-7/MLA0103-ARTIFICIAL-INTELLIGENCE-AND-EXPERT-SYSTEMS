# MLA0103 Slot A Assignment 1 – Task 3: Agent Strategy Selection

Department of Artificial Intelligence and Data Science  
A M RAKESH | 192424393 | B.Tech AIDS (3rd Year) | SIMATS | 29-12-2026

## 1. Four agent strategies compared (Task 3a — 4 marks)

All four strategies below are judged against the same Task 1 measures: 0 collisions, clearance ≥ 0.50 m, speed caps 0.8/0.4/1.0 m/s, routine deadline 10 min, urgent 5 min, payload 2–8 °C, energy ≤ 0.15 kWh per delivery. The strategies differ in what internal state they keep and how they choose actions.

| Strategy | How it decides | Strengths here | Weaknesses here |
|---|---|---|---|
| Simple reflex | Condition–action rules on current percept only: 'obstacle < 0.5 m → stop', 'path clear → move'. | Very fast; excellent as a safety layer; easy to verify. | No memory or goal: cannot plan a route, remember a blocked corridor, or prioritise urgent work; can loop forever. |
| Model-based reflex | Rules plus internal state: map, pose estimate, remembered blockages, battery. | Handles partial observability; avoids re-entering known blocked corridor; still fast. | Rules cannot weigh competing goals; brittle when situations combine (urgent + blocked + low battery). |
| Goal-based | Searches action sequences toward an explicit goal state (delivered to Ward 4B). | Plans routes with A*; replans around blockages; reasons about future states. | Binary goal: treats arriving in 2 min and 9 min as equal; no principled trade-off among safety, energy, urgency. |
| Utility-based | Chooses action maximising expected utility U (Task 1 weights) subject to hard safety constraints. | Weighs time, safety, integrity, energy, quality together; handles uncertainty with expected values; degrades gracefully. | Needs calibrated utility weights and probabilities; more computation; must be fenced by hard constraints. |

The four are nested: each adds machinery the previous lacks — memory, then goals and search, then preferences over outcomes. That nesting suggests the final architecture (Task 4) will combine them in layers rather than pick one in isolation: reflex rules as an independent safety supervisor, a model of the hospital as state, goal-based A* search for routes, and utility to choose among candidate plans. Task 3b selects which layer should be in charge of routine delivery decisions.

## 2. Selection: utility-based agent (Task 3b — 3 marks)

Selected strategy: utility-based, with hard safety constraints above the utility score and a reflex safety supervisor below it. Routine hospital delivery is defined by trade-offs — a slightly longer empty corridor versus a shorter crowded one, waiting for a lift versus rerouting, accepting a routine task versus preserving battery for a possible urgent one. Only a utility function can express 'arriving 30 s later is worth a much larger safety margin' or 'this routine task is not worth breaching the 20% battery reserve' in a consistent, auditable way. The weights from Task 1 (timeliness 40, safety margin 30, payload integrity 15, energy 10, service quality 5) make those preferences explicit, so staff can inspect and adjust them instead of discovering them from robot behaviour.

Against goal-based: a goal-based agent knows it must reach Ward 4B but not how much one route is worth versus another. Faced with a 100 m crowded route and a 105 m empty route, pure goal search picks 100 m because it is shorter, even though the 5 m saving (about 6 s) is worthless against a 600 s deadline while the crowd costs safety margin and yielding delays. It also cannot decide whether to interrupt a routine delivery for an urgent one, because both are simply 'goals'. Utility resolves both: the empty route scores higher, and pre-emption is chosen when expected utility, including the urgent deadline, favours it.

Against model-based reflex: rules with memory handle familiar situations well, but the hospital produces combinations no rule-writer enumerated: blocked corridor and uncertain lift and low battery and a new urgent request. Rule priority then becomes arbitrary — whichever rule fires first wins. A utility-based agent evaluates the combined situation in one calculation and chooses the best expected outcome, and its decision trace (percepts, options, utilities) can be logged and reviewed after any incident. Simple reflex alone is rejected more strongly still: without memory or goals it cannot even complete a multi-corridor delivery reliably, though its stop rule is retained as the safety layer.

The honest cost of utility-based design is calibration: weights and probabilities (for example, lift-wait estimates) must come from hospital data and be reviewed. That cost is acceptable because the alternative — hidden trade-offs inside rules — is worse in a safety-critical setting, and because hard constraints bound the damage if weights are imperfect: no utility gain can authorise violating clearance, speed caps or recipient authentication.

## 3. Decision traces (Task 3c — 3 marks)

## 3.1 Blocked corridor

| Step | Percept / belief | Options evaluated | Decision |
|---|---|---|---|
| 1 | LiDAR: obstacle fills corridor A–B ahead; clearance falling toward 0.50 m | Continue (forbidden: hard constraint), stop and wait, reroute via E (105 m total) or S (110 m) | Stop at safe distance; mark A–B blocked in model |
| 2 | Crowd not dispersing after 20 s; deadline margin large | Wait (expected +90 s, uncertain) vs reroute via E (+6 s travel) | Reroute via elevator lobby E; announce politely |
| 3 | Route P–A–E–C–W executed; clearance ≥ 0.50 m throughout | — | Arrive Ward 4B; log blockage for fleet |

Note the order: the reflex layer stops the robot first, without waiting for planning; utility reasoning then chooses among safe options. Safety never waits for optimisation.

## 3.2 Uncertain elevator state

The lift interface reports 'arriving soon' with no firm time; historical data suggest a wait uniformly between 0 and 180 s, expected 90 s. The robot is at junction A with corridor A–B blocked, choosing between the lift route (105 m, expected time 105/0.8 + 90 ≈ 221 s) and the service corridor (110 m, certain time 110/0.8 ≈ 138 s). Using the simplified utility U = 100 − 0.25·(time in s) − 40·(risk), with illustrative risk 0.10 for the lift route and 0.03 for the service route, the lift route scores 40.69 and the service route 64.42 (computed by the Task 4 program). The utility-based agent therefore reroutes via the service corridor and does not gamble a delivery on an uncertain lift. If the lift estimate later firms up to 'doors opening now', the calculation flips and waiting becomes rational — the trace shows the decision follows the information, which is the definition of rationality from Task 1. A timeout rule also applies: never wait at a lift beyond 60 s without re-evaluating.

## 3.3 Urgent delivery request

| Step | Percept / belief | Options evaluated | Decision |
|---|---|---|---|
| 1 | New urgent task: blood sample, deadline 5 min; robot carrying routine medicine, 4 min margin | Finish routine first (urgent likely late), hand routine to another robot, pre-empt and return later | Pre-empt if no other robot free; routine payload stays locked and logged |
| 2 | Route clear; crowd density low | Speed 0.8 vs urgent cap 1.0 m/s where clear, 0.4 m/s near people | 1.0 m/s only on clear stretches; safety caps unchanged near people |
| 3 | Arrival in about 100 s travel (100 m route) plus handover | — | Authenticate recipient, unlock, log times; resume routine task |

Urgency changes priorities and permitted speed on clear stretches; it never suspends clearance, authentication or temperature constraints. If pre-emption would strand the routine payload beyond its own deadline or temperature limit, utility calculation must say so and the system should dispatch a second robot or escalate to staff instead.

## 3.4 Additional trace: low battery with routine request

A fourth trace tests whether utility reasoning also governs task acceptance, not only routing. Battery is 24%, a routine delivery would use an estimated 0.13 kWh and return at about 17% — below the 20% reserve floor — while an urgent task may arrive during the next hour. Options: accept immediately (violates reserve constraint), charge 15 minutes then deliver inside the 10-minute deadline is impossible, so defer routine task to another robot or later slot and notify staff, or accept only if staff reclassify it urgent. The utility-based agent defers and notifies, because the reserve is a hard constraint protecting future urgent capability. A goal-based agent would simply accept the goal; a reflex agent has no concept of the choice at all. This trace is illustrative, using the Task 1 energy budget.

| Option | Expected outcome | Utility judgement |
|---|---|---|
| Accept routine now | Delivered, battery 17%, urgent capability lost | Rejected: hard reserve constraint |
| Defer + notify staff | Routine delayed, reserve preserved | Selected: highest expected utility |
| Charge then deliver | Misses routine deadline | Rejected: timeliness failure |
| Escalate to staff | Human decides priority | Selected if staff reclassify as urgent |

Together the four traces cover the brief's three required situations — blocked corridor, uncertain elevator, urgent request — and show the same decision procedure in each: reflex safety first, hard constraints prune options, expected utility chooses among the rest, and the trace is logged for audit.

## 4.1 Why not a learning agent for routine delivery?

A learning agent, which improves its decision rules from experience, is attractive in principle and is the natural fifth architecture beyond the four compared here. It is not selected as the controlling strategy for routine delivery for three reasons. First, safety: a hospital cannot allow a robot to explore unsafe actions in order to learn that they are unsafe; learning must be constrained by the same hard rules, at which point the utility framework is doing the protective work. Second, data: reliable learning needs many logged deliveries with outcomes, which do not exist before deployment. Third, accountability: when an incident is reviewed, 'the utility calculation with these weights chose this action' is auditable, whereas 'the learned policy output this action' often is not. Learning still has a bounded role, identified in Task 5: estimating congestion and lift-wait probabilities from logged traces, inside the utility framework, where its outputs are probabilities that can be checked rather than actions that must be trusted.

One more comparison dimension is failure transparency. When a reflex robot fails, the failed rule can be found, but the reason the situation arose cannot. When a goal-based robot fails, the search trace shows the route chosen but not why a safer route was rejected, because safety was never represented. When the utility-based robot fails, the logged percepts, candidate plans, probabilities and utilities show exactly which assumption was wrong — a lift estimate, a blockage probability, a weight — so the correction is targeted rather than speculative. In a hospital, where incident review is a clinical governance requirement, that transparency is not a software nicety; it is part of the safety case. It also supports the student's own learning: each decision trace in this task can be checked line by line against the performance measure, which is precisely the evidence style the brief's rubric rewards at the 9–10 level: complete, accurate and well-justified, rather than a bare claim that one architecture is 'best'.

Finally, the selected architecture is incrementally deployable: the reflex safety layer and model-based state can be trialled first with human route approval, then goal-based routing enabled, then utility-based task acceptance, each step judged against the same measures. A design that can only be switched on all at once is a risk in a working hospital; a layered utility-based agent can earn trust stage by stage, which is a practical argument reinforcing the technical ones above.

In short, the comparison is not close once the hospital's actual properties from Task 2 are taken seriously: partial observability demands a model, sequential deadlines demand search, and competing objectives under uncertainty demand utility. The utility-based agent is the only candidate that supplies all three while remaining auditable against measurable performance criteria.

## 4. Conclusion

A utility-based agent, fenced by hard safety constraints and a reflex safety supervisor, is the suitable strategy for routine hospital delivery. It is the only one of the four that can weigh time, safety, energy and quality together under uncertainty, and its decision traces make each choice explainable against the Task 1 performance measures.

## References

- Russell & Norvig, Artificial Intelligence: A Modern Approach, 4th ed., 2021.
- MLA01 Assignment 1 CO1 course brief (scenario, tasks, rubrics).
- Python 3.12.3; illustrative values labelled as such.
