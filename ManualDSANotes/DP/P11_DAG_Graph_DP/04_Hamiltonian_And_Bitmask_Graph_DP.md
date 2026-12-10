# 4. Graph Bitmask DP

## 1. State
`dp[mask][u]` best/count to visit mask ending at u.

## 2. Question bank
- LC 847 Shortest Path Visiting All Nodes
- LC 943 Find the Shortest Superstring
- TSP
- Hamiltonian path exists/count
- LC 864 Shortest Path to Get All Keys
- Minimum cost to visit all nodes

## 3. Edge cases
- disconnected components
- n small (<=15/20)
- multi-source start
- can revisit nodes? (847 allows revisits)

## 4. BFS vs DP
Use BFS when each move cost 1 in state graph.
