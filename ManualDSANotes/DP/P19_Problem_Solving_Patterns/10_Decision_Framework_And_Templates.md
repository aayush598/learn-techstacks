# 10. DP Decision Framework

## 5-step method
1. Identify objective: count/min/max/possible.
2. Define state (smallest info needed).
3. Write choices/transitions.
4. Set base cases.
5. Choose order + optimization.

## Common templates

### 1D prefix
```python
dp=[init]*(n+1)
dp[0]=base
for i in range(1,n+1):
  for choice in choices(i):
    dp[i]=combine(dp[i], dp[prev(i,choice)])
```

### 2D strings
```python
for i in range(1,n+1):
  for j in range(1,m+1):
    if match: ...
    else: ...
```

### Interval
```python
for L in range(2,n+1):
  for i in range(...):
    j=i+L-1
    for k in range(i,j): ...
```

### Knapsack
0/1 desc, unbounded asc.

## Debug checklist
- base case wrong?
- index off by one?
- wrong loop direction?
- impossible states initialized wrong?
- overflow/mod?
- forgot to take max over all end states?
