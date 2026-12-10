# 2. Climbing Stairs (Pattern: count ways to reach index)

## 1. Core problem
You are at step 0. Need to reach step `n`. Each move: 1 or 2 steps.
Count total distinct ways.

## 2. State
`dp[i] = number of ways to reach step i`.

## 3. Recurrence
To reach `i`, last jump came from:
- `i-1` by 1 step
- `i-2` by 2 steps

So:
`dp[i] = dp[i-1] + dp[i-2]`

## 4. Base cases
Common convention:
- `dp[0] = 1` (one way: stay)
- `dp[1] = 1`

Then `dp[2]=2` (1+1,2).

Some platforms define `dp[1]=1, dp[2]=2`; same recurrence.

## 5. Code

### Space optimized
```python
def climbStairs(n):
    if n <= 1:
        return 1
    a, b = 1, 1  # dp[0], dp[1]
    for i in range(2, n+1):
        a, b = b, a + b
    return b
```

### If answer mod 1e9+7
```python
MOD = 10**9 + 7
def climb(n):
    a,b = 1,1
    for _ in range(2, n+1):
        a,b = b, (a+b) % MOD
    return b if n>=1 else 1
```

## 6. Edge cases
- `n=0` -> 1
- `n=1` -> 1
- large n -> integer big/mod
- if steps allowed set changes, recurrence changes
- order matters (1+2 different from 2+1) - usually yes

## 7. Pattern recognition
Use this when:
- count ways to reach target
- moves are fixed sizes
- order of moves matters

Formula: `ways(i) = sum(ways(i-step))`.

## 8. Similar questions and variations

### A) K steps allowed (1..k)
**Question:** can climb 1,2,...,k steps.
`dp[i] = dp[i-1]+dp[i-2]+...+dp[i-k]`.

Naive O(n*k):
```python
def climbK(n,k):
    dp=[0]*(n+1)
    dp[0]=1
    for i in range(1,n+1):
        for j in range(1,k+1):
            if i-j>=0:
                dp[i]+=dp[i-j]
    return dp[n]
```

Optimized O(n) with sliding window:
```python
def climbK(n,k):
    if n==0: return 1
    dp=[0]*(n+1)
    dp[0]=1
    window=1
    for i in range(1,n+1):
        dp[i]=window
        window += dp[i]
        if i-k >= 0:
            window -= dp[i-k]
    return dp[n]
```
Edge case: `k==0` => only n==0 possible.

### B) Variable allowed jumps
**Question:** `allowed = [1,3,5]`
`dp[i]+=dp[i-step]` for step in allowed if i-step>=0.

### C) Minimum jumps / minimum cost to reach
Not count; use min.
`dp[i]=min(dp[i-step]+cost)`.
This becomes Jump Game / min path.

### D) Exact K jumps
State: `dp[i][j] = ways to reach i using j jumps`.
```python
# dp[i][j] = sum dp[i-step][j-1]
```
Questions:
- ways to reach n in exactly k moves
- dice rolls with d dice to target (LC 1155)

### E) At most K jumps
`ans = sum(dp[n][j] for j<=k)`.

### F) Forbidden steps
If step `i` is broken: `dp[i]=0`.
```python
if blocked[i]:
    dp[i]=0
else:
    dp[i]=dp[i-1]+dp[i-2]
```

### G) Some steps mandatory
Force `dp[i]` to come through required positions by splitting path.

### H) Count paths in array with jumps
Array has max jump lengths; count ways to reach end.
`dp[i]` ways to reach i; push forward.

### I) Dice combinations (order matters)
LeetCode 377 Combination Sum IV.
`dp[target]+=dp[target-num]` (permutation style).

```python
def combinationSum4(nums, target):
    dp=[0]*(target+1)
    dp[0]=1
    for t in range(1,target+1):
        for x in nums:
            if t-x>=0:
                dp[t]+=dp[t-x]
    return dp[target]
```

### J) Coin combinations (order does NOT matter)
LeetCode 518.
Outer loop coins, inner target.

```python
def change(amount, coins):
    dp=[0]*(amount+1)
    dp[0]=1
    for c in coins:
        for a in range(c, amount+1):
            dp[a]+=dp[a-c]
    return dp[amount]
```

**Very important difference:**
- permutations: target outer, coins inner
- combinations: coins outer, target inner

### K) Reach with +a/-b moves (state graph)
If backward allowed, need visited states/BFS; plain 1D insufficient.

## 9. Common interview questions
- LC 70 Climbing Stairs
- LC 746 Min Cost Climbing Stairs
- LC 377 Combination Sum IV
- LC 509 Fibonacci
- LC 62 Unique Paths
- GFG Count ways to reach the n'th stair
- GFG Count number of hops
- LC 1155 Number of Dice Rolls With Target Sum

## 10. Quick revision
- "how many ways" + "reach i from previous" => sum DP
- write base `dp[0]`
- check order matters?
- check blocked states?
- optimize space if only last k needed
