# P00 — How to Use These Graph Notes (Easy)

## What these notes are
- One file per syllabus part (`P01` to `P22`).
- Format: question, easy explanation, input, output, procedure/table, and easy Python code.
- Focus: understanding + interview-ready graph patterns.

## Study order
1. `P01_GraphFundamentals.md`
2. `P02_GraphRepresentation.md`
3. `P03_BFSTraversal.md`
4. `P04_DFSTraversal.md`
5. `P05_CycleDetection.md`
6. `P06_BipartiteAndColoring.md`
7. `P07_TopologicalSorting.md`
8. `P08_ShortestPathAlgorithms.md`
9. `P09_MinimumSpanningTree.md`
10. `P10_DisjointSetUnion.md`
11. `P11_ConnectivityAndSCC.md`
12. `P12_AdvancedDFSConcepts.md`
13. `P13_GridGraphs.md`
14. `P14_AdvancedGraphAlgorithms.md`
15. `P15_GraphDPAndStateSpace.md`
16. `P16_SpecializedGraphStructures.md`
17. `P17_TriesAndGraphConnections.md`
18. `P18_GraphProblemSolvingPatterns.md`
19. `P19_PythonGraphMastery.md`
20. `P20_ComplexityAnalysis.md`
21. `P21_EdgeCasesAndTesting.md`
22. `P22_DifficultyLadder.md`

## How to solve a graph question
1. Identify graph type: directed/undirected, weighted/unweighted, grid/implicit.
2. Choose representation: adjacency list is default.
3. Choose algorithm:
   - shortest path in unweighted graph -> BFS
   - connected components -> BFS/DFS/DSU
   - dependencies/order -> topological sort
   - weighted shortest path -> Dijkstra/Bellman-Ford
   - minimum connect cost -> MST
4. Track visited/state correctly.
5. Check edge cases: disconnected graph, self-loop, invalid node.

## Common Python tools
- `deque` for BFS queue
- `heapq` for Dijkstra/Prim
- `set` for visited
- `dict/list` for adjacency list
- recursion limit / iterative DFS for deep graphs
