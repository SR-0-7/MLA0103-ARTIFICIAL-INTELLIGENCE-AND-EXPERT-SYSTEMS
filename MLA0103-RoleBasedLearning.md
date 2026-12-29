# MLA0103 – Artificial Intelligence and Expert Systems (Slot A)
## Role-Based Learning Activity – Types of Agents

**Name:** A M RAKESH | **Register Number:** 192424393 | **Programme:** B.Tech AIDS (3rd Year), SIMATS | **Date:** 29-12-2026
**Session:** Session 3 – Role-based Learning: Types of Agents (also relevant to Session 4 Discussion)

## 1. Aim
Understand agent types by playing the role of each agent in one scenario: a hospital delivery robot carrying medicines, lab samples and emergency supplies. Roles: student = agent designer, robot = agent, hospital = environment, nurses/doctors/patients = users, faculty/peers = evaluator.

## 2. PEAS
- **Performance:** on-time delivery (routine 10 min, urgent 5 min), zero collisions, clearance >= 0.50 m, correct item/ward, payload 2-8 C, battery reserve >= 20%.
- **Environment:** corridors, wards, pharmacy, lifts, people, other robots; partly observable, stochastic, sequential, dynamic, continuous, multi-agent.
- **Actuators:** wheels/steering, braking, lift-call interface, locked compartment, display, speaker, status light.
- **Sensors:** camera, LiDAR/ultrasonic, encoders, RFID/barcode, temperature, battery, Wi-Fi messages.

## 3. Types of Agents
- **Simple reflex:** condition-action rules on current percept only (stop if obstacle < 0.50 m). Fast, but no memory; can loop or forget the goal.
- **Model-based reflex:** internal state + world model; remembers floor, item carried, lift status. Handles missing percepts, but no planning.
- **Goal-based:** explicit goal + search/planning; reroutes around a blocked corridor (e.g. P-A-E-C-W, 105 m). Treats all goal routes as equal.
- **Utility-based:** utility function (safety 40%, time 30%, energy 15%, service 10%, battery 5%); chooses highest expected utility under uncertainty. Best for hospital trade-offs.
- **Learning:** performance element, critic, learning element, problem generator; learns peak-hour crowding and lift behaviour from logged data, with hard safety rules always active.

## 4. Comparison
| Agent type | Memory | Action choice | Strength | Weakness |
|---|---|---|---|---|
| Simple reflex | None | Rules | Fast, simple | Loops, forgets |
| Model-based | Internal state | Rules + state | Handles partial observability | No planning |
| Goal-based | State + goal | Search | Flexible routes | Ignores quality |
| Utility-based | State + goal + utility | Max expected utility | Trade-offs, uncertainty | Weight design |
| Learning | Experience | Act + improve | Improves over time | Needs safe data |

## 5. Decision Trace (illustrative values, consistent with Assignment 1)
Urgent medicine to Ward 4B; corridor A-B blocked; lift uncertain. Reflex stops for safety; model records blockage; goal-based search finds 105 m reroute; utility-based compares service route utility 64.42 vs lift route 40.69 and takes the service route; delivery logged for learning.

## 6. Conclusion
Best design: utility-based agent with environment model, reflex safety rules underneath, and controlled learning from logged experience. Rational = maximising expected performance given percepts, not merely succeeding by luck.

## References
Russell & Norvig, Artificial Intelligence: A Modern Approach, 4th ed.; MLA0103 Sessions 3-4 course material. Hospital values are illustrative classroom values; no real hospital data used.
