# P03 — Sorting-Based Greedy (Easy)

## Pattern
Sort items by the right rule, then make one pass.

---

## 1) Minimum Waiting Time

### Question
You have a list of query/job durations.
Only one job runs at a time.
Find the minimum total waiting time for all jobs.

### Easy explanation
If a short job runs first, fewer jobs wait behind it.
So sort durations in ascending order.

### Input
`[3,2,1,2,6]`

### Output
`17`

```python
def minimum_waiting_time(durations):
    durations.sort()

    total_waiting = 0
    waiting_so_far = 0

    # last job does not make others wait
    for time_taken in durations[:-1]:
        waiting_so_far += time_taken
        total_waiting += waiting_so_far

    return total_waiting


# Example
print(minimum_waiting_time([3, 2, 1, 2, 6]))  # 17
```

---

## 2) Task Assignment

### Question
Each task has a duration.
Pair tasks into 2-task groups so the longest pair total is as small as possible.

### Easy explanation
Pair shortest with longest.
This balances pairs.

### Input
`[6,3,2,7,5,5]`

### Output
Pairs of original indices (one valid answer): `[(2, 7_index?)]` depends on indices.
The code returns index pairs.

```python
def task_assignment(tasks):
    # keep original indices
    indexed_tasks = sorted((duration, index) for index, duration in enumerate(tasks))

    pairs = []
    left = 0
    right = len(indexed_tasks) - 1

    while left < right:
        left_index = indexed_tasks[left][1]
        right_index = indexed_tasks[right][1]
        pairs.append((left_index, right_index))

        left += 1
        right -= 1

    return pairs


# Example
print(task_assignment([6, 3, 2, 7, 5, 5]))
```

---

## 3) Largest Perimeter Triangle

### Question
Pick 3 numbers that can form a triangle with largest perimeter.
If not possible, return 0.

### Easy explanation
For sides `a >= b >= c`, triangle is valid if `b + c > a`.
Sort descending and check first valid triplet.

### Input
`[2,1,2]`

### Output
`5`

```python
def largest_perimeter(nums):
    nums.sort(reverse=True)

    for i in range(len(nums) - 2):
        a = nums[i]
        b = nums[i + 1]
        c = nums[i + 2]

        if b + c > a:
            return a + b + c

    return 0


# Example
print(largest_perimeter([2, 1, 2]))  # 5
```

---

## 4) Minimum Pair Difference (Greedy matching)

### Question
Given two arrays of same size, pair each element from A with one from B.
Minimize the maximum absolute difference among pairs.

### Easy explanation
Sort both arrays and pair in order.

### Input
`A=[1,4,5], B=[2,3,6]`

### Output
`1`

```python
def min_max_pair_difference(A, B):
    A_sorted = sorted(A)
    B_sorted = sorted(B)

    max_difference = 0
    for a, b in zip(A_sorted, B_sorted):
        max_difference = max(max_difference, abs(a - b))

    return max_difference


# Example
print(min_max_pair_difference([1, 4, 5], [2, 3, 6]))  # 1
```

---

## 5) Two City Scheduling

### Question
`2n` people must be sent to city A or city B.
Exactly `n` people go to A and `n` to B.
Cost for person `i` is `[costA, costB]`.
Minimize total cost.

### Easy explanation
Send everyone to A first in mind, then choose `n` people who save most by switching to B.
That means sort by `costA - costB`.

### Input
`[[10,20],[30,200],[400,50],[30,20]]`

### Output
`110`

```python
def two_city_scheduling(costs):
    # smaller (costA-costB) means better to send to A
    costs.sort(key=lambda person: person[0] - person[1])

    n = len(costs) // 2
    total = 0

    for i in range(n):
        total += costs[i][0]  # send to city A
    for i in range(n, 2 * n):
        total += costs[i][1]  # send to city B

    return total


# Example
print(two_city_scheduling([[10, 20], [30, 200], [400, 50], [30, 20]]))  # 110
```

---

## 6) Sort by Ratio (Best value per cost)

### Question
You have a budget and items with value and cost.
Pick items to get maximum value (fraction allowed).

### Easy explanation
Choose item with highest `value/cost` first.

### Input
`items=[('a',60,10),('b',100,20),('c',120,30)], budget=50`

### Output
`240.0`

```python
def max_value_with_budget(items, budget):
    # item = (name, value, cost)
    items_sorted = sorted(items, key=lambda item: item[1] / item[2], reverse=True)

    total_value = 0.0
    remaining_budget = budget

    for name, value, cost in items_sorted:
        take_cost = min(cost, remaining_budget)
        total_value += value * (take_cost / cost)
        remaining_budget -= take_cost

        if remaining_budget == 0:
            break

    return total_value


# Example
print(max_value_with_budget([('a', 60, 10), ('b', 100, 20), ('c', 120, 30)], 50))  # 240.0
```
