# 5. Component DAG / DP after SCC

## 1. SCC compression
If graph has cycles, compress SCC into DAG (condensation). Each SCC becomes node.

## 2. Use
- DP on components
- count reachable / max value collectable

## 3. Question bank
- Coin collector (CSES)
- Reachable nodes in DAG
- SCC + DAG longest path
- LC 1857 has cycle check

## 4. Edge cases
- self loops
- large components
- component weight aggregation
