# 28. Multi-Objective, Tie-Breaking, Reconstruction, Space Optimization, Large N

## A) DP with multiple objectives and tie-breaking
Optimize more than one metric.

Examples:
1. max reward
2. min selections among max reward
3. lexicographically smallest sequence

### Technique
Store tuple/state: `(reward, -cost, -count, ...)` and compare.
Or compare manually.

```python
# maximize score, then minimize picks
best = (-10**9, 10**9)
cand = (score, picks)
if cand[0] > best[0] or (cand[0] == best[0] and cand[1] < best[1]):
    best = cand
```

### Questions
1. Max sum and among them minimize number of selected elements. (Medium)
2. Min cost and among them minimize number of jumps. (Medium)
3. Max reward and among ties choose lexicographically smallest sequence. (Hard)
4. Count ways to achieve maximum possible score. (Hard)
5. Min operations among all solutions achieving specified reward. (Hard)
6. Max score with minimum number of consecutive selections. (Hard)
7. Optimal sequence under 3 priorities: max reward, min cost, min length. (Hard)
8. Max value and number of ways to achieve it. (Hard)
9. Min cost path and count all min-cost paths. (Hard)
10. Recover lexicographically smallest solution satisfying multiple criteria. (Hard)

---

## B) DP with reconstruction
Return actual choices/path, not just value.

### Methods
- store `parent[i]` / `choice[i]`
- store predecessor in transition
- if space-optimized, keep checkpoints or recompute

```python
# min cost jump path
parent = [-1] * n
for i in range(1, n):
    for j in range(i):
        cand = dp[j] + cost(j,i)
        if cand < dp[i]:
            dp[i] = cand
            parent[i] = j
# reconstruct
path=[]; cur=n-1
while cur!=-1:
    path.append(cur); cur=parent[cur]
path.reverse()
```

### Questions
1. Print elements forming maximum non-adjacent sum. (Easy)
2. Print minimum-cost sequence of jumps. (Medium)
3. Print operations to reduce N to 1 optimally. (Medium)
4. Print maximum-sum contiguous subarray. (Easy)
5. Print positions selected in exactly-K selection problem. (Medium)
6. Print lexicographically smallest maximum-score sequence. (Hard)
7. Recover all optimal decisions when multiple same-score solutions exist. (Hard)
8. Recover optimal sequence after reducing DP space complexity. (Hard)
9. Recover min-cost path when multiple predecessors produce equal costs. (Hard)
10. Recover optimal sequence satisfying multiple tie-breaking conditions. (Hard)

---

## C) Space-optimized 1D DP
Keep only needed previous states.

### Safe when
current depends on fixed previous window (i-1,i-2,...,i-k) or fixed previous row.

### Unsafe/careful when
need full table for reconstruction or random previous access.

### Examples
```python
# Fibonacci / stairs: O(1)
a,b=0,1
for _ in range(2,n+1):
    a,b=b,a+b
```

```python
# rolling array for k window
from collections import deque
# keep last k dp values
```

### Questions
1. Solve Fibonacci with constant auxiliary space. (Easy)
2. Solve climbing stairs with constant auxiliary space. (Easy)
3. Solve minimum energy frog jump with constant auxiliary space. (Easy)
4. Optimize House Robber space complexity. (Easy)
5. Optimize maximum subarray DP space complexity. (Easy)
6. Optimize K-step recurrence while preserving required previous states. (Medium)
7. In-place DP updates without corrupting previous dependencies. (Hard)
8. Reduce memory for multi-state 1D recurrence. (Hard)
9. Recover optimal sequence without storing complete DP table. (Hard)
10. Determine minimum possible auxiliary memory for a given 1D recurrence. (Hard)

---

## D) Large N / Recurrence-based 1D DP
When N too big for O(N) loop, use recurrence math.

### Concepts
linear recurrence, constant/periodic coefficients, modular arithmetic, repeated transition patterns, matrix exponentiation.

For `f(n)=a1*f(n-1)+...+ak*f(n-k)`, build k x k transition matrix and power it.

```python
# matrix exponentiation skeleton
MOD=10**9+7

def mat_mul(A,B):
    n=len(A); m=len(B[0]); k=len(B)
    C=[[0]*m for _ in range(n)]
    for i in range(n):
        for p in range(k):
            if A[i][p]==0: continue
            for j in range(m):
                C[i][j]=(C[i][j]+A[i][p]*B[p][j])%MOD
    return C

def mat_pow(M,e):
    n=len(M); R=[[1 if i==j else 0 for j in range(n)] for i in range(n)]
    while e:
        if e&1: R=mat_mul(R,M)
        M=mat_mul(M,M); e//=2
    return R
```

### Questions
1. Calculate Nth Fibonacci for very large N. (Medium)
2. Recurrence depending on previous three values for very large N. (Medium)
3. Recurrence result modulo a large prime. (Medium)
4. Recurrence with periodic transition coefficients. (Hard)
5. Nth term of custom fourth-order recurrence. (Hard)
6. Calculate recurrence when N is as large as 10^18. (Hard)
7. Sum of first N recurrence terms for very large N. (Hard)
8. Recurrence with multiple initial conditions and modular restrictions. (Hard)

## Common mistakes
- tie-breaking in wrong priority order
- losing parent info after space optimization
- matrix order wrong
- modulo on negative numbers
- using O(N) when N is 10^18
