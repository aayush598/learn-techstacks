# 9. Group / Choice / Dependency Knapsack

## 1. Group knapsack
Choose at most one from each group.
```python
# dp[w] best before group
for group in groups:
    nd=dp[:]
    for wt,val in group:
        for w in range(W,wt-1,-1):
            nd[w]=max(nd[w], dp[w-wt]+val)
    dp=nd
```

## 2. Multiple choice
exactly one from each group.

## 3. Dependency knapsack
Item requires prerequisite. Often tree DP.
Example: courses with prerequisites and profit.

## 4. Similar questions
- LC 1155 dice (choices per dice)
- shopping offers LC 638
- course selection with dependencies
- group knapsack GFG

## 5. Edge cases
- empty group
- must choose vs may choose
- conflicting dependencies
