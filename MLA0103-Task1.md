# MLA0103 Slot A Assignment 1 – Task 1: AI Problem Context and Agent Specification

Department of Artificial Intelligence and Data Science  
A M RAKESH | 192424393 | B.Tech AIDS (3rd Year) | SIMATS | 29-12-2026

## 1. The AI problem (Task 1a — 2 marks)

A hospital deploys an autonomous mobile assistant to deliver medicines, laboratory samples and emergency supplies through corridors shared with patients, staff, visitors, elevators and other robots. Sensor information may be incomplete or delayed, destinations and priorities change while the robot is moving, and a late, wrong or unsafe delivery has real clinical consequences. The AI problem is therefore not simply 'drive from A to B'. It is a sequential decision-making problem under uncertainty: at every moment the robot must choose an action — move, slow down, stop, reroute, wait for a lift, request help, or hand over — that best advances a delivery goal while respecting hard safety constraints and incomplete information about people and obstacles around it.

An agent-based approach is appropriate for four reasons. First, the environment is dynamic: people step into corridors and lifts arrive or leave, so a fixed pre-programmed route cannot anticipate every situation; the robot must perceive and react. Second, decisions are sequential: choosing a corridor now affects battery, arrival time and which options remain later, so the robot must reason about consequences, not only react. Third, there are competing objectives — speed, safety, energy and service quality — which must be traded off explicitly through a performance measure rather than by ad-hoc rules. Fourth, the same robot must handle many task types (routine medicine, urgent blood sample, return of empty containers) with different deadlines, which is naturally expressed as different goals and utilities for one agent. Classical search (CO1) supplies the route-planning core, while the agent framework supplies perception, state estimation, goal management and safe action selection around that core.

## 2. PEAS description (Task 1b — 3 marks)

| PEAS element | Specification for the hospital assistant |
|---|---|
| Performance measure | Safety, delivery success, timeliness, payload integrity, energy and service quality — defined measurably in Section 4. Safety is a hard constraint, not a tradeable score. |
| Environment | Hospital corridors, ward entrances, pharmacy, laboratory, lifts and charging dock; people (patients, staff, visitors, wheelchairs, beds), other robots, doors, trolleys and temporary obstacles. |
| Actuators | Differential-drive wheels (move, turn, stop), compartment lock and release, status display, speaker/buzzer, indicator lights, lift-call and network messages, charging-dock connector. |
| Sensors | 2D/3D LiDAR, depth/RGB cameras, ultrasonic proximity sensors, wheel encoders and IMU, compartment temperature and lock sensors, battery monitor, RFID/barcode reader, Wi-Fi positioning and hospital information system messages. |

PEAS forces the design to be judged by outcomes in the environment (deliveries completed safely and on time), not by internal cleverness. It also separates what the robot can sense from what it would like to know: it cannot directly sense a person's intention or a lift's future arrival, so those must be estimated, which is why the environment is only partially observable (Task 2).

## 3. Percepts, actions, sensors and actuators

| Percept | Source sensor / input | Used for |
|---|---|---|
| Obstacle range & bearing | LiDAR, depth camera, ultrasonic | Collision avoidance, clearance ≥ 0.50 m, emergency stop |
| People detection & motion | Camera + tracking | Speed cap 0.4 m/s in crowds, yielding, predicting crossing paths |
| Own pose & velocity | Encoders, IMU, Wi-Fi/SLAM localisation | Knowing which corridor node it is at; route following |
| Delivery task & deadline | Hospital system message | Goal, priority (routine 10 min / urgent 5 min), destination |
| Compartment state | Lock, weight, temperature sensors | Payload integrity 2–8 °C, tamper detection, handover check |
| Lift state | Lift interface / network message | Wait vs reroute decision; uncertain state handling |
| Battery level | Battery monitor | Energy budget ≤ 0.15 kWh/delivery, reserve ≥ 20% |
| Recipient identity | RFID/barcode/PIN entry | 100% correct handover; prevents wrong-patient delivery |

| Action | Actuator | Constraint |
|---|---|---|
| Move / turn / stop | Drive wheels | Speed caps 0.8 / 0.4 / 1.0 m/s by context; stop if clearance < 0.50 m ahead |
| Wait / yield | Drive + indicator lights | At junctions and lift lobby; do not block doorways or fire exits |
| Call lift / request door | Network message | Only at lift lobby; timeout triggers reroute (Task 3) |
| Lock / unlock compartment | Compartment lock | Unlock only after recipient authentication at destination |
| Announce / display status | Speaker, display | Polite alerts; no patient-identifiable information spoken aloud |
| Request human help | Network message | When blocked > 60 s, localisation lost, or sensor fault |
| Return to dock / charge | Drive + dock connector | When battery would fall below 20% reserve |

Note the deliberate redundancy: LiDAR, camera and ultrasonic sensing overlap so that one sensor failing or being occluded (for example, a person standing very close) does not leave the robot blind. Redundancy is a safety requirement, not a luxury, because the performance measure treats collision as unacceptable rather than merely costly.

## 4. Measurable performance measures (Task 1c — 5 marks)

A performance measure must be measurable: each criterion below has a definition, a unit and a target, so two designs can be compared with data rather than opinion. The same measures and targets are used unchanged in Tasks 2–5, so the evaluation in Task 5 is traceable back to this specification.

| Measure | Definition / target (used in all tasks) |
|---|---|
| Safety (hard constraint) | 0 collisions; minimum clearance ≥ 0.50 m in routine motion; speed ≤ 0.8 m/s shared corridor, ≤ 0.4 m/s crowded, ≤ 1.0 m/s urgent only when clear |
| Delivery success | ≥ 98% completed; 100% correct compartment/recipient authentication |
| Timeliness | Routine deadline 10 min, urgent 5 min; on-time ≥ 95% routine, ≥ 98% urgent |
| Payload integrity | Cold-chain 2–8 °C, zero excursions; locked compartment, tamper event logged |
| Energy | ≤ 0.15 kWh per delivery; battery reserve ≥ 20% on return |
| Service quality | ≤ 1 human intervention per 20 deliveries; status message at dispatch, delay > 60 s, and arrival |

These are combined for routine decisions into a utility score (0–100) used in Tasks 3–4: U = 40·(on-time) + 30·(safety margin) + 15·(payload integrity) + 10·(energy efficiency) + 5·(service quality), where each term is normalised to 0–1. Two rules sit above the score. First, hard constraints — no collision, clearance, speed caps, correct recipient, temperature range — may never be violated to gain utility; an action predicted to violate one is forbidden, not merely penalised. Second, when expected utilities are close, the safer and more predictable action is preferred, because people around the robot also need to anticipate its behaviour.

## 5. Rational action versus merely successful action

A rational agent chooses, for each percept sequence, the action expected to maximise its performance measure given its knowledge and the information available at that time. Rationality is judged before the outcome is known, relative to what the agent could reasonably know. A successful action is judged after the outcome: the delivery arrived. The two can come apart in both directions, and confusing them leads to bad design and unfair evaluation.

- Rational but unsuccessful: the robot waits at a lift because the lift interface reports arrival in 20 s, which is the best expected choice; the lift then fails and the delivery is late. The decision was rational; the outcome was unlucky.
- Successful but irrational: the robot speeds at 1.0 m/s through a crowded corridor, happens not to hit anyone, and arrives early. It succeeded once, but it gambled with a hard safety constraint and would fail the performance measure over many deliveries.
- Rational and successful: the robot slows to 0.4 m/s near a wheelchair, reroutes around a blocked corridor, and arrives within the 10-minute routine deadline with clearance always ≥ 0.50 m.
This distinction matters for testing (Task 5): a single lucky run proves little. The strategy must be evaluated over repeated cases using the measures above, and decision traces must show that each choice was justified by the percepts available at that moment — for example, why waiting was preferred to rerouting given the lift estimate then available.

## 6. Worked specification example

Consider a routine medicine delivery, Pharmacy to Ward 4B, deadline 10 minutes (the route graph and distances are defined in Task 4: normal route 100 m). At 0.8 m/s the pure travel time is 100 / 0.8 = 125 s, leaving a large margin inside 600 s for yielding, lift waits and handover. That margin is exactly what makes safety affordable: the robot can slow to 0.4 m/s in a crowd or take a 105 m reroute and still be on time, so there is rarely a rational reason to hurry. For an urgent delivery (5-minute deadline) the same route at the urgent cap of 1.0 m/s takes 100 s, again leaving margin — urgency should be met mainly by priority and route choice, not by unsafe speed. These numbers are illustrative design values, stated so later tasks can compute with them.

## 6.1 Agent specification summary and rubric evidence

For marking traceability, Task 1 evidence is organised exactly as the brief requires: Section 1 identifies the AI problem and why an agent approach fits (2 marks), Sections 2–3 give PEAS plus percepts, actions, sensors and actuators (3 marks), and Sections 4–5 define measurable performance measures and distinguish rational from merely successful action (5 marks). Nothing in later tasks changes these definitions; Tasks 2–5 only apply them.

| Design decision | Reason | Measure protected |
|---|---|---|
| Redundant obstacle sensing | One occluded sensor must not blind the robot | 0 collisions, clearance ≥ 0.50 m |
| Recipient authentication before unlock | Arrival alone is not correct delivery | 100% correct handover |
| Temperature sensing in compartment | Medicines and samples degrade silently | 2–8 °C, zero excursions |
| Status messages at defined events | Staff need predictability without distraction | Service quality, ≤1 intervention/20 |
| Battery reserve floor 20% | A flat battery mid-corridor blocks others | Energy ≤0.15 kWh, availability |

A final specification point is failure behaviour: when percepts are contradictory, localisation is lost, or a sensor reports a fault, the specified action is to stop out of traffic flow and request help, not to guess. Specifying failure behaviour in Task 1 prevents later strategy choices from silently assuming perfect sensing — an assumption the brief explicitly rejects by stating sensor information may be incomplete or delayed.

## 7. Conclusion

The hospital assistant is an agent because it must perceive a changing, partially known environment and select sequential actions against measurable objectives. PEAS, the percept/action tables and the performance measures above form the contract against which environment analysis (Task 2), strategy selection (Task 3), problem formulation (Task 4) and testing (Task 5) are carried out.

## References

- Russell & Norvig, Artificial Intelligence: A Modern Approach, 4th ed., 2021.
- MLA01 Assignment 1 CO1 course brief (scenario, tasks, rubrics).
- Python 3.12.3; illustrative values labelled as such.
