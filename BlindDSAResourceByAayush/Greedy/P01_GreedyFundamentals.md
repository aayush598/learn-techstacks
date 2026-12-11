# P01 — Greedy Fundamentals (Easy)

## Core idea
Greedy means:
- make the best choice right now
- do not go back and change old choices

Greedy is correct only when:
- **Greedy-choice property**: one best local choice is part of an optimal answer.
- **Optimal substructure**: after that choice, the remaining problem is smaller but same type.

If you are not sure, test with a counterexample. If greedy fails, use DP.

---

## 1) Activity Selection (Choose maximum activities)

### Question
You are given activities. Each activity has a start time and end time.
You can do only one activity at a time.
Choose the maximum number of activities (not maximum total time).

### Easy explanation
We want to attend as many activities as possible.
If one activity ends late, it blocks many future activities.
So the safest choice is: pick the activity that finishes earliest.

### Input
Activities as `(start, end)`:
`[(1,3),(2,4),(3,5),(0,6),(5,7),(8,9),(5,9)]`

### Output
`4` activities: `[(1,3), (3,5), (5,7), (8,9)]`

### Procedure
1. Sort activities by end time.
2. Keep `last_end` = end time of last selected activity.
3. If current activity starts after or at `last_end`, select it.

| activity | end | selected? | reason |
|---|---:|---|---|
| (1,3) | 3 | yes | first activity |
| (2,4) | 4 | no | starts at 2, overlaps with (1,3) |
| (3,5) | 5 | yes | starts at 3, no overlap |
| (0,6) | 6 | no | overlaps with (3,5) |
| (5,7) | 7 | yes | starts at 5 |
| (5,9) | 9 | no | overlaps with (5,7) |
| (8,9) | 9 | yes | starts at 8 |

```python
def max_activities(activities):
    # sort by finish time (earliest finish first)
    activities_sorted = sorted(activities, key=lambda x: x[1])

    selected = []
    last_end_time = -10**9

    for start, end in activities_sorted:
        # can take this activity if it does not overlap
        if start >= last_end_time:
            selected.append((start, end))
            last_end_time = end

    return len(selected), selected


# Example
activities = [(1, 3), (2, 4), (3, 5), (0, 6), (5, 7), (8, 9), (5, 9)]
print(max_activities(activities))
# (4, [(1, 3), (3, 5), (5, 7), (8, 9)])
```

---

## 2) Greedy vs DP (Coin Change example)

### Question
You need to make amount `6` using coins `[1,3,4]`.
Find:
- what greedy (largest coin first) gives
- what the real minimum number of coins is

### Easy explanation
Greedy says: "take biggest coin first".
That feels good, but it can be wrong.

For amount 6:
- greedy takes `4`, then remaining is `2`, then takes `1+1` => total 3 coins.
- better answer is `3+3` => total 2 coins.

So greedy fails here. DP is needed.

### Input
`coins=[1,3,4], amount=6`

### Output
Greedy: `[4,1,1]` (3 coins)
Optimal: `2` coins

```python
def greedy_coin_change(coins, amount):
    # try biggest coin first
    coins_sorted = sorted(coins, reverse=True)
    result = []
    remaining = amount

    for coin in coins_sorted:
        while remaining >= coin:
            remaining -= coin
            result.append(coin)

    if remaining == 0:
        return result
    return None


def min_coins_dp(coins, amount):
    INF = 10**9
    # dp[a] = minimum coins to make amount a
    dp = [INF] * (amount + 1)
    dp[0] = 0

    for current_amount in range(1, amount + 1):
        for coin in coins:
            if coin <= current_amount:
                dp[current_amount] = min(dp[current_amount], 1 + dp[current_amount - coin])

    return dp[amount]


# Example
print(greedy_coin_change([1, 3, 4], 6))  # [4, 1, 1]
print(min_coins_dp([1, 3, 4], 6))         # 2
```

---

## 3) Minimum Waiting Time (Shortest job first)

### Question
You have jobs and each job takes some time.
If jobs are done one by one, waiting time means how long a job waits before it starts.
Find job order with minimum total waiting time.

### Easy explanation
A long job at front makes everyone behind it wait longer.
So do short jobs first.

### Input
`jobs = [3, 1, 2]`

### Output
Order `[1,2,3]`, total waiting time `4`

### Procedure
| order | waiting times before each job | total |
|---|---|---:|
| [3,1,2] | 0, 3, 4 | 7 |
| [1,2,3] | 0, 1, 3 | 4 |

```python
def min_waiting_time(jobs):
    # shortest job first
    sorted_jobs = sorted(jobs)

    total_waiting_time = 0
    time_passed = 0

    # last job does not create waiting for others
    for job_time in sorted_jobs[:-1]:
        time_passed += job_time
        total_waiting_time += time_passed

    return sorted_jobs, total_waiting_time


# Example
print(min_waiting_time([3, 1, 2]))  # ([1, 2, 3], 4)
```

---

## 4) Aggressive Cows (Place items far apart)

### Question
You are given stall positions on a line and number of cows.
Place cows in stalls so that the minimum distance between any two cows is as large as possible.

### Easy explanation
This is a "maximize the minimum" problem.
We do not directly guess the final answer.
Instead we test a distance `d`:
- Can we place all cows so each next cow is at least `d` away?

If yes, try bigger `d`. If no, try smaller `d`.

### Input
`stalls=[1,2,4,8,9], cows=3`

### Output
`3`

### Procedure
Check distance `d` greedily by placing cows from left to right.

| distance d | possible placement | can place 3 cows? |
|---:|---|---:|
| 1 | 1,2,4 | yes |
| 3 | 1,4,8 | yes |
| 4 | not possible | no |

```python
def can_place_cows(stalls, cows, min_distance):
    # place first cow at first stall
    count = 1
    last_position = stalls[0]

    for position in stalls[1:]:
        if position - last_position >= min_distance:
            count += 1
            last_position = position

            if count == cows:
                return True

    return False


def aggressive_cows(stalls, cows):
    stalls = sorted(stalls)

    low = 1
    high = stalls[-1] - stalls[0]
    answer = 0

    while low <= high:
        mid = (low + high) // 2

        if can_place_cows(stalls, cows, mid):
            answer = mid      # mid is possible, try bigger distance
            low = mid + 1
        else:
            high = mid - 1    # mid is too big

    return answer


# Example
print(aggressive_cows([1, 2, 4, 8, 9], 3))  # 3
```

---

## 5) Lemonade Change (Simple greedy with invariant)

### Question
Each lemonade costs $5.
Customers come in order and pay with $5, $10, or $20.
You start with no change.
Return `True` if you can give correct change to every customer.

### Easy explanation
We only need to track $5 and $10 bills.
- $5 bill: no change needed.
- $10 bill: must give one $5.
- $20 bill: better to give $10 + $5 (keeps more $5 bills for future).

Keeping $5 bills is important because $10 customers need them.

### Input
`[5,5,5,10,20]`

### Output
`True`

### Procedure
| bill | five | ten | action | possible? |
|---:|---:|---:|---|---:|
| 5 | 1 | 0 | keep $5 | yes |
| 5 | 2 | 0 | keep $5 | yes |
| 5 | 3 | 0 | keep $5 | yes |
| 10 | 2 | 1 | give one $5 | yes |
| 20 | 1 | 0 | give $10 + $5 | yes |

```python
def lemonade_change(bills):
    five_count = 0
    ten_count = 0

    for bill in bills:
        if bill == 5:
            five_count += 1

        elif bill == 10:
            if five_count == 0:
                return False
            five_count -= 1
            ten_count += 1

        else:  # bill == 20
            # prefer giving 10 + 5
            if ten_count > 0 and five_count > 0:
                ten_count -= 1
                five_count -= 1
            elif five_count >= 3:
                five_count -= 3
            else:
                return False

    return True


# Example
print(lemonade_change([5, 5, 5, 10, 20]))  # True
```

---

## 6) Largest Number (Greedy ordering)

### Question
Given numbers, arrange them to form the largest possible number.
Return it as a string.

### Easy explanation
Normal numeric sorting does not work.
Example: `3` and `30`.
- `330` is bigger than `303`, so `3` should come before `30`.

So for two numbers `a` and `b`, compare:
- `a+b`
- `b+a`
Pick the order that makes bigger combined string.

### Input
`[3,30,34,5,9]`

### Output
`"9534330"`

```python
from functools import cmp_to_key


def largest_number(nums):
    # convert numbers to strings for concatenation comparison
    strings = [str(num) for num in nums]

    def compare(a, b):
        if a + b > b + a:
            return -1  # a should come before b
        if a + b < b + a:
            return 1   # b should come before a
        return 0

    strings.sort(key=cmp_to_key(compare))
    result = ''.join(strings)

    # handle case like [0, 0]
    if result[0] == '0':
        return '0'
    return result


# Example
print(largest_number([3, 30, 34, 5, 9]))  # 9534330
```
