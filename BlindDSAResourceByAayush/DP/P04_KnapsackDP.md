# P04 — Knapsack DP (Easy)

## Easy way to think
For every item ask:
- **Skip it**
- **Take it** (if possible)

Then store best answer for each capacity/sum.

Types:
- **0/1 Knapsack**: item can be used only once.
- **Unbounded**: item can be used many times.
- **Bounded**: item can be used limited times.

---

## 1) 0/1 Knapsack

### Question
Max value with capacity `W`, each item used once.

### Input
`wt=[1,3,4,5], val=[1,4,5,7], W=7`

### Output
`9` (items weight 3 and 4)

### Procedure
`dp[i][cap]` = best value using first `i` items and capacity `cap`.

For each item:
- `not_take = dp[i-1][cap]`
- `take = val + dp[i-1][cap-wt]` (only if it fits)

| i\cap |0|1|2|3|4|5|6|7|
|---|---:|---:|---:|---:|---:|---:|---:|---:|
|0 items|0|0|0|0|0|0|0|0|
|item(1,1)|0|1|1|1|1|1|1|1|
|item(3,4)|0|1|1|4|5|5|5|5|
|item(4,5)|0|1|1|4|5|6|6|9|
|item(5,7)|0|1|1|4|5|7|8|9|

```python
def knapsack_01(weights, values, capacity):
    n = len(weights)

    # dp[i][cap] = best value using first i items with capacity cap
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        wt = weights[i - 1]    # current item weight
        val = values[i - 1]    # current item value

        for cap in range(capacity + 1):
            # Option 1: skip current item
            not_take = dp[i - 1][cap]

            # Option 2: take current item (if it fits)
            take = 0
            if wt <= cap:
                remaining_capacity = cap - wt
                take = val + dp[i - 1][remaining_capacity]

            # choose better option
            dp[i][cap] = max(not_take, take)

    return dp[n][capacity]


# Example
print(knapsack_01([1, 3, 4, 5], [1, 4, 5, 7], 7))  # 9
```

### Why `i-1`?
Because in 0/1 knapsack one item can be used only once.
So when we take current item, we must come from previous row (`i-1`).

---

## 2) Subset Sum (possible or not)

### Question
Can we form target sum using subset?

### Input
`arr=[2,3,7,8,10], target=11`

### Output
`True` (3+8)

### Procedure
`dp[i][s]` = True if sum `s` is possible using first `i` numbers.

| after item | 0 |1|2|3|4|5|6|7|8|9|10|11 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|none|T|F|F|F|F|F|F|F|F|F|F|F|
|2|T|F|T|F|F|F|F|F|F|F|F|F|
|3|T|F|T|T|F|T|F|F|F|F|F|F|
|7|T|F|T|T|F|T|F|T|F|T|T|F|
|8|T|F|T|T|F|T|F|T|T|T|T|T|

```python
def subset_sum(nums, target):
    n = len(nums)

    # dp[i][s] = can we make sum s using first i numbers?
    dp = [[False] * (target + 1) for _ in range(n + 1)]

    # sum 0 is always possible
    for i in range(n + 1):
        dp[i][0] = True

    for i in range(1, n + 1):
        num = nums[i - 1]

        for s in range(1, target + 1):
            # Option 1: skip this number
            skip = dp[i - 1][s]

            # Option 2: take this number
            take = False
            if num <= s:
                take = dp[i - 1][s - num]

            dp[i][s] = skip or take

    return dp[n][target]


# Example
print(subset_sum([2, 3, 7, 8, 10], 11))  # True
```

---

## 3) Count Subsets with Sum K

### Question
Count subsets with sum = k.

### Input
`arr=[1,2,2,3], k=3`

### Output
`3` ([1,2], [1,2], [3])

### Procedure
`dp[i][s]` = number of subsets using first `i` numbers to make sum `s`.

| i\sum |0|1|2|3|
|---|---:|---:|---:|---:|
|no items|1|0|0|0|
|1|1|1|0|0|
|1,2|1|1|1|1|
|1,2,2|1|1|2|2|
|1,2,2,3|1|1|2|3|

```python
def count_subsets(nums, target_sum):
    n = len(nums)

    # dp[i][s] = number of ways to make sum s using first i nums
    dp = [[0] * (target_sum + 1) for _ in range(n + 1)]

    # one way to make sum 0: pick nothing
    for i in range(n + 1):
        dp[i][0] = 1

    for i in range(1, n + 1):
        num = nums[i - 1]

        for s in range(target_sum + 1):
            # skip current number
            ways = dp[i - 1][s]

            # take current number
            if num <= s:
                ways += dp[i - 1][s - num]

            dp[i][s] = ways

    return dp[n][target_sum]


# Example
print(count_subsets([1, 2, 2, 3], 3))  # 3
```

---

## 4) Equal Partition

### Question
Can array be split into two subsets with equal sum?

### Input
`arr=[1,5,11,5]`

### Output
`True` ([1,5,5] and [11])

### Procedure
Total = 22. Each part must be 11.
So problem becomes: "Is there subset with sum 11?"

```python
def can_partition(nums):
    total = sum(nums)

    # odd total cannot be split equally
    if total % 2 == 1:
        return False

    target = total // 2

    # dp[s] = can we make sum s?
    dp = [False] * (target + 1)
    dp[0] = True

    for num in nums:
        # go backward so same number is not used twice
        for s in range(target, num - 1, -1):
            if dp[s - num]:
                dp[s] = True

    return dp[target]


# Example
print(can_partition([1, 5, 11, 5]))  # True
```

### Easy rule
- 0/1 (use once) -> loop capacity/sum **backward** in 1D.
- Unbounded (use many times) -> loop **forward**.

---

## 5) Unbounded Knapsack

### Question
Max value with unlimited items.

### Input
`wt=[2,4,6], val=[5,11,13], W=10`

### Output
`27` (4+4+2 => 11+11+5)

### Procedure
`dp[cap]` = best value for capacity `cap`.
Because item can be reused, we use `dp[cap - wt]` from same array.

| cap | best dp[cap] |
|---:|---:|
|0|0|
|2|5|
|4|11|
|6|16|
|8|22|
|10|27|

```python
def unbounded_knapsack(weights, values, capacity):
    # dp[cap] = maximum value possible with capacity cap
    dp = [0] * (capacity + 1)

    for cap in range(capacity + 1):
        for i in range(len(weights)):
            wt = weights[i]
            val = values[i]

            if wt <= cap:
                # item can be reused, so use dp[cap - wt]
                take = val + dp[cap - wt]
                dp[cap] = max(dp[cap], take)

    return dp[capacity]


# Example
print(unbounded_knapsack([2, 4, 6], [5, 11, 13], 10))  # 27
```

---

## 6) Coin Change (minimum coins)

### Question
Minimum coins to make amount. Infinite coins.

### Input
`coins=[1,2,5], amount=11`

### Output
`3` (5+5+1)

### Procedure
`dp[a]` = minimum coins needed for amount `a`.

| a | dp[a] |
|---:|---:|
|0|0|
|1|1|
|2|1|
|3|2|
|4|2|
|5|1|
|6|2|
|7|2|
|8|3|
|9|3|
|10|2|
|11|3|

```python
def coin_change_min(coins, amount):
    INF = 10**9

    # dp[a] = minimum coins to make amount a
    dp = [INF] * (amount + 1)
    dp[0] = 0  # 0 coins for amount 0

    for a in range(1, amount + 1):
        for coin in coins:
            if coin <= a:
                dp[a] = min(dp[a], 1 + dp[a - coin])

    if dp[amount] == INF:
        return -1
    return dp[amount]


# Example
print(coin_change_min([1, 2, 5], 11))  # 3
```

---

## 7) Coin Change II (count ways)

### Question
Count combinations to make amount.

### Input
`amount=5, coins=[1,2,5]`

### Output
`4`

### Procedure
Ways: [5], [2+2+1], [2+1+1+1], [1+1+1+1+1]

```python
def coin_change_ways(amount, coins):
    # dp[a] = number of ways to make amount a
    dp = [0] * (amount + 1)
    dp[0] = 1

    # coins outer loop => combinations (not permutations)
    for coin in coins:
        for a in range(coin, amount + 1):
            dp[a] = dp[a] + dp[a - coin]

    return dp[amount]


# Example
print(coin_change_ways(5, [1, 2, 5]))  # 4
```

---

## 8) Target Sum

### Question
Assign + or - to each number to get target. Count ways.

### Input
`nums=[1,1,1,1,1], target=3`

### Output
`5`

### Procedure
Let P = positive subset sum. `P = (total + target)/2 = (5+3)/2 = 4`.
Count subsets with sum 4 => 5.

```python
def target_sum(nums, target):
    total = sum(nums)

    # P must be integer and valid
    if (total + target) % 2 == 1 or abs(target) > total:
        return 0

    P = (total + target) // 2

    # dp[s] = number of subsets with sum s
    dp = [0] * (P + 1)
    dp[0] = 1

    # 0/1 subset count => go backward
    for num in nums:
        for s in range(P, num - 1, -1):
            dp[s] += dp[s - num]

    return dp[P]


# Example
print(target_sum([1, 1, 1, 1, 1], 3))  # 5
```

---

## 9) Rod Cutting

### Question
Rod length `n`, price for each length. Max profit.

### Input
`price=[1,5,8,9,10,17,17,20], n=8`

### Output
`22`

### Procedure
`dp[len] = max price for length len`

| len | dp[len] | example cut |
|---:|---:|---|
|1|1|1|
|2|5|2|
|3|8|3|
|4|10|2+2|
|5|13|2+3|
|6|17|6|
|7|18|2+2+3|
|8|22|2+6|

```python
def rod_cutting(prices, n):
    # dp[length] = maximum profit for rod of this length
    dp = [0] * (n + 1)

    for length in range(1, n + 1):
        best = 0

        for cut in range(1, length + 1):
            cut_price = prices[cut - 1]
            remaining_length = length - cut
            best = max(best, cut_price + dp[remaining_length])

        dp[length] = best

    return dp[n]


# Example
print(rod_cutting([1, 5, 8, 9, 10, 17, 17, 20], 8))  # 22
```

---

## 10) Bounded Knapsack

### Question
Each item has limited count. Max value within capacity.

### Input
`wt=[2,3], val=[4,5], count=[2,1], W=7`

### Output
`13` (two items of wt2 and one of wt3)

### Procedure
Simple way: use the same item one time, repeat that count times.

```python
def bounded_knapsack(weights, values, counts, capacity):
    # dp[cap] = best value for capacity cap
    dp = [0] * (capacity + 1)

    for i in range(len(weights)):
        wt = weights[i]
        val = values[i]
        item_count = counts[i]

        # use this item one-by-one, up to item_count times
        for _ in range(item_count):
            for cap in range(capacity, wt - 1, -1):
                take = val + dp[cap - wt]
                dp[cap] = max(dp[cap], take)

    return dp[capacity]


# Example
print(bounded_knapsack([2, 3], [4, 5], [2, 1], 7))  # 13
```

---

## 11) Group / Multiple-Choice Knapsack

### Question
Pick at most one item from each group. Max value.

### Input
`groups=[[(2,4),(3,5)],[(1,3),(4,7)]], W=5`

### Output
`7`

### Procedure
For each group, build a new dp from previous group dp.

```python
def group_knapsack(groups, capacity):
    # dp[cap] = best value after processing previous groups
    dp = [-10**9] * (capacity + 1)
    dp[0] = 0

    for group in groups:
        new_dp = dp[:]  # option: take nothing from this group

        for cap in range(capacity + 1):
            if dp[cap] < 0:
                continue

            for wt, val in group:
                new_cap = cap + wt
                if new_cap <= capacity:
                    new_dp[new_cap] = max(new_dp[new_cap], dp[cap] + val)

        dp = new_dp

    return max(dp)


# Example
print(group_knapsack([[(2, 4), (3, 5)], [(1, 3), (4, 7)]], 5))  # 7
```

---

## 12) Multi-Constraint Knapsack

### Question
Item has weight and volume. Max value.

### Input
`wt=[1,2,3], vol=[2,1,3], val=[6,10,12], W=5, V=5`

### Output
`22`

### Procedure
Use 2D capacity state: `dp[w][v]`.

```python
def two_constraint_knapsack(weights, volumes, values, max_weight, max_volume):
    # dp[w][v] = max value with weight w and volume v
    dp = [[0] * (max_volume + 1) for _ in range(max_weight + 1)]

    for i in range(len(weights)):
        wt = weights[i]
        vol = volumes[i]
        val = values[i]

        # backward because 0/1 (use once)
        for w in range(max_weight, wt - 1, -1):
            for v in range(max_volume, vol - 1, -1):
                take = val + dp[w - wt][v - vol]
                dp[w][v] = max(dp[w][v], take)

    return dp[max_weight][max_volume]


# Example
print(two_constraint_knapsack([1, 2, 3], [2, 1, 3], [6, 10, 12], 5, 5))  # 22
```

---

## 13) Knapsack with Reconstruction

### Question
Return max value and chosen item indices.

### Input
`wt=[1,3,4,5], val=[1,4,5,7], W=7`

### Output
`(9, [1,2])`

### Procedure
Build dp table, then move backward to see which items were taken.

```python
def knapsack_reconstruct(weights, values, capacity):
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]

    # build table
    for i in range(1, n + 1):
        wt = weights[i - 1]
        val = values[i - 1]
        for cap in range(capacity + 1):
            dp[i][cap] = dp[i - 1][cap]  # skip
            if wt <= cap:
                dp[i][cap] = max(dp[i][cap], val + dp[i - 1][cap - wt])

    # reconstruct chosen items
    cap = capacity
    chosen = []
    for i in range(n, 0, -1):
        if dp[i][cap] != dp[i - 1][cap]:
            item_index = i - 1
            chosen.append(item_index)
            cap -= weights[item_index]

    chosen.reverse()
    return dp[n][capacity], chosen


# Example
print(knapsack_reconstruct([1, 3, 4, 5], [1, 4, 5, 7], 7))  # (9, [1, 2])
```
