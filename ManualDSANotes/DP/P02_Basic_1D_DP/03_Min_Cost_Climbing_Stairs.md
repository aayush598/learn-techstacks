# 3. Minimum Cost Climbing Stairs (Pattern: min cost to reach)

## 1. Core problem
Array `cost[i]` = cost paid when you step on stair `i`.
From stair `i` you can move to `i+1` or `i+2`.
You can start at index 0 or 1. Return minimum cost to reach top (`n`).

## 2. State
`dp[i] = minimum cost to reach step i` (top is i=n).

## 3. Transition
To reach `i`:
- came from `i-1`: `dp[i-1] + cost[i-1]`
- came from `i-2`: `dp[i-2] + cost[i-2]`

`dp[i] = min(dp[i-1]+cost[i-1], dp[i-2]+cost[i-2])`

## 4. Base
`dp[0]=0`, `dp[1]=0` (can start at 0 or 1).

## 5. Code
```python
def minCostClimbingStairs(cost):
    n = len(cost)
    dp0, dp1 = 0, 0
    for i in range(2, n+1):
        cur = min(dp1 + cost[i-1], dp0 + cost[i-2])
        dp0, dp1 = dp1, cur
    return dp1
```

Alternative definition: `dp[i]=min cost to stand on i`.
Then `dp[i]=cost[i]+min(dp[i-1],dp[i-2])`, answer `min(dp[n-1],dp[n-2])`.

```python
def minCostClimbingStairs(cost):
    n=len(cost)
    a,b=cost[0],cost[1]
    for i in range(2,n):
        a,b=b,cost[i]+min(a,b)
    return min(a,b)
```

## 6. Edge cases
- `n==2` => min(cost[0],cost[1])
- cost contains 0
- all large same values
- one very cheap stair among expensive
- can start only from 0? then base changes: `dp[0]=cost[0], dp[1]=cost[1]?` read carefully
- if you pay when leaving vs landing: transition shifts

## 7. Similar questions / patterns

### A) Same but K jumps
```python
def minCostK(cost,k):
    n=len(cost)
    dp=[float('inf')]*(n+1)
    dp[0]=0
    for i in range(1,n+1):
        for j in range(1,k+1):
            if i-j>=0:
                dp[i]=min(dp[i], dp[i-j]+cost[i-j])
    return dp[n]
```

### B) Frog Jump / Geek Jump
Cost to jump from i to j is `abs(h[j]-h[i])`.
`dp[i]=min(dp[i-1]+abs(h[i]-h[i-1]), dp[i-2]+abs(h[i]-h[i-2]))`.

### C) Min path cost in linear road
Each index has toll; can move 1..m steps.

### D) Minimum tickets / travel cost (LC 983)
Days you travel, buy 1/7/30-day pass.
```python
def mincostTickets(days,costs):
    need=set(days)
    dp=[0]*366
    for i in range(1,366):
        if i not in need:
            dp[i]=dp[i-1]
        else:
            dp[i]=min(dp[i-1]+costs[0], dp[max(0,i-7)]+costs[1], dp[max(0,i-30)]+costs[2])
    return dp[365]
```
Pattern: min cost to cover day i.

### E) Paint fence / paint house (cost with state)
Min cost but previous choice matters -> add state dimension.

### F) Path with max score / reward
Use `max` instead of `min`.

### G) Reach with forbidden steps
`dp[i]=inf` if blocked.

### H) Reconstruct path
```python
parent = [-1]*(n+1)
# when updating dp[i], parent[i]=j
```

### I) Minimum energy in array with k jumps
Same as frog jump k.

### J) Jump Game II (minimum number of jumps)
Min steps to reach end where nums[i] gives max jump.

## 8. Common mistakes
- mixing "cost to land" and "cost to leave"
- wrong base when starting from 0 or 1
- returning `dp[n-1]` instead of top
- using greedy (cheapest local step fails)

## 9. Practice
- LC 746 Min Cost Climbing Stairs
- LC 983 Minimum Cost For Tickets
- GFG Geek Jump
- GFG Minimal Cost
- LC 64 Minimum Path Sum (2D version)
