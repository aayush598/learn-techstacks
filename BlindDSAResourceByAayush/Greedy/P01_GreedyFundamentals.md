# P01 — Greedy Fundamentals

## Core idea
Greedy makes the best local choice now, hoping/ proving it leads to global optimum.

Use greedy only when you can justify:
- **Greedy-choice property**: a globally optimal solution can start with this choice.
- **Optimal substructure**: after choice, remaining problem is same type.

---

## 1) Activity Selection (classic proof by exchange)

### Question
Given activities with start/end times, select maximum number of non-overlapping activities.

### Input
`[(1,3),(2,4),(3,5),(0,6),(5,7),(8,9),(5,9)]` as (start,end)

### Output
`4` activities

### Procedure
Sort by earliest finish time. Pick if start >= last_end.

| activity | end | pick? | reason |
|---|---:|---|---|
| (1,3) | 3 | yes | first |
| (2,4) | 4 | no | overlaps 3 |
| (3,5) | 5 | yes | starts at 3 |
| (0,6) | 6 | no | overlaps |
| (5,7) | 7 | yes | starts at 5 |
| (5,9) | 9 | no | overlaps |
| (8,9) | 9 | yes | starts at 8 |

```python
def max_activities(activities):
    activities = sorted(activities, key=lambda x: x[1])
    count = 0
    last_end = -10**9
    chosen = []
    for s, e in activities:
        if s >= last_end:
            chosen.append((s, e))
            last_end = e
            count += 1
    return count, chosen

print(max_activities([(1,3),(2,4),(3,5),(0,6),(5,7),(8,9),(5,9)]))
# (4, [(1, 3), (3, 5), (5, 7), (8, 9)])
```

---

## 2) Greedy vs DP (coin change counterexample)

### Question
Make amount 6 with coins [1,3,4]. Greedy(largest first) gives what? Optimal?

### Input
`coins=[1,3,4], amount=6`

### Output
Greedy: `3` coins (4+1+1), Optimal: `2` coins (3+3)

### Procedure
| method | choice | result |
|---|---|---|
| Greedy | take 4, remaining 2 -> 1+1 | 4,1,1 |
| Optimal | take 3, remaining 3 -> 3 | 3,3 |

```python
def greedy_coin_change(coins, amount):
    coins = sorted(coins, reverse=True)
    res = []
    for c in coins:
        while amount >= c:
            amount -= c
            res.append(c)
    return res if amount == 0 else None

# optimal by DP
def min_coins_dp(coins, amount):
    INF=10**9
    dp=[INF]*(amount+1); dp[0]=0
    for a in range(1,amount+1):
        for c in coins:
            if a-c>=0: dp[a]=min(dp[a],dp[a-c]+1)
    return dp[amount]

print(greedy_coin_change([1,3,4],6))  # [4,1,1]
print(min_coins_dp([1,3,4],6))         # 2
```

---

## 3) Exchange Argument (smallest first for min waiting time)

### Question
Minimize total waiting time for jobs with durations.

### Input
`[3,1,2]`

### Output
order `[1,2,3]`, total wait `4`

### Procedure
If longer job comes before shorter, swapping reduces total wait.

| order | waiting times | total |
|---|---|---:|
|[3,1,2]|0+3+4|7|
|[1,2,3]|0+1+3|4|

```python
def min_waiting_time(jobs):
    jobs = sorted(jobs)
    wait = total = 0
    for t in jobs[:-1]:
        wait += t
        total += wait
    return jobs, total

print(min_waiting_time([3,1,2]))  # ([1,2,3], 4)
```

---

## 4) Feasibility + Greedy (Can place cows)

### Question
Place 3 cows in stalls to maximize minimum distance.

### Input
`stalls=[1,2,4,8,9], cows=3`

### Output
`3`

### Procedure
Greedy feasibility check: place first cow at first stall, next when distance >= d.

| d | can place? |
|---:|---:|
|1|yes|
|3|yes (1,4,8)|
|4|no|

```python
def can_place(stalls, cows, dist):
    count = 1
    last = stalls[0]
    for x in stalls[1:]:
        if x - last >= dist:
            count += 1
            last = x
            if count >= cows:
                return True
    return False


def aggressive_cows(stalls, cows):
    stalls = sorted(stalls)
    lo, hi, ans = 1, stalls[-1]-stalls[0], 0
    while lo <= hi:
        mid = (lo+hi)//2
        if can_place(stalls, cows, mid):
            ans = mid; lo = mid + 1
        else:
            hi = mid - 1
    return ans

print(aggressive_cows([1,2,4,8,9], 3))  # 3
```

---

## 5) Invariant (Lemonade Change)

### Question
Each lemonade costs $5. Customers pay with 5/10/20. Can give correct change?

### Input
`[5,5,5,10,20]`

### Output
`True`

### Procedure
Maintain count of $5 and $10 bills.

| bill | five | ten | action | ok |
|---:|---:|---:|---|---:|
|5|1|0|keep|yes|
|5|2|0|keep|yes|
|5|3|0|keep|yes|
|10|2|1|give 5|yes|
|20|1|0|give 10+5|yes|

```python
def lemonade_change(bills):
    five = ten = 0
    for b in bills:
        if b == 5:
            five += 1
        elif b == 10:
            if five == 0: return False
            five -= 1; ten += 1
        else:
            if ten > 0 and five > 0:
                ten -= 1; five -= 1
            elif five >= 3:
                five -= 3
            else:
                return False
    return True

print(lemonade_change([5,5,5,10,20]))  # True
```

---

## 6) Greedy with tie-breaking / local-vs-global

### Question
Largest number from array of numbers.

### Input
`[3,30,34,5,9]`

### Output
`"9534330"`

### Procedure
Compare concatenations `a+b` vs `b+a`.

```python
from functools import cmp_to_key

def largest_number(nums):
    s = list(map(str, nums))
    s.sort(key=cmp_to_key(lambda a,b: -1 if a+b>b+a else (1 if a+b<b+a else 0)))
    res = ''.join(s)
    return '0' if res[0]=='0' else res

print(largest_number([3,30,34,5,9]))  # 9534330
```
