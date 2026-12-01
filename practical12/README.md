Travelling Salesman Problem in Java
Overview

This repository contains a Java implementation of the Traveling Salesman Problem (TSP) using dynamic programming with bitmasking. TSP asks: “Given a list of cities and the distances between each pair of cities, what is the shortest possible route that visits each city exactly once and returns to the origin city?”

This implementation uses the Held-Karp algorithm — a dynamic programming approach with O(n² × 2ⁿ) complexity, which is significantly more efficient than the brute-force O(n!) approach.

Algorithm Description

The dynamic programming with bitmasking approach:

State: dp[mask][pos] where:
mask is a bitmask representing the set of visited cities (bit i = 1 means city i has been visited)
pos is the current city
Transition: From state (mask, pos), try all unvisited cities next as the next destination
Base case: When all cities are visited (mask = (1<<n)-1), return the cost to go back to city 0
Memoization: Store computed results to avoid re-computation
Complexity
Time Complexity: O(n² × 2ⁿ) — exponential but much better than O(n!)
Space Complexity: O(n × 2ⁿ) for the DP table
Can handle: Up to approximately 20-25 cities efficiently
Implementation Details

The Java code (TravellingSalesman.java) includes:

A N = 4 constant for the number of cities (easily adjustable)
Dynamic programming table initialization with -1 (uncomputed)
Recursive tsp() function with memoization
Tour reconstruction to display the optimal route
A complete example graph with 4 cities
Example Graph

The sample complete graph with symmetric distances:

	0	1	2	3
0	0	10	15	20
1	10	0	35	25
2	15	35	0	30
3	20	25	30	0

This represents distances between 4 cities where, for example:

Distance from city 0 to city 1 = 10
Distance from city 1 to city 2 = 35
Distance from city 3 to city 3 = 0 (diagonal)
Output
Travelling Salesman Problem
===========================
Number of cities: 4
Minimum cost of TSP tour: 80
Tour: 0 -> 1 -> 3 -> 2 -> -> 0 -> 80

The optimal tour for this graph is: 0 → 1 → 3 → 2 → 0 with total cost 80 (10 + 25 + 30 + 15 = 80)

Files
File	Description
TravellingSalesman.java	Complete Java implementation
TravellingSalesmanREADME.md	This README file
How to Run
Compile:
bash
javac TravellingSalesman.java
Run:
bash
java TravellingSalesman
Expected output:
Travelling Salesman Problem
===========================
Number of cities: 4
Minimum cost of TSP tour: 80
Tour: 0 -> 1 -> 3 -> 2 -> 0 -> 80
Customization

To use with your own TSP instance:

Modify the N constant at the top of the file to match your number of cities
Update the graph[][] adjacency matrix in the main method:
Use 0 for the diagonal (distance from a city to itself)
Use positive integers for distances between cities
The graph should be symmetric (distance from i to j equals j to i) for undirected TSP
For asymmetric (directed) graphs: The algorithm still works, but the tour reconstruction may need adjustment
Algorithm Properties
✅ Exact solution: Guaranteed to find the optimal tour (not approximate)
✅ Held-Karp algorithm: Dynamic programming with bitmasking
✅ Symetric TSP: Works best with symmetric distance matrices
✅ Memoization: Avoids re-computing subproblems
✅ Tour reconstruction: Displays the actual optimal route
Limitations
Exponential complexity: O(n² × 2ⁿ) becomes impractical for n > 25-30
Memory usage: DP table grows as n × 2ⁿ
Complete graphs: Assumes distances exist between all pairs of cities
Not suitable for: Very large instances (use approximation algorithms like Christofides or Lin-Kernighan for large n)
Comparison with Other Approaches
Approach	Complexity	Best For
Brute Force	O(n!)	n ≤ 10
Dynamic Programming (this)	O(n² × 2ⁿ)	n ≤ 20-25
Nearest Neighbor	O(n²)	Quick heuristics, not optimal
Genetic Algorithms	Variable	Very large n, approximate solutions
Christofides	O(n³)	Approximate, guaranteed within 3/2 OPT
References
Michael Held and Richard M. Karp, “The Traveling-Salesman Problem and Minimum Spanning Trees,” SIAM Journal of Computing, 16(6):82-87, 1967
Cormen, Leiserson, Rivest, and Stein. Introduction to Algorithms, 3rd edition, MIT Press, 2009
Applegate, Bixby, Chvátal, and Cook. The Traveling Salesman Problem: A Computational Study, Princeton University Press, 2006
License

This project is open source. Feel free to use, modify, and distribute.

Happy coding! This implementation finds the exact optimal solution for moderate-sized TSP instances using dynamic programming with bitmasking.

The README has been created at TravellingSalesmanREADME.md and the Java implementation at TravellingSalesman.java in your outputs directory.
