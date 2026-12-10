# 14. Min Cost to Reach End (Linear DP / path cost)

## 1. Pattern
`dp[i] = min cost to reach i`.
`dp[i] = min(dp[j] + cost(j,i))` for valid previous j.

## 2. Examples

### A) Min cost climbing stairs
j = i-1,i-2.

### B) Min cost for tickets (LC 983)
```python
def mincostTickets(days,costs):
    s=set(days)
    dp=[0]*366
    for i in range(1,366):
        if i not in s: dp[i]=dp[i-1]
        else:
            dp[i]=min(dp[i-1]+costs[0], dp[max(0,i-7)]+costs[1], dp[max(0,i-30)]+costs[2])
    return dp[365]
```

### C) Minimum path cost in array
can jump 1..k: O(n*k) or deque.

### D) Leetcode 746, 45, 55, 1306
reachability/min jumps.

### E) Taxi booking / bus routes simple
min cost by day/index.

## 3. Edge cases
- unreachable => inf
- start not 0
- negative cost edges but DAG/line ok
- answer reconstruction

## 4. Similar questions
- LC 983 Minimum Cost For Tickets
- LC 746 Min Cost Climbing Stairs
- LC 45 Jump Game II
- LC 403/1696 jump variants
- GFG Minimum cost to reach destination
- LC 1928 Minimum Cost to Reach Destination in Time (graph+DP)
