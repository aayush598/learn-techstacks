# P01 — DP Fundamentals (DP-Only, Easy)

## 1) What is DP?
DP (Dynamic Programming) solves a problem by:
- breaking it into smaller subproblems
- storing answers of subproblems
- reusing stored answers

DP works best when:
- **Overlapping subproblems**: same subproblem appears again
- **Optimal substructure**: best answer can be built from best smaller answers

---

## Example A: Overlapping subproblems (Fibonacci)

### Question
Find `F(5)` using DP.

### Input
`n = 5`

### Output
`5`

### Procedure
`F(5)=F(4)+F(3)`, `F(4)=F(3)+F(2)` so `F(3)` repeats.

| i | dp[i] |
|---|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 1 |
| 3 | 2 |
| 4 | 3 |
| 5 | 5 |

```python
def fibonacci(n):
    # dp[i] = ith Fibonacci number
    dp = [0] * (n + 1)

    if n >= 1:
        dp[1] = 1

    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]  # use previous two answers

    return dp[n]


# Example
print(fibonacci(5))  # 5
```

---

## 2) DP vs Recursion (same problem, DP stores)
Plain recursion repeats work. DP (memo/tab) stores work.

### Question
Compute Fibonacci of `n=6`.

### Input
`n=6`

### Output
`8`

### Procedure (memo DP)
| call | stored? | result |
|---|---|---:|
| F(6) | no | F(5)+F(4)=8 |
| F(5) | no | 5 |
| F(4) | no | 3 |
| F(3) | no | 2 |
| F(2) | no | 1 |

```python
def fib_memo(n, memo=None):
    # dp state = n, dp value = fib(n)
    if memo is None:
        memo = {}
    if n in memo:
        return memo[n]
    if n <= 1:
        memo[n] = n
        return n
    memo[n] = fib_memo(n - 1, memo) + fib_memo(n - 2, memo)
    return memo[n]

print(fib_memo(6))  # 8
```

---

## 3) State, transition, base case

### Question
Minimum cost to reach end of `cost=[10,15,20]`, can come from 1 or 2 steps back. Start before array.

### Input
`cost=[10,15,20]`

### Output
`15`

### Procedure
State: `dp[i]=min cost to reach step i (top is n)`
Base: `dp[0]=0, dp[1]=0`
Transition: `dp[i]=min(dp[i-1]+cost[i-1], dp[i-2]+cost[i-2])`

| i | dp[i] |
|---:|---:|
| 0 | 0 |
| 1 | 0 |
| 2 | min(0+15,0+10)=10 |
| 3 | min(10+20,0+15)=15 |

```python
def min_cost_climbing_stairs(cost):
    n = len(cost)

    # dp[i] = minimum cost to reach step i
    dp = [0] * (n + 1)
    dp[0] = 0
    dp[1] = 0

    for i in range(2, n + 1):
        come_from_one_step = dp[i - 1] + cost[i - 1]
        come_from_two_steps = dp[i - 2] + cost[i - 2]
        dp[i] = min(come_from_one_step, come_from_two_steps)

    return dp[n]


# Example
print(min_cost_climbing_stairs([10, 15, 20]))  # 15
```

---

## 4) Count ways (DP type change)

### Question
Count ways to reach step `n=4` with jumps 1 or 2.

### Input
`n=4`

### Output
`5`

### Procedure
State: `dp[i]=ways to reach i`
Transition: `dp[i]=dp[i-1]+dp[i-2]`

| i | dp[i] |
|---:|---:|
| 0 | 1 |
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 5 |

```python
def ways(n):
    dp = [0] * (n + 1)
    dp[0] = 1
    dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]

print(ways(4))  # 5
```

---

## 5) DP vs Greedy (why greedy can fail)

### Question
Coin change minimum coins. Coins `[1,3,4]`, amount `6`.

### Input
`coins=[1,3,4], amount=6`

### Output
`2` (3+3)

### Procedure
Greedy picks 4 first -> `4+1+1` (3 coins), wrong.
DP checks all.

| amount | dp[amount] |
|---:|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 2 |
| 3 | 1 |
| 4 | 1 |
| 5 | 2 |
| 6 | 2 |

```python
def min_coins(coins, amount):
    # dp[a] = min coins to make amount a
    INF = 10**9
    dp = [INF] * (amount + 1)
    dp[0] = 0
    for a in range(1, amount + 1):
        for c in coins:
            if a - c >= 0:
                dp[a] = min(dp[a], dp[a - c] + 1)
    return -1 if dp[amount] == INF else dp[amount]

print(min_coins([1,3,4], 6))  # 2
```

---

## 6) Reconstruction (get actual answer)

### Question
Find max sum non-adjacent and also which indices.

### Input
`arr=[3,2,7,10]`

### Output
`13, [0,3]`

### Procedure
dp=[3,3,10,13], pick 10 at index3 (3+10 > 3), skip index2,1, pick index0.

```python
def max_sum_non_adjacent(arr):
    n = len(arr)
    if n == 0:
        return 0, []
    dp = [0] * n
    dp[0] = arr[0]
    if n > 1:
        dp[1] = max(arr[0], arr[1])
    for i in range(2, n):
        dp[i] = max(dp[i - 1], arr[i] + dp[i - 2])

    # reconstruct
    res = []
    i = n - 1
    while i >= 0:
        take = arr[i] + (dp[i - 2] if i >= 2 else 0)
        skip = dp[i - 1] if i >= 1 else 0
        if take >= skip:
            res.append(i)
            i -= 2
        else:
            i -= 1
    res.reverse()
    return dp[n - 1], res

print(max_sum_non_adjacent([3,2,7,10]))  # (13, [0, 3])
```

## Key takeaways
- Define state clearly.
- Write transition before code.
- Base case mistakes cause most DP bugs.
- Optimize space only after correct DP.

---

## 7) State Space / Evaluation Order / Impossible States

### Question
Given coin values `[2,3]`, can we form sum `1`? Show impossible-state handling.

### Input
`coins=[2,3], target=1`

### Output
`False`

### Procedure
State: `dp[s]` = possible to form sum `s`.
State space is `s=0..target`. Evaluate increasing `s` because `dp[s]` depends on smaller sums.
Initialize possible base `dp[0]=True`, others `False` (impossible until proven).

| s | can form? | reason |
|---:|---:|---|
|0|True|empty |
|1|False|no coin fits|

```python
def can_form(coins, target):
    dp = [False] * (target + 1)
    dp[0] = True  # base
    for s in range(1, target + 1):  # evaluation order
        for c in coins:
            if s - c >= 0 and dp[s - c]:
                dp[s] = True
                break
    return dp[target]

print(can_form([2,3], 1))  # False
```

---

## 8) DP Invariant + State Minimization

### Question
Climbing stairs: count ways to reach `n` using 1 or 2 steps, but store only needed states.

### Input
`n=5`

### Output
`8`

### Procedure
Invariant before computing `i`: `a=dp[i-2], b=dp[i-1]` are correct.
We don't keep whole array (state minimization).

| i | a=dp[i-2] | b=dp[i-1] | cur=dp[i] |
|---:|---:|---:|---:|
|2|1|1|2|
|3|1|2|3|
|4|2|3|5|
|5|3|5|8|

```python
def climb_min_state(n):
    if n <= 1:
        return 1
    a, b = 1, 1  # dp[0], dp[1]
    for _ in range(2, n + 1):
        a, b = b, a + b  # invariant preserved
    return b

print(climb_min_state(5))  # 8
```

---

## 9) Multiple Optimal Solutions (count best)

### Question
Minimum coins for amount; also count how many ways achieve that minimum.

### Input
`coins=[1,2,3], amount=4`

### Output
`(2, 2)` meaning min coins=2, number of optimal ways=2 ([1,3],[2,2] as combinations by value choice)

### Procedure
Track `(min_coins, ways)`.

| amount | min coins | ways |
|---:|---:|---:|
|0|0|1|
|1|1|1|
|2|1|1|
|3|1|1|
|4|2|2|

```python
def min_coins_and_count(coins, amount):
    INF = 10**9
    dp = [INF] * (amount + 1)
    ways = [0] * (amount + 1)
    dp[0], ways[0] = 0, 1
    for a in range(1, amount + 1):
        for c in coins:
            if a - c >= 0 and dp[a - c] != INF:
                cand = dp[a - c] + 1
                if cand < dp[a]:
                    dp[a] = cand
                    ways[a] = ways[a - c]
                elif cand == dp[a]:
                    ways[a] += ways[a - c]
    return (dp[amount], ways[amount])

print(min_coins_and_count([1,2,3], 4))  # (2, 4) by permutation-ordered transitions
```

---

## 10) Top-down vs Bottom-up

### Question
Compute Fibonacci `n=6` both ways.

### Input
`n=6`

### Output
`8`

### Procedure
Top-down memo fills needed states only. Bottom-up fills in order.

| state | F(state) |
|---:|---:|
|0|0|
|1|1|
|2|1|
|3|2|
|4|3|
|5|5|
|6|8|

```python
from functools import lru_cache

@lru_cache(None)
def fib_top_down(n):
    if n <= 1:
        return n
    return fib_top_down(n-1) + fib_top_down(n-2)


def fib_bottom_up(n):
    if n <= 1:
        return n
    dp = [0] * (n + 1)
    dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i-1] + dp[i-2]
    return dp[n]

print(fib_top_down(6))   # 8
print(fib_bottom_up(6))  # 8
```
