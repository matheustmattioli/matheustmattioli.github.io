---
layout: page
title: Heuristics for Vehicle Routing
description: Undergraduate research (FAPESP) on heuristics and lower bounds for vehicle routing problems.
importance: 3
category: combinatorial optimization
related_publications: true
---

From 2020 to 2023, I had a FAPESP undergraduate research scholarship at UFSCar to work on **vehicle routing problems (VRPs)**.
I implemented heuristics and metaheuristics in Python for several variants of the problem:

- **Capacitated VRP (CVRP):** GRASP with clustering and Variable Neighbourhood Descent (2-opt and 3-opt local search).
  Code: [ic-cvrp-heuristic](https://github.com/matheustmattioli/ic-cvrp-heuristic)
- **Green VRP (GVRP):** GRASP with Variable Neighbourhood Search and greedy path clustering.
  Code: [ic-multi-obj-gvrp](https://github.com/matheustmattioli/ic-multi-obj-gvrp)
- **Traveling Salesman Problem with Drone (TSP-D):** GRASP with a randomized greedy construction and local search.
  Code: [ic-tspd](https://github.com/matheustmattioli/ic-tspd)

I also co-authored a paper on spanning cover inequalities for the CVRP, which received the **Best Paper award**
at the Theory of Computation Meeting (ETC 2021).

{% cite arcencio2021spanning %}
