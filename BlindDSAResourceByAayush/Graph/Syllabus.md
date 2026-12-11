# Complete Graphs & Graph Algorithms Master Syllabus — Infosys L3 Preparation (Python)

This is a standalone Graphs preparation roadmap, structured from fundamentals to advanced problem-solving. It covers graph theory, representations, traversal, shortest paths, connectivity, cycles, topological sorting, spanning trees, advanced algorithms, and Python-specific implementation skills.

**Scope:** Complete table of contents and practice roadmap only.

## Part 1: Graph Fundamentals
1. What is a graph?
2. Vertices (nodes) and edges
3. Directed vs. undirected graphs
4. Weighted vs. unweighted graphs
5. Connected vs. disconnected graphs
6. Cyclic vs. acyclic graphs
7. Simple graphs and multigraphs
8. Self-loops and parallel edges
9. Degree of a vertex (in-degree, out-degree, total degree)
10. Walk, trail, path, and cycle
11. Connected components
12. Strongly connected components
13. Graph density and sparsity
14. Complete graphs
15. Bipartite graphs
16. DAG (Directed Acyclic Graph)
17. Trees as special graphs
18. Important graph properties and terminology

## Part 2: Graph Representation
1. Adjacency matrix
2. Adjacency list
3. Edge list
4. Weighted adjacency list
5. Directed graph representation
6. Undirected graph representation
7. Building a graph from input
8. Converting between graph representations
9. Space and time complexity comparison
10. Choosing the right representation
11. Handling disconnected graphs
12. Handling duplicate edges and self-loops

## Part 3: Graph Traversal — BFS
1. Breadth-First Search fundamentals
2. Queue-based traversal
3. BFS from a single source
4. BFS across disconnected components
5. BFS level-order traversal
6. Shortest path in an unweighted graph
7. Distance array
8. Parent and predecessor tracking
9. Path reconstruction using BFS
10. Multi-source BFS
11. BFS on grids and matrices
12. Flood fill
13. Number of islands
14. Rotten oranges problem
15. Minimum steps problems
16. Word transformation problems
17. BFS in implicit graphs
18. State-space BFS
19. Bidirectional BFS
20. BFS complexity analysis

## Part 4: Graph Traversal — DFS
1. Depth-First Search fundamentals
2. Recursive DFS
3. Iterative DFS using a stack
4. DFS traversal order
5. DFS across disconnected components
6. Visited array and visitation states
7. Parent tracking
8. DFS tree and DFS forest
9. Entry and exit times
10. Back edges, tree edges, and cross edges
11. Cycle detection using DFS
12. Connected component identification
13. Path existence
14. Path enumeration
15. Grid-based DFS
16. Maze traversal
17. Flood fill using DFS
18. DFS on implicit graphs
19. Recursion depth and iterative alternatives
20. DFS complexity analysis

## Part 5: Cycle Detection
1. Cycle detection in undirected graphs
2. Cycle detection using BFS
3. Cycle detection using DFS
4. Parent-based cycle detection
5. Cycle detection in directed graphs
6. Three-state DFS (Unvisited, Visiting, Visited)
7. Recursion-stack method
8. Cycle detection using topological sorting
9. Self-loop detection
10. Parallel-edge considerations
11. Cycle detection in disconnected graphs
12. Cycle detection in grid graphs
13. Cycle detection in functional graphs
14. Finding an actual cycle, not just detecting one

## Part 6: Bipartite Graphs and Graph Coloring
1. Bipartite graph fundamentals
2. Two-coloring problem
3. Bipartite checking using BFS
4. Bipartite checking using DFS
5. Odd-length cycle relationship
6. Graph coloring fundamentals
7. M-coloring problem
8. Backtracking-based graph coloring
9. Minimum colors and chromatic number
10. Applications of bipartite graphs
11. Bipartite matching introduction
12. Detecting conflicts and grouping problems

## Part 7: Topological Sorting
1. DAG fundamentals
2. Topological ordering
3. Kahn's algorithm
4. In-degree-based processing
5. DFS-based topological sorting
6. Reverse postorder
7. Detecting cycles using Kahn's algorithm
8. Detecting whether ordering is unique
9. Course schedule problems
10. Task scheduling
11. Dependency resolution
12. Build-system dependency problems
13. Alien dictionary problem
14. All possible topological orderings
15. Topological sorting complexity

## Part 8: Shortest Path Algorithms
1. Shortest path fundamentals
2. Unweighted shortest path using BFS
3. Weighted shortest path
4. Positive and negative edge weights
5. Dijkstra's algorithm
6. Dijkstra using a priority queue
7. Lazy deletion in heaps
8. Distance relaxation
9. Parent tracking and path reconstruction
10. Bellman-Ford algorithm
11. Negative edge weights
12. Negative cycle detection
13. Floyd-Warshall algorithm
14. All-pairs shortest paths
15. Path reconstruction with Floyd-Warshall
16. DAG shortest paths
17. DAG longest paths
18. 0-1 BFS
19. Shortest path in a binary-weight graph
20. Bidirectional shortest path
21. Cheapest flights with limited stops
22. Network delay time
23. Minimum effort path
24. Shortest path in grids
25. Shortest path with additional state constraints
26. Comparing shortest path algorithms

## Part 9: Minimum Spanning Tree (MST)
1. Spanning tree fundamentals
2. Minimum spanning tree properties
3. Kruskal's algorithm
4. Edge sorting
5. Disjoint Set Union integration
6. Prim's algorithm
7. Prim using a priority queue
8. Minimum cost to connect all points
9. Disconnected graphs and minimum spanning forests
10. Unique vs. multiple MSTs
11. MST and cycle properties
12. Applications of MST
13. Kruskal vs. Prim comparison
14. MST complexity analysis

## Part 10: Disjoint Set Union (DSU / Union-Find)
1. DSU fundamentals
2. Parent array
3. Find operation
4. Union operation
5. Union by rank
6. Union by size
7. Path compression
8. Path halving
9. Amortized complexity
10. Connected component counting
11. Cycle detection using DSU
12. Kruskal's algorithm using DSU
13. Number of provinces
14. Redundant connection
15. Accounts merge
16. Dynamic connectivity
17. DSU with component metadata
18. Offline connectivity queries
19. DSU on grids
20. Common DSU implementation mistakes

## Part 11: Connected Components and Connectivity
1. Connected components in undirected graphs
2. Strongly connected components (SCC)
3. Kosaraju's algorithm
4. Tarjan's SCC algorithm
5. Graph transpose
6. Condensation graph
7. Articulation points
8. Bridges in undirected graphs
9. Discovery time and low-link values
10. Critical connections
11. Biconnected components
12. Edge connectivity
13. Vertex connectivity
14. 2-edge-connected components
15. Strong connectivity checking
16. Applications of connectivity algorithms

## Part 12: Advanced DFS Concepts
1. DFS timestamps
2. Discovery and finishing times
3. Low-link values
4. Back-edge identification
5. Euler tour technique
6. Entry and exit intervals
7. Ancestor-descendant relationships
8. Subtree intervals
9. DFS ordering
10. Rerooting introduction
11. DFS on trees vs. general graphs
12. Iterative simulation of recursive DFS

## Part 13: Graphs on Grids and Matrices
1. Grid as an implicit graph
2. Four-directional movement
3. Eight-directional movement
4. Boundary checking
5. Visited matrix
6. Number of islands
7. Maximum area of island
8. Surrounded regions
9. Number of enclaves
10. Distinct islands
11. Word search
12. Shortest path in a binary matrix
13. Rotten oranges
14. Walls and gates
15. Pacific Atlantic water flow
16. Multi-source BFS on grids
17. Weighted grid paths
18. Grid problems with obstacles
19. Grid problems with keys and doors
20. State-based grid traversal

## Part 14: Advanced Graph Algorithms
1. Eulerian path and circuit
2. Eulerian graph conditions
3. Hierholzer's algorithm
4. Hamiltonian path and cycle
5. Hamiltonian path using backtracking
6. Traveling Salesperson Problem introduction
7. Bridges and articulation points
8. SCC decomposition
9. Condensation DAG
10. Transitive closure
11. Floyd-Warshall for reachability
12. Transitive reduction introduction
13. Johnson's algorithm
14. A* search fundamentals
15. Heuristic-based shortest path
16. Bidirectional search
17. Minimum-cost flow introduction
18. Maximum flow fundamentals
19. Ford-Fulkerson algorithm
20. Edmonds-Karp algorithm
21. Bipartite maximum matching
22. Hopcroft-Karp introduction

## Part 15: Graph DP and State-Space Problems
1. DP on DAGs
2. Longest path in a DAG
3. Counting paths in DAGs
4. Shortest path in DAGs
5. DP over subsets of vertices
6. Bitmask DP for graph problems
7. Hamiltonian path using bitmask DP
8. Traveling Salesperson using bitmask DP
9. Tree DP vs. general graph DP
10. Memoization over graph states
11. State-space graph modeling
12. BFS with bitmask states
13. Shortest path with resource constraints
14. Shortest path with coupons or discounts
15. Shortest path with limited transitions
16. Game states represented as graphs

## Part 16: Specialized Graph Structures
1. Directed acyclic graphs
2. Functional graphs
3. Trees and forests
4. Bipartite graphs
5. Complete graphs
6. Sparse and dense graphs
7. Weighted graphs
8. Multigraphs
9. Complement graphs
10. Implicit graphs
11. Layered graphs
12. Residual graphs
13. Tournament graphs
14. Dependency graphs
15. State-transition graphs

## Part 17: Tries and Graph Connections
1. Trie fundamentals
2. Trie as a tree structure
3. Word dictionary problems
4. Prefix search
5. Word search using Trie
6. Word ladder and graph modeling
7. Word transformation graphs
8. Trie combined with DFS
9. Trie combined with backtracking
10. When Trie is preferable to graph traversal

## Part 18: Graph Problem-Solving Patterns
1. Reachability problems
2. Connected component problems
3. Shortest path problems
4. Multi-source BFS problems
5. Cycle detection problems
6. Topological ordering problems
7. Dependency resolution problems
8. Bipartite checking problems
9. Grid traversal problems
10. Union-Find problems
11. Minimum spanning tree problems
12. Critical edge and vertex problems
13. Path reconstruction problems
14. All-pairs path problems
15. Graph coloring problems
16. State-space search problems
17. Graph + heap combinations
18. Graph + DP combinations
19. Graph + binary search combinations
20. Graph + DSU combinations

## Part 19: Python-Specific Graph Mastery
1. Choosing lists, sets, and dictionaries
2. Adjacency list implementation
3. `collections.deque` for BFS
4. `heapq` for priority queues
5. `defaultdict` for graph construction
6. `set` for visited tracking
7. Efficient queue and stack operations
8. Recursive DFS limitations
9. Iterative DFS implementation
10. Tuple-based heap entries
11. Handling stale heap entries
12. Sorting edges efficiently
13. DSU class design
14. Efficient input parsing
15. Handling large graphs
16. Memory optimization
17. Avoiding accidental O(V^2) operations
18. Python recursion limit considerations
19. Avoiding mutable-state bugs
20. Writing reusable graph templates

## Part 20: Complexity Analysis
1. Vertex count V and edge count E
2. Adjacency list complexity
3. Adjacency matrix complexity
4. BFS complexity
5. DFS complexity
6. Cycle detection complexity
7. Topological sorting complexity
8. Dijkstra complexity
9. Bellman-Ford complexity
10. Floyd-Warshall complexity
11. Kruskal complexity
12. Prim complexity
13. DSU amortized complexity
14. SCC complexity
15. Bridge and articulation point complexity
16. Grid traversal complexity
17. Space complexity of recursion
18. Choosing algorithms based on constraints

## Part 21: Edge Cases and Testing
1. Empty graph
2. Single vertex
3. No edges
4. Disconnected graph
5. Fully connected graph
6. Self-loops
7. Parallel edges
8. Duplicate edges in input
9. Directed vs. undirected input
10. Negative edge weights
11. Zero-weight edges
12. Negative cycles
13. Multiple shortest paths
14. Multiple connected components
15. Isolated vertices
16. Large graph constraints
17. Deep DFS chains
18. Cyclic dependencies
19. Invalid source or destination
20. Disconnected MST inputs

## Part 22: Difficulty Classification
| Level | Topics |
|---|---|
| Beginner | Graph representation, BFS, DFS, components, basic cycle detection |
| Intermediate | Bipartite graphs, topological sort, Dijkstra, DSU, grid BFS/DFS |
| Advanced | Bellman-Ford, Floyd-Warshall, MST, SCC, bridges, articulation points |
| Expert | Max flow, matching, Eulerian paths, bitmask DP, A*, Johnson's algorithm |

## Recommended preparation order
1. Phase 1 — Foundations (Parts 1–2)
2. Phase 2 — Core traversal (Parts 3–6)
3. Phase 3 — Core algorithms (Parts 7–10)
4. Phase 4 — Connectivity (Parts 11–13)
5. Phase 5 — Advanced problem solving (Parts 14–18)
6. Phase 6 — Interview readiness (Parts 19–21)

## Practice target
A useful target is 200 graph problems.

## Essential problem checklist
- BFS and DFS traversal
- Number of connected components
- Number of islands
- Flood fill
- Rotten oranges
- Cycle detection in directed and undirected graphs
- Bipartite graph checking
- Course schedule
- Topological sorting
- Shortest path in an unweighted graph
- Dijkstra's algorithm
- Network delay time
- Bellman-Ford
- Floyd-Warshall
- Minimum spanning tree
- Kruskal's algorithm
- Prim's algorithm
- Disjoint Set Union
- Number of provinces
- Redundant connection
- Bridges in a graph
- Articulation points
- Strongly connected components
- Word ladder
- Shortest path in a binary matrix

**Preparation priority for Infosys L3:** Master graph representation, BFS, DFS, cycle detection, connected components, grid traversal, topological sorting, shortest paths, and DSU first. Then move to MST, SCC, bridges, and advanced graph DP.
