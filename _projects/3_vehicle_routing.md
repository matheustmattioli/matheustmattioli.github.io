---
layout: page
title: Heuristics for Vehicle Routing
description: Undergraduate research (FAPESP, concluded) on heuristics and lower bounds for vehicle routing problems.
importance: 3
category: Combinatorial Optimization
related_publications: true
---

During my BSc at UFSCar, I worked on **vehicle routing problems (VRPs)** with a FAPESP undergraduate research scholarship,
_Heuristics and Metaheuristics for Vehicle Routing Problems_
([grant 2020/06103-0](https://bv.fapesp.br/pt/bolsas/192623/heuristicas-e-meta-heuristicas-para-problemas-de-roteamento-de-veiculos/),
August 2020 – January 2023, including an extension), supervised by Prof. Mário César San Felice (UFSCar) together with Prof. Pedro H. D. B. Hokama (UNIFEI).
This project is concluded.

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
