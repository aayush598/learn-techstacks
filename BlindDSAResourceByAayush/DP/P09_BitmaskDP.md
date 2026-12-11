# P09 — Bitmask DP

## Pattern
Use when `n` is small (usually <= 20) and state is a subset.
`mask` bit i = 1 means item i is chosen/visited.

---

## 1) Assignment Problem (minimum cost)

### Question
Assign `n` workers to `n` jobs, one job each, minimum total cost.

### Input
`cost=[[9,2,7,8],[6,4,3,7],[5,8,1,8],[7,6,9,4]]`

### Output
`13`

### Procedure
`dp[mask] = min cost to assign first k workers where k=number of set bits`.
Mask 0000 -> 0
Assign worker 0 to job 1 (cost 2), worker 1 to job 2 (cost 3), worker 2 to job 0 (cost 5), worker 3 to job 3 (cost 4) total 13.

```python
def assign_jobs_min_cost(cost):
    n = len(cost)
    total_masks = 1 << n

    # dp[mask] = minimum cost after assigning jobs in mask
    dp = [10**9] * total_masks
    dp[0] = 0

    for mask in range(total_masks):
        worker = bin(mask).count('1')  # next worker index
        if worker >= n:
            continue

        for job in range(n):
            job_is_free = (mask & (1 << job)) == 0
            if job_is_free:
                new_mask = mask | (1 << job)
                new_cost = dp[mask] + cost[worker][job]
                dp[new_mask] = min(dp[new_mask], new_cost)

    return dp[total_masks - 1]


# Example
print(assign_jobs_min_cost([[9, 2, 7, 8], [6, 4, 3, 7], [5, 8, 1, 8], [7, 6, 9, 4]]))  # 13
```

---

## 2) Traveling Salesman Problem (TSP)

### Question
Visit all cities once and return to start with minimum cost.

### Input
`dist=[[0,10,15,20],[10,0,35,25],[15,35,0,30],[20,25,30,0]]`

### Output
`80`

### Procedure
`dp[mask][i] = min cost to visit set mask and end at city i`.
Start at 0.

Example route: 0->1->3->2->0 = 10+25+30+15 = 80.

```python
def tsp_min_cost(dist):
    n = len(dist)
    total_masks = 1 << n
    INF = 10**9

    # dp[mask][i] = min cost to visit cities in mask and end at city i
    dp = [[INF] * n for _ in range(total_masks)]
    dp[1][0] = 0  # start at city 0

    for mask in range(total_masks):
        for i in range(n):
            if dp[mask][i] == INF:
                continue
            if not (mask & (1 << i)):
                continue

            for j in range(n):
                if mask & (1 << j):
                    continue  # already visited

                new_mask = mask | (1 << j)
                new_cost = dp[mask][i] + dist[i][j]
                dp[new_mask][j] = min(dp[new_mask][j], new_cost)

    # return to start city
    full_mask = total_masks - 1
    answer = INF
    for i in range(n):
        answer = min(answer, dp[full_mask][i] + dist[i][0])

    return answer


# Example
print(tsp_min_cost([[0, 10, 15, 20], [10, 0, 35, 25], [15, 35, 0, 30], [20, 25, 30, 0]]))  # 80
```

---

## 3) Count ways to assign unique caps (small n concept) / Bitmask counting

### Question
N people, N tasks. `can[i][j]` is 1 if person i can do task j. Count assignments.

### Input
`can=[[1,1,0],[0,1,1],[1,0,1]]`

### Output
`3`

### Procedure
`dp[mask]` ways to assign first k people.

| mask (tasks used) | popcount | dp[mask] |
|---|---:|---:|
|000|0|1|
|001|1|1|
|010|1|1|
|100|1|1|
|011|2|2|
|101|2|1|
|110|2|1|
|111|3|3|

```python
def count_assignments(can_do):
    n = len(can_do)
    total_masks = 1 << n

    # dp[mask] = number of ways to assign tasks in mask to first k people
    dp = [0] * total_masks
    dp[0] = 1

    for mask in range(total_masks):
        person = bin(mask).count('1')
        if person >= n:
            continue

        for task in range(n):
            task_free = (mask & (1 << task)) == 0
            if task_free and can_do[person][task] == 1:
                new_mask = mask | (1 << task)
                dp[new_mask] += dp[mask]

    return dp[total_masks - 1]


# Example
print(count_assignments([[1, 1, 0], [0, 1, 1], [1, 0, 1]]))  # 3
```

---

## 4) Partition into K Equal Sum Subsets (bitmask)

### Question
Can array be partitioned into k subsets of equal sum?

### Input
`nums=[4,3,2,3,5,2,1], k=4`

### Output
`True`

### Procedure
Total 20, each subset sum 5.

```python
from functools import lru_cache


def can_partition_k_subsets(nums, k):
    total = sum(nums)
    if total % k != 0:
        return False

    target_sum = total // k
    nums.sort(reverse=True)
    if nums[0] > target_sum:
        return False

    @lru_cache(None)
    def can_make(mask, current_sum):
        if mask == (1 << len(nums)) - 1:
            return True

        for i in range(len(nums)):
            already_used = mask & (1 << i)
            if already_used:
                continue

            if current_sum + nums[i] > target_sum:
                continue

            next_mask = mask | (1 << i)
            next_sum = (current_sum + nums[i]) % target_sum
            if can_make(next_mask, next_sum):
                return True

        return False

    return can_make(0, 0)


# Example
print(can_partition_k_subsets([4, 3, 2, 3, 5, 2, 1], 4))  # True
```

---

## 5) Hamiltonian Path Count

### Question
Count paths that visit every node exactly once in a small graph.

### Input
`adj=[[0,1,1,0],[1,0,1,1],[1,1,0,1],[0,1,1,0]]` (4 nodes)

### Output
`4` (number of Hamiltonian paths, depending on direction; example count)

### Procedure
`dp[mask][i]` = ways to visit mask and end at i.

```python
def count_hamiltonian_paths(adj):
    n = len(adj)
    total_masks = 1 << n

    # dp[mask][i] = number of paths visiting mask and ending at i
    dp = [[0] * n for _ in range(total_masks)]

    for i in range(n):
        dp[1 << i][i] = 1  # path starting at i

    for mask in range(total_masks):
        for i in range(n):
            if not (mask & (1 << i)):
                continue
            if dp[mask][i] == 0:
                continue

            for j in range(n):
                if mask & (1 << j):
                    continue
                if adj[i][j] == 0:
                    continue

                new_mask = mask | (1 << j)
                dp[new_mask][j] += dp[mask][i]

    full_mask = total_masks - 1
    return sum(dp[full_mask][i] for i in range(n))


# Example
print(count_hamiltonian_paths([[0, 1, 1, 0], [1, 0, 1, 1], [1, 1, 0, 1], [0, 1, 1, 0]]))
```

---

## 6) SOS DP (Sum Over Subsets) concept

### Question
For each mask, compute sum of `F[submask]`.

### Input
`F=[1,2,3,4]` for 2 bits (masks 00,01,10,11)

### Output
`SOS[3]=F[0]+F[1]+F[2]+F[3]=10`

### Procedure
Iterate bits and build DP table.

```python
def sos_dp(F):
    n=len(F).bit_length()-1
    dp=F[:]
    for bit in range(n):
        for mask in range(len(F)):
            if mask&(1<<bit):
                dp[mask]+=dp[mask^(1<<bit)]
    return dp

print(sos_dp([1,2,3,4]))  # [1,3,4,10]
```

---

## 7) Profile DP / Broken Profile (concept)

### Question
Count ways to tile `2 x n` board with dominoes.

### Input
`n=3`

### Output
`3`

### Procedure
`dp[i][mask]` by columns/profile. For 2 rows, simple recurrence: `f(n)=f(n-1)+f(n-2)`.

| n | ways |
|---:|---:|
|0|1|
|1|1|
|2|2|
|3|3|

```python
def domino_tiling_2xn(n):
    if n<=1: return 1
    a,b=1,1
    for _ in range(2,n+1):
        a,b=b,a+b
    return b

print(domino_tiling_2xn(3))  # 3
```
