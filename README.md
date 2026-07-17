# Mathematical Modeling
## Description 
Developed a small application using any languages (our group chose Python) to integrate Integer Linear Programming (ILP) and Binary Decision Diagrams (BDDs) for analyzing 1-safe Petri nets

## Requirements
1) PNML parsing - Implement a parser that reads a 1-safe Petri net from a standard PNML file

2) Explicit reachability - Implement breadth-first search (BFS) or depth-first search (DFS) to enumerate all reachable markings starting
from the initial marking

3) BDD-based reachability - Encode markings symbolically using Binary Decision Diagrams (BDDs)

4) ILP + BDD deadlock detection - Combine ILP formulation and the BDD obtained in Task 3 to detect a deadlock if it exists

5) Reachable optimization -  Given a linear objective function maximize c<sup>T</sup> M, M ∈ Reach($$M_0$$), determine a reachable marking if it exists that optimizes
the objective function

More details:
https://github.com/NguyenHieu267/MaThematical_Modeling_Assignment/blob/main/ASSIGNMENT.pdf
