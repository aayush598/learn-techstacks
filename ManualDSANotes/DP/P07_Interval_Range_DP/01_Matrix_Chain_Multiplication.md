# 1. Matrix Chain Multiplication (MCM Pattern)

## 1. Problem
Given matrices A1..An where Ai has dimension `p[i-1] x p[i]`, find minimum scalar multiplications to compute product.

## 2. Why DP
Different parenthesizations give different costs.
Example: A(10x30), B(30x5), C(5x60)
- (AB)C = 10*30*5 + 10*5*60 = 1500 + 3000 = 4500
- A(BC) = 30*5*60 + 10*30*60 = 9000 + 18000 = 27000

## 3. State
`dp[i][j] = min cost to multiply matrices i..j` (1-based).

## 4. Transition
Try last split k between i and j:
`dp[i][j] = min(dp[i][k] + dp[k+1][j] + p[i-1]*p[k]*p[j])`

## 5. Base
`dp[i][i] = 0`.

## 6. Code
```python
def matrixChainOrder(p):
    n = len(p)-1
    dp = [[0]*(n+1) for _ in range(n+1)]
    for length in range(2, n+1):          # interval length
        for i in range(1, n-length+2):
            j = i+length-1
            dp[i][j] = float('inf')
            for k in range(i, j):
                cost = dp[i][k] + dp[k+1][j] + p[i-1]*p[k]*p[j]
                if cost < dp[i][j]:
                    dp[i][j] = cost
    return dp[1][n] if n>=1 else 0
```

## 7. Edge cases
- one matrix => 0
- two matrices => one multiplication
- empty array
- incompatible dimensions (invalid input)
- large n (n<=100 => O(n^3) ok)

## 8. Question bank (same pattern)

### A) Matrix Chain Multiplication (GFG)
base.

### B) Print bracketed optimal MCM
store split table.
```python
split=[[0]*(n+1) for _ in range(n+1)]
# when update dp[i][j], split[i][j]=k
# reconstruct recursively
```

### C) Boolean Parenthesization (GFG/LC 241 style count)
split by operator.

### D) Burst Balloons (LC 312)
choose last burst in interval.

### E) Minimum Score Triangulation (LC 1039)
choose third vertex.

### F) Minimum cost to cut stick (LC 1547)

### G) Palindrome partitioning II (LC 132)
partition prefix/interval.

### H) Egg Dropping (GFG/LC 887)
`dp[e][f]=1+min(max(dp[e-1][x-1], dp[e][f-x]))`.

### I) Scramble String (LC 87)

### J) Stone merge / minimum cost to merge stones (LC 1000)

### K) Remove Boxes (LC 546) 3D interval.

### L) Strange Printer (LC 664)

### M) Minimum cost tree from leaf values (LC 1130)

### N) Super Egg Drop optimization
binary search on DP.

## 9. Recognition
- "split interval into two parts"
- "try all possible last operation"
- "parenthesization"
- answer depends on solving left and right subintervals

## 10. Template
```python
for L in range(2,n+1):
  for i in range(...):
    j=i+L-1
    for k in range(i,j):
      dp[i][j]=best(dp[i][j], dp[i][k]+dp[k+1][j]+cost(i,k,j))
```
