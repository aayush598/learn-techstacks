# 1. Fibonacci DP (Pattern: fixed-size previous dependency)

## 1. Core idea
When `f(n)` depends only on `f(n-1), f(n-2), ..., f(n-k)`, this is a 1D DP / linear recurrence.

Fibonacci:
- `F(0)=0, F(1)=1`
- `F(n)=F(n-1)+F(n-2)`

## 2. Why plain recursion is bad
Recursion tree repeats states.

For `F(5)`:
- `F(3)` computed multiple times
- `F(2)` computed many times

Time: `O(2^n)` approx.  
Space: recursion stack `O(n)`.

## 3. DP states
`dp[i] = ith Fibonacci number`.

## 4. Approaches

### A) Top-down memoization
```python
import sys
sys.set_int_max_str_digits(0)

def fib(n, memo=None):
    if memo is None:
        memo = {0: 0, 1: 1}
    if n in memo:
        return memo[n]
    memo[n] = fib(n-1, memo) + fib(n-2, memo)
    return memo[n]
```
- Time: `O(n)`
- Space: `O(n)` memo + `O(n)` stack

### B) Bottom-up tabulation
```python
def fib(n):
    if n <= 1:
        return n
    dp = [0] * (n + 1)
    dp[0], dp[1] = 0, 1
    for i in range(2, n + 1):
        dp[i] = dp[i-1] + dp[i-2]
    return dp[n]
```
- Time: `O(n)`
- Space: `O(n)`

### C) Space optimized (best for interviews)
```python
def fib(n):
    if n <= 1:
        return n
    a, b = 0, 1  # F(0), F(1)
    for _ in range(2, n + 1):
        a, b = b, a + b
    return b
```
- Time: `O(n)`
- Space: `O(1)`

### D) Matrix power (for very large n)
\[
\begin{bmatrix}F(n+1)\\F(n)\end{bmatrix}=
\begin{bmatrix}1&1\\1&0\end{bmatrix}^n
\begin{bmatrix}1\\0\end{bmatrix}
\]
Use binary exponentiation: `O(log n)`.

```python
def mul(A, B):
    return [
        [A[0][0]*B[0][0] + A[0][1]*B[1][0], A[0][0]*B[0][1] + A[0][1]*B[1][1]],
        [A[1][0]*B[0][0] + A[1][1]*B[1][0], A[1][0]*B[0][1] + A[1][1]*B[1][1]],
    ]

def mat_pow(M, p):
    R = [[1, 0], [0, 1]]
    while p:
        if p & 1:
            R = mul(R, M)
        M = mul(M, M)
        p >>= 1
    return R

def fib_log(n):
    if n == 0:
        return 0
    return mat_pow([[1, 1], [1, 0]], n - 1)[0][0]
```

## 5. Edge cases
- `n = 0` -> 0
- `n = 1` -> 1
- negative `n` -> usually invalid (ask interviewer)
- very large `n` (10^6): iterative O(n) in C++ ok, Python may be slow; O(log n) better
- answer modulo `10^9+7` if asked:
  `a, b = b % mod, (a + b) % mod`
- Python recursion limit: `sys.setrecursionlimit` is risky; prefer iterative
- integer overflow in C++/Java: use long long / long / BigInteger

## 6. Common mistakes
- wrong base cases
- using recursion for large n in Python
- forgetting modulo at every step
- off-by-one loop (`range(2, n)` misses n)

## 7. Question patterns / similar questions

### Pattern A: Same recurrence, different base
1. **Fibonacci Number (LC 509)**
2. **Tribonacci (LC 1137)**: `T(n)=T(n-1)+T(n-2)+T(n-3)`, base `0,1,1`
3. **Lucas numbers**: `L(0)=2,L(1)=1,L(n)=L(n-1)+L(n-2)`
4. **Custom recurrence**: `f(n)=2*f(n-1)+3*f(n-2)`

Template:
```python
def linear3(n):
    if n == 0: return 0
    if n < 3: return 1
    a,b,c = 0,1,1
    for _ in range(3, n+1):
        a,b,c = b,c,a+b+c
    return c
```

### Pattern B: "Ways to reach" (same as fib)
5. **Climbing Stairs (LC 70)**: ways = `dp[i-1]+dp[i-2]`
6. **N-th step with 1/2 jumps**
7. **Tiling 2xN with 2x1 dominoes**: `dp[n]=dp[n-1]+dp[n-2]`
8. **Count binary strings without consecutive 1s** (fib-like)

How to recognize: one move uses 1 unit, other uses 2 units.

### Pattern C: Min/max cost with 2 choices
9. **Min Cost Climbing Stairs (LC 746)**
10. **Frog Jump (GFG/CS)**: min energy
11. **House Robber**: `max(dp[i-1], dp[i-2]+nums[i])`

Same dependency window, different operator (`+` count, `min` cost, `max` profit).

### Pattern D: Modulo answer
12. **Count ways modulo 1e9+7**
13. **Large Fibonacci modulo M** (Pisano period / fast doubling)

```python
MOD = 10**9 + 7
def fib_mod(n):
    a,b = 0,1
    for _ in range(n):
        a,b = b, (a+b) % MOD
    return a
```

### Pattern E: Very large n
14. **Fibonacci with n <= 10^18** -> matrix power / fast doubling
15. **Linear recurrence with k states** -> matrix exponentiation

Fast doubling formulas:
- `F(2k) = F(k)*(2*F(k+1)-F(k))`
- `F(2k+1) = F(k+1)^2 + F(k)^2`

### Pattern F: Count sequences / DP on states
16. **Decode ways** (depends on i-1, i-2 with conditions)
17. **Domino and Tromino Tiling (LC 790)** (linear recurrence)
18. **Student attendance record** (state machine but can derive recurrence)

## 8. How to identify this pattern quickly
- "ways to reach nth step"
- "depends on previous 1/2/3 items"
- "minimum cost to come to i from i-1/i-2"
- recurrence in problem statement

Checklist:
- state? `dp[i]`
- previous states needed? i-1,i-2
- operator? + / min / max
- base? smallest i
- answer? dp[n] / max(dp)

## 9. Mini practice set
- LC 509 Fibonacci Number
- LC 70 Climbing Stairs
- LC 746 Min Cost Climbing Stairs
- LC 1137 N-th Tribonacci Number
- GFG Count ways to reach Nth stair
- GFG Fibonacci using DP
