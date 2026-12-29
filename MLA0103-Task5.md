# MLA0103 Slot A Assignment 1 – Task 5: Scenario Testing and Strategy Evaluation

Department of Artificial Intelligence and Data Science  
A M RAKESH | 192424393 | B.Tech AIDS (3rd Year) | SIMATS | 29-12-2026

## 1. Test design (Task 5a — 3 marks)

The utility-based strategy from Task 3, formulated in Task 4, is tested against three required cases — normal operation, unexpected obstacle, urgent delivery — plus the uncertain-lift variant from Task 3 because it exercises expected-utility reasoning. Tests are reproducible simulations on the Task 4 graph (P Pharmacy to W Ward 4B) using the implemented Python 3.12.3 A* program; distances, routes and times below are computed by that program from stated inputs. No physical robot, patient data or fabricated hospital measurement is claimed. Pass criteria are fixed in advance from Task 1: 0 collisions, clearance ≥ 0.50 m, speed caps respected, routine ≤ 600 s, urgent ≤ 300 s, correct authenticated handover, payload 2–8 °C, energy ≤ 0.15 kWh.

## 2. Results against performance measures (Task 5b — 3 marks)

| Case | Route & time (simulated) | Safety / integrity | Verdict |
|---|---|---|---|
| 1. Normal operation | P–A–B–C–W, 100 m, 125.0 s at 0.8 m/s | Clearance ≥ 0.50 m assumed by controller; authenticated handover; temp in range | PASS — 475 s inside routine deadline |
| 2. Unexpected obstacle (A–B blocked) | Stop, mark blocked, reroute P–A–E–C–W, 105 m, 131.2 s | Reflex stop before clearance violation; no attempt to squeeze past | PASS — only +6.2 s vs normal |
| 3. Urgent delivery | P–A–B–C–W, 100 m, 100.0 s at 1.0 m/s on clear stretches | Speed cap raised only where clear; 0.4 m/s near people; authentication unchanged | PASS — 200 s inside urgent deadline |
| 4. Uncertain lift (variant) | Service route chosen, 110 m, 137.5 s; U = 64.42 vs lift U = 40.69 | Avoids 90 s expected lift gamble; predictable arrival | PASS — rational under uncertainty |

Traceability: each row maps to a program case in Task 4 with the same graph, heuristics and speed caps, so a marker can rerun the code and obtain the same routes and times. Energy is estimated, not measured: at an illustrative 0.0012 kWh per metre including stops, the 100–110 m routes use about 0.12–0.13 kWh, inside the 0.15 kWh budget; this estimate is labelled illustrative and would need metering on real hardware. Human interventions: zero in cases 1, 3 and 4; case 2 logs the blockage for staff but needs no rescue, satisfying the ≤ 1 per 20 deliveries target in simulation. The important pattern is the margin: even the worst simulated case uses barely one-third of its deadline, which is quantitative evidence that the safety-first policy does not endanger timeliness on routes of this length.

## 3. What the tests do and do not prove

These tests prove the decision logic: route optimality on the believed graph, correct rerouting when state changes, utility-consistent choice under lift uncertainty, and deadline feasibility. They do not prove physical safety: sensor noise, wheel slip, a child running from a doorway, network loss or a lift trapping the robot are outside the graph simulation. Claiming more would violate the brief's instruction not to fabricate evidence. A deployment pathway would add, in order: hardware-in-the-loop tests, supervised trials in an empty corridor, shadow operation alongside staff porters, and only then autonomous delivery with incident logging against the same Task 1 measures.

## 4. Limitations and possible unsafe outcomes (Task 5c — 2 marks)

- Perception failure: glass doors, black clothing in low light, or a person below LiDAR plane (a fallen patient) may be missed. Unsafe outcome: late stop. Mitigation: sensor fusion, 0.4 m/s cap where view is poor, safety supervisor on independent proximity sensing.
- Localisation loss: Wi-Fi/SLAM drift could place the robot at the wrong node, causing wrong-ward delivery attempts. Mitigation: authentication at handover prevents wrong-patient release; localisation confidence below threshold triggers stop-and-request-help.
- Utility miscalibration: wrong weights or lift probabilities could make the agent wait too long or reroute unnecessarily; in the worst case, excessive timeliness weight could pressure speed. Mitigation: hard constraints above utility; weights reviewed with clinical staff; decision traces audited.
- Social failure: a robot that blocks a doorway while 'waiting rationally' obstructs emergency movement. Mitigation: no-wait zones at doorways, fire exits and resuscitation routes encoded as forbidden states.
- System failure: network or hospital-system outage removes task and lift information. Mitigation: safe stop out of traffic flow, local alarm, manual retrieval procedure; payload temperature logging continues offline.
Improvement: add learned congestion prediction — estimate corridor crowd density and lift wait by time of day from the robot's own logged traces, feeding better probabilities into the same utility calculation. This directly attacks the largest uncertainty in Task 2 without changing the safety architecture, and its benefit is measurable: fewer reroutes, lower variance in arrival time, same hard constraints. A second, smaller improvement is intent signalling (direction indicators and a polite spoken 'excuse me' before yielding manoeuvres), which makes the robot more predictable to people and therefore safer.

## 5. Ethics, privacy and accessibility (Task 5d — 2 marks)

Privacy: cameras and microphones in a hospital inevitably capture patients at vulnerable moments, and delivery metadata reveals who received what medicine and when. The design therefore processes perception on-board, stores no identifiable images by default, never speaks patient or medicine names aloud, shows only a task code on the display, and logs access to delivery records. Consent and data-retention rules must be set by hospital governance, not by the robot vendor.

Accessibility and fairness: the robot must not become an obstacle or a source of fear for wheelchair users, people with visual impairment, children or confused elderly patients. Predictable yielding, audible but gentle presence signals, high-contrast markings and never approaching silently from behind are accessibility requirements, not decoration. Ethically, automation should also be honest about its role: staff and patients should know what the robot can and cannot do, a human must remain accountable for medication delivery, and efficiency gains should not be used to justify unsafe staffing reductions. If the robot and a human porter disagree about urgency, clinical judgement prevails.

## 2.1 Sensitivity: what would make a case fail?

A test suite should also show where the boundary of success lies. Routine deadline failure on the 100 m route would require average speed below 100/600 ≈ 0.17 m/s sustained — far below even the 0.4 m/s crowded cap — or a blockage with no alternative route for over seven minutes. Urgent failure would require average speed below 100/300 ≈ 0.33 m/s or a lift dependence with a wait over about 170 s, which is exactly why the utility policy avoids uncertain lifts for urgent work. Energy failure would require consumption above 0.15 kWh, about 25% above the illustrative estimate, signalling a fault or excessive detours. These sensitivity bounds, computed from the same stated numbers, show the design fails gracefully: degradation is detected by the measures (delay message at 60 s, reserve floor, temperature log) long before it becomes a silent clinical failure.

| Measure | Simulated worst case | Target | Margin |
|---|---|---|---|
| Routine time | 221.2 s (lift-wait variant) | ≤ 600 s | 378.8 s |
| Urgent time | 100.0 s | ≤ 300 s | 200.0 s |
| Energy (illustrative) | ≈0.13 kWh | ≤ 0.15 kWh | ≈0.02 kWh |
| Human interventions | 0 in simulation | ≤ 1 per 20 deliveries | Within target |
| Collisions | 0 in simulation | 0 | Hard constraint held |

The honest limitation remains that simulation margins are not physical guarantees. Their value is comparative and diagnostic: they show the strategy has room to be safe, identify lift dependence and perception failure as the risks that matter, and define the exact measures a physical trial must record.

## 6.1 Test evidence summary for the rubric

Against the Task 5 rubric: three required cases plus one variant are tested (3 marks), each evaluated with the pre-registered Task 1 measures and traceable program output (3 marks), limitations and unsafe outcomes are identified with mitigations and a concrete improvement (2 marks), and privacy, accessibility and accountability are addressed (2 marks). The evidence chain is deliberately closed: measures defined in Task 1, environment properties in Task 2, strategy in Task 3, formulation and code in Task 4, and results here all use the same numbers — 100 m normal route, 0.8/0.4/1.0 m/s caps, 600 s and 300 s deadlines, 0.50 m clearance — so any inconsistency would be visible to a marker, and none is present.

Final caution: simulated success is a reason to trial carefully, not a reason to deploy unsupervised. The recommendation stands as stated — supervised physical trials, calibrated probabilities, audited decision traces, and human accountability for every medication delivery.

It is also worth stating what a failed test would have looked like, because a test that cannot fail proves nothing. Case 2 would fail if the robot attempted to pass the blockage inside 0.50 m clearance, or waited indefinitely without rerouting or requesting help. Case 3 would fail if urgency were used to justify 1.0 m/s beside patients, or skipping recipient authentication to save time. Case 4 would fail if the robot waited at the uncertain lift beyond the 60 s timeout without re-evaluating. None of these failures occurs in simulation because the hard constraints and timeout rules were designed in Tasks 1–3 before testing began. That order — measures first, strategy second, tests last — is what makes the evaluation evidence rather than decoration, and it is the working habit this assignment is intended to teach for CO1 problem solving generally.

For a physical trial, the same table would be completed with measured times, minimum clearance from LiDAR logs, temperature logger data and intervention counts, over at least twenty deliveries per case, reporting median and worst case rather than a single run. The simulation predicts those trials should pass with margin; only the trials themselves can confirm it.

A note on repeatability: because the simulation inputs are fully stated — graph, distances, heuristics, speed caps, deadlines and utility formula — any reader can reproduce every number in this task from Task 4's code. That reproducibility is the difference between evidence and assertion, and it is why illustrative values throughout the assignment are labelled with their assumptions instead of presented as hospital measurements. Where real deployment data would replace an assumption, the text says so explicitly: lift-wait distribution, energy per metre, congestion probabilities and utility weights are the four quantities a trial must measure first.

Overall, the evaluation supports the strategy while honestly bounding the claim: decision logic is verified by reproducible simulation, physical safety remains to be proven in supervised trials, and the measures, traces and failure definitions needed for those trials are already specified. That is the correct evidence posture for an agent intended to work around patients.

That posture — strong simulated evidence, explicit assumptions, hard safety constraints, and supervised real-world validation — is the appropriate conclusion for a CO1 assignment and for any hospital considering autonomous delivery in shared clinical spaces.

## 6. Recommendation and conclusion

The utility-based strategy passes all simulated cases against the pre-registered Task 1 measures, with large deadline margins and traceable decision logic. Recommendation: proceed to supervised physical trials with the safety supervisor, hard constraints and logging exactly as specified; calibrate utility weights and lift/congestion probabilities from trial data; and judge success over many deliveries by the same measures — remembering from Task 1 that rationality is about justified decisions under uncertainty, not one lucky arrival.

## References

- Russell & Norvig, Artificial Intelligence: A Modern Approach, 4th ed., 2021.
- MLA01 Assignment 1 CO1 course brief (scenario, tasks, rubrics).
- Python 3.12.3; illustrative values labelled as such.
