# 4. Tree + Knapsack / Subtree Merging

## 1. Idea
`dp[u][k]` = best answer in subtree of u using k nodes/weight.
Merge children one by one.

## 2. Pattern
```python
dp[u][0]=...
for child in children:
    ndp = copy(dp[u])
    for a in range(size_u+1):
        for b in range(size_v+1):
            ndp[a+b]=best(ndp[a+b], merge(dp[u][a],dp[v][b]))
    dp[u]=ndp
```

## 3. Question bank
- GFG Tree Knapsack
- Select nodes in tree with budget
- LC 2581 Count Number of Possible Root Nodes
- Appleman and Tree style
- course prerequisites with max courses
- choose k connected nodes (hard)

## 4. Edge cases
- must pick root
- N^2 merge with subtree sizes optimization
- negative values
