# P02 — Basic 1D DP (All core patterns)

## Pattern
State is usually `dp[i]` for index/amount/step `i`.

---

## 1) Climbing Stairs (1 or 2 steps)

### Question
How many ways to reach step `n` if you can climb 1 or 2 steps?

### Input
`n=5`

### Output
`8`

### Procedure
`dp[i]=ways to reach i`, `dp[i]=dp[i-1]+dp[i-2]`

| i | dp[i] |
|---:|---:|
|0|1|
|1|1|
|2|2|
|3|3|
|4|5|
|5|8|

```python
def climb_stairs(n):
    dp = [0] * (n + 1)
    dp[0] = 1
    if n >= 1: dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]

print(climb_stairs(5))  # 8
```

---

## 2) Climbing Stairs (1..k steps)

### Question
Count ways to reach `n` when jump can be 1 to k.

### Input
`n=5,k=3`

### Output
`13`

### Procedure
| i | dp[i]=sum(dp[i-j]) | value |
|---|---|---:|
|0|base|1|
|1|dp0|1|
|2|dp1+dp0|2|
|3|dp2+dp1+dp0|4|
|4|dp3+dp2+dp1|7|
|5|dp4+dp3+dp2|13|

```python
def climb_k(n, k):
    dp = [0] * (n + 1)
    dp[0] = 1
    for i in range(1, n + 1):
        for j in range(1, k + 1):
            if i - j >= 0:
                dp[i] += dp[i - j]
    return dp[n]

print(climb_k(5,3))  # 13
```

---

## 3) Min Cost Climbing Stairs

### Question
`cost[i]` paid when stepping on i. Start at 0 or 1. Min cost to reach top.

### Input
`cost=[10,15,20]`

### Output
`15`

### Procedure
| i | dp[i]=cost[i]+min(dp[i-1],dp[i-2]) |
|---:|---:|
|0|10|
|1|15|
|2|20+min(15,10)=30|
answer=min(dp[1],dp[2])=15

```python
def min_cost(cost):
    n = len(cost)
    dp = [0] * n
    dp[0] = cost[0]
    if n > 1: dp[1] = cost[1]
    for i in range(2, n):
        dp[i] = cost[i] + min(dp[i - 1], dp[i - 2])
    return min(dp[n - 1], dp[n - 2])

print(min_cost([10,15,20]))  # 15
```

---

## 4) Frog Jump (min energy, 1 or 2 steps)

### Question
Heights array. Jump i->i+1 or i+2 costs `abs(h[i]-h[j])`. Min energy to reach last.

### Input
`h=[30,10,60,10,60,50]`

### Output
`40`

### Procedure
| i | h[i] | from i-1 | from i-2 | dp[i] |
|---:|---:|---:|---:|---:|
|0|30|-|-|0|
|1|10|0+20|-|20|
|2|60|20+50|0+30|30|
|3|10|30+50|20+0|20|
|4|60|20+50|30+0|30|
|5|50|30+10|20+40|40|

```python
def frog_jump(h):
    n = len(h)
    dp = [10**9] * n
    dp[0] = 0
    for i in range(1, n):
        dp[i] = min(dp[i], dp[i - 1] + abs(h[i] - h[i - 1]))
        if i > 1:
            dp[i] = min(dp[i], dp[i - 2] + abs(h[i] - h[i - 2]))
    return dp[n - 1]

print(frog_jump([30,10,60,10,60,50]))  # 40
```

---

## 5) Frog Jump with K distance

### Question
Same frog jump but can jump up to k steps.

### Input
`h=[10,30,40,50,20], k=3`

### Output
`30`

### Procedure
| i | possible previous | dp[i] |
|---:|---|---:|
|0| - |0|
|1|0|20|
|2|0,1|30|
|3|0,1,2|40|
|4|1,2,3|30|

```python
def frog_jump_k(h, k):
    n = len(h)
    dp = [10**9] * n
    dp[0] = 0
    for i in range(1, n):
        for j in range(1, k + 1):
            if i - j >= 0:
                dp[i] = min(dp[i], dp[i - j] + abs(h[i] - h[i - j]))
    return dp[n - 1]

print(frog_jump_k([10,30,40,50,20], 3))  # 30
```

---

## 6) House Robber (max sum non-adjacent)

### Question
Rob houses for max money, cannot rob adjacent.

### Input
`nums=[2,7,9,3,1]`

### Output
`12`

### Procedure
`dp[i]=max(dp[i-1], nums[i]+dp[i-2])`

| i | nums[i] | skip | take | dp[i] |
|---:|---:|---:|---:|---:|
|0|2|-|-|2|
|1|7|2|7|7|
|2|9|7|9+2=11|11|
|3|3|11|3+7=10|11|
|4|1|11|1+11=12|12|

```python
def house_robber(nums):
    n = len(nums)
    if n == 0: return 0
    dp = [0] * n
    dp[0] = nums[0]
    if n > 1: dp[1] = max(nums[0], nums[1])
    for i in range(2, n):
        dp[i] = max(dp[i - 1], nums[i] + dp[i - 2])
    return dp[n - 1]

print(house_robber([2,7,9,3,1]))  # 12
```

---

## 7) House Robber II (circular)

### Question
Houses are in circle, first and last adjacent.

### Input
`nums=[2,3,2]`

### Output
`3`

### Procedure
Try two linear cases: exclude last `[2,3]` => 3, exclude first `[3,2]` => 3.

```python
def rob_linear(arr):
    n = len(arr)
    if n == 0: return 0
    dp = [0] * n
    dp[0] = arr[0]
    if n > 1: dp[1] = max(arr[0], arr[1])
    for i in range(2, n):
        dp[i] = max(dp[i - 1], arr[i] + dp[i - 2])
    return dp[-1]

def house_robber_2(nums):
    if len(nums) == 1: return nums[0]
    return max(rob_linear(nums[:-1]), rob_linear(nums[1:]))

print(house_robber_2([2,3,2]))  # 3
```

---

## 8) Maximum Subarray (Kadane DP)

### Question
Find max sum contiguous subarray.

### Input
`nums=[-2,1,-3,4,-1,2,1,-5,4]`

### Output
`6` (subarray [4,-1,2,1])

### Procedure
`dp[i]=max sum ending at i`

| i | num | dp[i-1]+num | dp[i] |
|---:|---:|---:|---:|
|0|-2|-|-2|
|1|1|-1|1|
|2|-3|-2|-2|
|3|4|2|4|
|4|-1|3|3|
|5|2|5|5|
|6|1|6|6|
|7|-5|1|1|
|8|4|5|5|

```python
def max_subarray(nums):
    dp = [0] * len(nums)
    dp[0] = nums[0]
    ans = dp[0]
    for i in range(1, len(nums)):
        dp[i] = max(nums[i], dp[i - 1] + nums[i])
        ans = max(ans, dp[i])
    return ans

print(max_subarray([-2,1,-3,4,-1,2,1,-5,4]))  # 6
```

---

## 9) Maximum Product Subarray

### Question
Find contiguous subarray with maximum product.

### Input
`nums=[2,3,-2,4]`

### Output
`6`

### Procedure
Track `max_dp` and `min_dp` because negative * negative becomes positive.

| i | x | max_dp | min_dp |
|---:|---:|---:|---:|
|0|2|2|2|
|1|3|6|3|
|2|-2|-2|-12|
|3|4|4|-48|

```python
def max_product(nums):
    max_dp = nums[0]
    min_dp = nums[0]
    ans = nums[0]
    for i in range(1, len(nums)):
        x = nums[i]
        candidates = (x, max_dp * x, min_dp * x)
        max_dp, min_dp = max(candidates), min(candidates)
        ans = max(ans, max_dp)
    return ans

print(max_product([2,3,-2,4]))  # 6
```

---

## 10) Decode Ways

### Question
Digits map A=1..Z=26. Count ways to decode string.

### Input
`s="226"`

### Output
`3` ("BZ","VF","BBF")

### Procedure
`dp[i]=ways to decode first i chars`

| i | s[i-1] | single valid | pair valid | dp[i] |
|---:|---|---|---|---:|
|0|-|-|-|1|
|1|'2'|yes|-|1|
|2|'2'|yes|"22" yes|2|
|3|'6'|yes|"26" yes|3|

```python
def num_decodings(s):
    if not s or s[0] == '0':
        return 0
    n = len(s)
    dp = [0] * (n + 1)
    dp[0] = 1
    dp[1] = 1
    for i in range(2, n + 1):
        one = int(s[i - 1:i])
        two = int(s[i - 2:i])
        if 1 <= one <= 9:
            dp[i] += dp[i - 1]
        if 10 <= two <= 26:
            dp[i] += dp[i - 2]
    return dp[n]

print(num_decodings("226"))  # 3
```

---

## 11) House Robber with exact/at most K (extension)

### Question
Max sum with no adjacent, pick at most k elements.

### Input
`arr=[5,1,2,10], k=2`

### Output
`15`

### Procedure
State `dp[i][j]=max sum using first i elements picking j`.
Transition: skip or pick i (then i-2).

```python
def max_non_adjacent_at_most_k(arr, k):
    n = len(arr)
    dp = [[-10**9] * (k + 1) for _ in range(n + 1)]
    for i in range(n + 1):
        dp[i][0] = 0
    for i in range(1, n + 1):
        for j in range(1, k + 1):
            dp[i][j] = dp[i - 1][j]
            prev = dp[i - 2][j - 1] if i >= 2 else (0 if j == 1 else -10**9)
            dp[i][j] = max(dp[i][j], arr[i - 1] + prev)
    return max(dp[n][j] for j in range(k + 1))

print(max_non_adjacent_at_most_k([5,1,2,10], 2))  # 15
```
