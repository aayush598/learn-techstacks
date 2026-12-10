# 1. Unique Paths (Pattern: count paths in grid)

## 1. Problem
m x n grid. Start (0,0), end (m-1,n-1). Move only right or down. Count unique paths.

## 2. State
`dp[r][c] = number of ways to reach (r,c)`.

## 3. Transition
`dp[r][c] = dp[r-1][c] + dp[r][c-1]` (if inside grid)

## 4. Base
`dp[0][0]=1`
First row: only from left => 1
First col: only from top => 1

## 5. Code
```python
def uniquePaths(m, n):
    dp = [[0]*n for _ in range(m)]
    for r in range(m):
        for c in range(n):
            if r==0 and c==0:
                dp[r][c]=1
            else:
                dp[r][c] = (dp[r-1][c] if r>0 else 0) + (dp[r][c-1] if c>0 else 0)
    return dp[m-1][n-1]
```

Space optimized O(n):
```python
def uniquePaths(m,n):
    dp=[1]*n
    for r in range(1,m):
        for c in range(1,n):
            dp[c] = dp[c] + dp[c-1]
    return dp[n-1]
```

Math: need (m-1) downs and (n-1) rights total m+n-2 moves.
Answer = C(m+n-2, m-1).

## 6. Edge cases
- m==1 or n==1 => 1
- 1x1 => 1
- large result: use 64-bit/mod
- m,n up to 100 => DP easy; up to 10^6 => math/mod inverse

## 7. Similar questions / variations

### A) Unique Paths II with obstacles (LC 63)
if obstacle `dp[r][c]=0`.

### B) Minimum Path Sum (LC 64)
replace count with min cost.

### C) Unique Paths III (LC 980)
must visit every non-obstacle square once. Use backtracking/bitmask DP.

### D) Paths with diagonal moves
`dp[r][c]+=dp[r-1][c-1]`.

### E) Allowed moves: right, down, down-right
add third term.

### F) Count paths with exactly K turns
State: `dp[r][c][k][dir]`.

### G) Number of paths in matrix with k coins
`dp[r][c][coins]`.

### H) Path count with modulo
return mod 10^9+7.

### I) Rat in a maze (all 4 directions)
needs visited/backtracking because cycles possible.

### J) Dungeon Game (LC 174)
reverse DP from end.

### K) Cherry pickup / two persons
multi-agent state.

### L) Count paths from source to destination in DAG
graph DP.

## 8. Pattern
Grid counting where moves only go forward (right/down) => no cycles => DP works.
If moves can go all 4 directions without constraint, plain DP fails.

## 9. Practice
- LC 62 Unique Paths
- LC 63 Unique Paths II
- LC 64 Minimum Path Sum
- LC 980 Unique Paths III
- GFG Number of Unique Paths
