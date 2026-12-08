# AI Farm Station

**CS3081 — Artificial Intelligence | Effat University | Fall 2026**

A constraint-based intelligent agent for crop planning and fault-aware irrigation under a limited weekly water budget. This team project is at the documented design and proposed evaluation stage.

## Overview
The proposed system coordinates two planting zones, soil-moisture sensors, a water tank, a pump and valves. It combines symbolic and probabilistic AI to make explainable decisions despite conflicting farming rules and unreliable readings.

## AI methodology
| Module | Approach |
| --- | --- |
| Crop planning | Weighted CSP, AC-3, backtracking, MRV, LCV, forward checking and min-conflicts |
| Uncertainty | Bayesian network with hand-set conditional probabilities and variable elimination |
| Safety | Horn clauses, forward chaining to permit actions, backward chaining to explain decisions |
| Scheduling | A* search over a seven-day horizon, replanned daily, with separate tank and budget tracking |

## Architecture
![Proposed architecture and methodology](docs/architecture-overview.png)

## Evaluation plan
The proposed evaluation uses eight simulation scenarios with ten seeds each, including budget reductions and sensor faults. Targets include zero hard-constraint violations, at least 90% fault detection, at most 10% false alarms, and at least 20% less water than the fixed-timer baseline. These are targets, not verified results.

## Documentation
- [Project description](docs/project-description.pdf)
- [Literature review](docs/literature-review.pdf)
- [Proposed solution and architecture](docs/proposed-solution.pdf)

## Team and status
Ghalia, Bayan, Remas and Ghala. Instructor: Dr. Naila Marir. The supplied reports document the design; source code and measured evaluation results are not included. See the original reports for references and AI-assistance disclosures.
