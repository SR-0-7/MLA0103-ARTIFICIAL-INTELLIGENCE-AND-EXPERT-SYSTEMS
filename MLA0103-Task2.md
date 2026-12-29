# MLA0103 Slot A Assignment 1 – Task 2: Environment and Rationality Analysis

Department of Artificial Intelligence and Data Science  
A M RAKESH | 192424393 | B.Tech AIDS (3rd Year) | SIMATS | 29-12-2026

## 1. Environment classification matrix (Task 2a — 4 marks)

The performance measures from Task 1 are used unchanged: 0 collisions, clearance ≥ 0.50 m, speed caps 0.8/0.4/1.0 m/s, routine deadline 10 min, urgent 5 min, payload 2–8 °C, energy ≤ 0.15 kWh per delivery with ≥ 20% battery reserve. Classifying the environment correctly matters because each property dictates a design requirement: partial observability forces state estimation, stochasticity forces expected-utility reasoning, and dynamism forces continual replanning.

| Property | Classification | Justification in this hospital | Design consequence |
|---|---|---|---|
| Observable? | Partially observable | LiDAR/camera see only nearby space; people behind corners, lift contents and a person's intention are hidden; sensors are occluded and noisy. | Maintain a belief state / map; fuse sensors; act cautiously where view is blocked. |
| Deterministic? | Stochastic | Same action can end differently: a person steps sideways, a lift is delayed, wheels slip, a door closes. | Plan with probabilities and expected utility; keep safety margins; replan. |
| Episodic / sequential | Sequential | Route, battery and payload decisions now affect later options and deadlines; deliveries form a continuing shift. | Search over action sequences (A*); consider future cost, not only immediate reward. |
| Static / dynamic | Dynamic | People, beds, trolleys and other robots move while the robot deliberates; new urgent tasks arrive. | Decide within a time budget; sense while planning; safety stop independent of planner. |
| Discrete / continuous | Continuous (with discrete abstraction) | Positions, velocities, headings and times are continuous, but planning uses a discrete corridor graph (Task 4). | Continuous control + discrete search; graph nodes/edges abstract corridors. |
| Single / multi-agent | Multi-agent | Staff, patients, visitors and other robots pursue their own goals; some cooperate (staff), most are indifferent. | Predict other agents; yield and signal intent; coordinate lifts/docks with other robots. |
| Known / unknown | Known in structure, unknown in detail | Floor plan and rules are known; crowd density, blockages and lift timing on a given trip are not. | Use prior map + online updates; learn typical congestion by time of day. |

Two classifications deserve emphasis. Partial observability is the deepest constraint: even perfect sensors cannot reveal what is around the next corner, so the robot's internal state is necessarily an estimate with uncertainty attached, and speed near blind corners must reflect that. Multi-agent does not mean adversarial — people are not trying to defeat the robot — but they are also not controlled by it, so their behaviour must be predicted conservatively rather than assumed cooperative. A design that treated the hospital as fully observable, deterministic and static (like a warehouse with marked lanes) would be unsafe here precisely because those assumptions fail.

## 2. Uncertainty, delayed percepts and other agents (Task 2b — 3 marks)

## 2.1 Uncertainty

Uncertainty appears in localisation (where exactly am I?), perception (is that a person or a trolley?), prediction (will that person cross?) and task state (is the lift coming?). Rational decision-making under uncertainty means choosing the action with the best expected performance, weighted by probabilities, while respecting hard constraints in the worst credible case. For example, if there is a 10% chance a corridor is blocked, a route through it may still be rational for a routine delivery with a 10-minute deadline, because replanning costs little; the same gamble is irrational for an urgent delivery if the alternative route is certain. Uncertainty also has information value: slowing near a junction to get a better view, or waiting 10 s for a lift status update, can be rational even though it costs time, because it prevents a much costlier wrong commitment.

## 2.2 Delayed percepts

Percepts are never instantaneous: sensing, processing, network messages and lift interfaces all add delay, and the brief explicitly states sensor information may be delayed. Delay means the robot acts on a slightly old world. At 0.8 m/s, even a 0.5 s total delay means 0.4 m of travel on stale information — comparable to the entire 0.50 m clearance target. Three defences follow. First, speed must be tied to sensing quality: the 0.4 m/s crowded cap exists so stopping distance stays well inside reliable sensing range. Second, prediction: track people's velocity and extrapolate positions to the present moment instead of treating the last percept as current. Third, an independent safety supervisor (Task 4) that can stop the robot on fresh proximity data even while the planner is still reasoning about an older state. A rational agent accounts for its own delay; pretending percepts are current is a design error, not bad luck.

## 2.3 Other agents

Other agents affect rationality in three ways. Prediction: people follow social norms — they keep to a side, slow at junctions, and expect the robot to behave predictably; a robot that signals intent with lights and consistent yielding is easier for people to avoid, which improves safety for everyone. Coordination: other robots share lifts, docks and narrow corridors, so fleet-level rules (one robot in the lift lobby at a time, priority to urgent deliveries) prevent deadlock and wasted waiting. Non-cooperation: a visitor may stop in a corridor to read a sign, unaware of the robot; the rational response is to wait or reroute politely, never to nudge past inside the 0.50 m clearance. In utility terms, other agents make outcomes stochastic and partly dependent on the robot's own legibility — being predictable is itself part of the performance measure.

## 3. Two trade-offs (Task 2c — 3 marks)

## Trade-off 1: Delivery time versus safety

Faster travel improves timeliness but reduces reaction margin and increases collision severity. The numbers show this trade-off is usually not tight: the normal 100 m route takes 125 s at 0.8 m/s against a 600 s routine deadline, so slowing to 0.4 m/s through a 20 m crowded stretch adds only 25 s (50 s instead of 25 s) while doubling reaction margin. Rational policy therefore spends time to buy safety whenever the deadline margin allows, and meets urgency by priority, route choice and reduced waiting rather than by speed in crowds. The performance measure encodes this: safety is a hard constraint and 30 of the 100 utility points, while timeliness is 40 points but already saturated once inside the deadline — arriving at minute 3 instead of minute 4 gains almost nothing, whereas one collision fails the whole measure.

## Trade-off 2: Energy and service quality versus responsiveness

Keeping the robot always available, taking the shortest route and accepting every task immediately improves service quality but drains battery; charging improves energy reserve but removes the robot from service. With a budget of 0.15 kWh per delivery and a 20% reserve floor, the rational policy is to batch and schedule: combine compatible routine deliveries on one trip, return to dock during predictable quiet periods, and refuse or defer a routine task that would breach the reserve, while still accepting an urgent task if the reserve allows the round trip. A related quality trade-off is communication: frequent status messages reassure staff but can annoy and distract; the measure therefore specifies messages only at dispatch, delay over 60 s, and arrival. In utility terms, energy is 10 points and service quality 5 points — deliberately smaller than safety and timeliness, so the agent will not, for example, take a risky shortcut to save energy.

| Trade-off | If pushed too far one way | Rational balance in this design |
|---|---|---|
| Time vs safety | Fast: collision risk, frightened patients. Slow: missed deadlines, samples degrade. | Speed caps by context; spend deadline margin on clearance; urgency by priority. |
| Energy vs service | Always available: flat battery mid-delivery. Always charging: queues and late routine work. | 0.15 kWh/delivery budget, 20% reserve, batching, opportunistic charging. |
| Certainty vs progress | Waiting for perfect information: never moves. Acting blind: unsafe commitments. | Slow to sense at blind corners; timeouts (e.g. lift 60 s) then reroute. |

## 4. Worked rationality check

Suppose corridor A–B (Task 4 graph) might be blocked with probability 0.3, and checking by going there and backtracking would cost 90 s, while the certain alternative via the lift lobby is 105 m instead of 100 m, costing about 6 s extra at 0.8 m/s. Expected cost of trying A–B is 0.3 × 90 = 27 s, worse than the 6 s certain detour, so the rational routine choice is the detour even though A–B is probably clear. If the blockage probability were 0.05, expected cost 4.5 s beats 6 s and trying A–B becomes rational — provided safety is unaffected either way. This is the pattern used throughout: probabilities and costs from the performance measure, not habit, decide.

## 4.1 Classification consequences checklist

Each classification in the matrix can be checked by asking what would break if the opposite were assumed. If the environment were treated as fully observable, the robot would turn blind corners at full speed. If deterministic, it would commit to lift timings and crowd gaps that may not exist. If episodic, it would accept tasks without regard to battery or later urgent work. If static, it would plan once and never replan. If purely discrete, it would ignore stopping distance and clearance geometry. If single-agent, it would assume people move out of its way. The design in Tasks 3–4 is precisely the set of mechanisms that avoid those six failures: belief state, expected utility, sequential search, continual replanning, continuous safety control, and predictable yielding.

| Wrong assumption | Concrete failure | Guard in this design |
|---|---|---|
| Fully observable | Collision around blind corner | Slow near occlusions; belief state |
| Deterministic | Missed deadline trusting lift estimate | Expected utility; 60 s lift timeout |
| Episodic | Battery exhausted before urgent task | 20% reserve; sequential planning |
| Static | Drives into newly blocked corridor | Replan on percept; reflex stop |
| Single-agent | Deadlock with another robot at lift | Fleet rules; priority to urgent |
| No delay | Acts on stale obstacle position | Speed tied to sensing; prediction |

This checklist also shows why the two trade-offs in Section 3 are structural, not accidental: they arise directly from dynamism, stochasticity and multiple agents. Any strategy that cannot represent trade-offs — pure reflex rules, for example — will resolve them arbitrarily, which is the core argument for utility-based selection in Task 3.

## 4.2 Rationality under bounded computation

A further rationality constraint is computation time itself. In a dynamic environment, a perfect plan computed too late is worse than a good plan computed now, because people keep moving while the robot thinks. The agent therefore operates on two timescales: a fast reflex safety layer reacting in milliseconds, and a deliberative layer replanning routes within a strict time budget, using the best plan found so far if the budget expires. This is bounded rationality made concrete: the performance measure rewards outcomes in the real corridor, not optimality in a frozen model of it. It also explains why the discrete corridor graph is valuable — search over seven nodes is effectively instant, and even a full hospital graph of hundreds of nodes is searchable well inside one second with A*, leaving the time budget for perception and safety rather than computation.

Delayed percepts interact with bounded computation in one more way: by the time a plan is ready, the state it was planned from is already slightly old. The design handles this by planning from a predicted state — extrapolating people's motion and the robot's own movement to the moment of execution — and by revalidating the first action against fresh proximity data in the safety supervisor before executing it. Rationality here is a property of the whole loop, not of the planner alone.

## 5. Conclusion

The hospital environment is partially observable, stochastic, sequential, dynamic, continuous and multi-agent. Those six facts jointly require belief-state estimation, expected-utility decisions, continual replanning, delay-aware speed control and predictable social behaviour — requirements that rule out purely reactive designs and motivate the utility-based agent selected in Task 3.

## References

- Russell & Norvig, Artificial Intelligence: A Modern Approach, 4th ed., 2021.
- MLA01 Assignment 1 CO1 course brief (scenario, tasks, rubrics).
- Python 3.12.3; illustrative values labelled as such.
