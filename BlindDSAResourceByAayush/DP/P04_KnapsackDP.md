# P04 — Knapsack DP

## Pattern
Choose items under limit (weight/capacity/sum/count).

- 0/1: each item once
- Unbounded: unlimited use
- Bounded: limited count

---

## 1) 0/1 Knapsack

### Question
Max value with capacity `W`, each item used once.

### Input
`wt=[1,3,4,5], val=[1,4,5,7], W=7`

### Output
`9` (items weight 3 and 4)

### Procedure
`dp[i][w]=max value using first i items`

| i\w |0|1|2|3|4|5|6|7|
|---|---:|---:|---:|---:|---:|---:|---:|---:|
|0|0|0|0|0|0|0|0|0|
|1(1,1)|0|1|1|1|1|1|1|1|
|2(3,4)|0|1|1|4|5|5|5|5|
|3(4,5)|0|1|1|4|5|6|6|9|
|4(5,7)|0|1|1|4|5|7|8|9|

```python
def knapsack_01(wt, val, W):
    n = len(wt)
    dp = [[0] * (W + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        for w in range(W + 1):
            dp[i][w] = dp[i - 1][w]  # skip
            if wt[i - 1] <= w:
                dp[i][w] = max(dp[i][w], val[i - 1] + dp[i - 1][w - wt[i - 1]])
    return dp[n][W]

print(knapsack_01([1,3,4,5],[1,4,5,7],7))  # 9
```

---

## 2) Subset Sum (possible or not)

### Question
Can we form target sum using subset?

### Input
`arr=[2,3,7,8,10], target=11`

### Output
`True` (3+8)

### Procedure
`dp[i][s]` = possible using first i items.

| sum | 0 |1|2|3|4|5|6|7|8|9|10|11 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|after 2|T|F|T|F|F|F|F|F|F|F|F|F|
|after 3|T|F|T|T|F|T|F|F|F|F|F|F|
|after 7|T|F|T|T|F|T|F|T|F|T|T|F|
|after 8|T|F|T|T|F|T|F|T|T|T|T|T|

```python
def subset_sum(arr, target):
    n = len(arr)
    dp = [[False] * (target + 1) for _ in range(n + 1)]
    for i in range(n + 1):
        dp[i][0] = True
    for i in range(1, n + 1):
        for s in range(1, target + 1):
            dp[i][s] = dp[i - 1][s]
            if arr[i - 1] <= s:
                dp[i][s] = dp[i][s] or dp[i - 1][s - arr[i - 1]]
    return dp[n][target]

print(subset_sum([2,3,7,8,10], 11))  # True
```

---

## 3) Count Subsets with Sum K

### Question
Count subsets with sum = k.

### Input
`arr=[1,2,2,3], k=3`

### Output
`3` ([1,2],[1,2],[3])

### Procedure
`dp[i][s] = number of subsets`

| i\sum |0|1|2|3|
|---|---:|---:|---:|---:|
|0|1|0|0|0|
|1|1|1|0|0|
|2|1|1|1|1|
|2|1|1|2|2|
|3|1|1|2|3|

```python
def count_subsets(arr, k):
    n = len(arr)
    dp = [[0] * (k + 1) for _ in range(n + 1)]
    for i in range(n + 1):
        dp[i][0] = 1
    for i in range(1, n + 1):
        for s in range(k + 1):
            dp[i][s] = dp[i - 1][s]
            if arr[i - 1] <= s:
                dp[i][s] += dp[i - 1][s - arr[i - 1]]
    return dp[n][k]

print(count_subsets([1,2,2,3], 3))  # 3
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
Total=22, target=11. Use subset sum DP.

```python
def can_partition(arr):
    total = sum(arr)
    if total % 2 == 1:
        return False
    target = total // 2
    dp = [False] * (target + 1)
    dp[0] = True
    for x in arr:
        for s in range(target, x - 1, -1):
            dp[s] = dp[s] or dp[s - x]
    return dp[target]

print(can_partition([1,5,11,5]))  # True
```

---

## 5) Unbounded Knapsack

### Question
Max value with unlimited items.

### Input
`wt=[2,4,6], val=[5,11,13], W=10`

### Output
`27` (4+4+2 => 11+11+5)

### Procedure
For unbounded, allow same item again: `dp[w] = max(dp[w], dp[w-wt]+val)`.

| w | best dp[w] |
|---:|---:|
|0|0|
|2|5|
|4|11|
|6|16|
|8|22|
|10|27|

```python
def unbounded_knapsack(wt, val, W):
    dp = [0] * (W + 1)
    for w in range(W + 1):
        for i in range(len(wt)):
            if wt[i] <= w:
                dp[w] = max(dp[w], dp[w - wt[i]] + val[i])
    return dp[W]

print(unbounded_knapsack([2,4,6],[5,11,13],10))  # 27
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
`dp[a]=min coins for amount a`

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
    dp = [INF] * (amount + 1)
    dp[0] = 0
    for a in range(1, amount + 1):
        for c in coins:
            if a - c >= 0:
                dp[a] = min(dp[a], dp[a - c] + 1)
    return -1 if dp[amount] == INF else dp[amount]

print(coin_change_min([1,2,5], 11))  # 3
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
    dp = [0] * (amount + 1)
    dp[0] = 1
    for c in coins:  # coins outer => combinations
        for a in range(c, amount + 1):
            dp[a] += dp[a - c]
    return dp[amount]

print(coin_change_ways(5, [1,2,5]))  # 4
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
    if (total + target) % 2 == 1 or abs(target) > total:
        return 0
    P = (total + target) // 2
    dp = [0] * (P + 1)
    dp[0] = 1
    for x in nums:
        for s in range(P, x - 1, -1):
            dp[s] += dp[s - x]
    return dp[P]

print(target_sum([1,1,1,1,1], 3))  # 5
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
def rod_cutting(price, n):
    dp = [0] * (n + 1)
    for length in range(1, n + 1):
        best = 0
        for cut in range(1, length + 1):
            best = max(best, price[cut - 1] + dp[length - cut])
        dp[length] = best
    return dp[n]

print(rod_cutting([1,5,8,9,10,17,17,20], 8))  # 22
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
Expand by count or use k-loop.

| choice | weight | value |
|---|---:|---:|
|2,2,3|7|13|

```python
def bounded_knapsack(wt, val, count, W):
    dp = [0] * (W + 1)
    for i in range(len(wt)):
        for _ in range(count[i]):
            for w in range(W, wt[i]-1, -1):
                dp[w] = max(dp[w], dp[w-wt[i]] + val[i])
    return dp[W]

print(bounded_knapsack([2,3],[4,5],[2,1],7))  # 13
```

---

## 11) Group / Multiple-Choice Knapsack

### Question
Pick at most one item from each group. Max value.

### Input
`groups=[[(2,4),(3,5)],[(1,3),(4,7)]], W=5`

### Output
`10` (pick value 3 from group2 wt1 and value 7? no, choose (3,5)+(1,3)=8 or (2,4)+(1,3)=7 or (4,7)=7 or (3,5)? wait W=5: (2,4)+(1,3)=7, (3,5)=5, (4,7) too heavy)

### Procedure
For each group, try options on previous dp.

| group | option taken | dp best at W=5 |
|---|---|---:|
|init|none|0|
|g1|(2,4)|4|
|g1|(3,5)|5|
|g2 + g1(2,4)|(1,3)|7|

```python
def group_knapsack(groups, W):
    dp = [-10**9] * (W + 1)
    dp[0] = 0
    for group in groups:
        new = dp[:]
        for w in range(W + 1):
            if dp[w] < 0:
                continue
            for wt, val in group:
                if w + wt <= W:
                    new[w+wt] = max(new[w+wt], dp[w] + val)
        dp = new
    return max(dp)

print(group_knapsack([[(2,4),(3,5)],[(1,3),(4,7)]], 5))  # 7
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
`dp[w][v]=max value`.

```python
def two_constraint_knapsack(wt, vol, val, W, V):
    dp = [[0]*(V+1) for _ in range(W+1)]
    for i in range(len(wt)):
        for w in range(W, wt[i]-1, -1):
            for v in range(V, vol[i]-1, -1):
                dp[w][v] = max(dp[w][v], dp[w-wt[i]][v-vol[i]] + val[i])
    return dp[W][V]

print(two_constraint_knapsack([1,2,3],[2,1,3],[6,10,12],5,5))  # 22
```

---

## 13) Knapsack with Exact Weight / Reconstruction

### Question
Can achieve exact weight? also return chosen item indices.

### Input
`wt=[1,3,4,5], val=[1,4,5,7], W=7`

### Output
`(9, [1,2])`

### Procedure
Backtrack from dp table.

```python
def knapsack_reconstruct(wt, val, W):
    n=len(wt)
    dp=[[0]*(W+1) for _ in range(n+1)]
    for i in range(1,n+1):
        for w in range(W+1):
            dp[i][w]=dp[i-1][w]
            if wt[i-1]<=w:
                dp[i][w]=max(dp[i][w], dp[i-1][w-wt[i-1]]+val[i-1])
    w=W; chosen=[]
    for i in range(n,0,-1):
        if dp[i][w]!=dp[i-1][w]:
            chosen.append(i-1); w-=wt[i-1]
    return dp[n][W], chosen[::-1]

print(knapsack_reconstruct([1,3,4,5],[1,4,5,7],7))  # (9, [1,2])
```
