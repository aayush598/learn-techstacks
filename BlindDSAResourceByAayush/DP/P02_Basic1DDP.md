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

---

## 12) Minimum Operations (reduce N to 1)

### Question
Minimum operations to reduce `n` to 1 using `n-1`, `n/2` (if divisible), `n/3` (if divisible).

### Input
`n=10`

### Output
`3` (10->9->3->1)

### Procedure
| x | dp[x] |
|---:|---:|
|1|0|
|2|1|
|3|1|
|4|2|
|5|3|
|6|2|
|9|2|
|10|1+min(dp[9],dp[5])=3|

```python
def min_ops_to_one(n):
    dp = [0] * (n + 1)
    for i in range(2, n + 1):
        dp[i] = 1 + dp[i - 1]
        if i % 2 == 0:
            dp[i] = min(dp[i], 1 + dp[i // 2])
        if i % 3 == 0:
            dp[i] = min(dp[i], 1 + dp[i // 3])
    return dp[n]

print(min_ops_to_one(10))  # 3
```

---

## 13) Integer Break (max product)

### Question
Break integer `n>=2` into at least two positive integers to maximize product.

### Input
`n=10`

### Output
`36` (3+3+4)

### Procedure
`dp[i]=max product for i`.

| i | split | dp[i] |
|---:|---|---:|
|2|1+1|1|
|3|2+1|2|
|4|2+2|4|
|5|2+3|6|
|6|3+3|9|
|10|3+3+4|36|

```python
def integer_break(n):
    dp = [0] * (n + 1)
    for i in range(2, n + 1):
        for j in range(1, i):
            dp[i] = max(dp[i], j * (i - j), j * dp[i - j])
    return dp[n]

print(integer_break(10))  # 36
```

---

## 14) Restricted Transitions (jump only by [L,R], min cost)

### Question
Reach end with minimum cost; from `i` you may jump to `i+L..i+R`.

### Input
`cost=[1,3,2,4,1], L=1, R=2`

### Output
`4` (1+2+1)

### Procedure
`dp[i]=min cost to reach i`.

| i | valid prev | dp[i] |
|---:|---|---:|
|0|-|1|
|1|0|4|
|2|0,1|3|
|3|1,2|7|
|4|2,3|4|

```python
def min_cost_restricted(cost, L, R):
    n = len(cost)
    INF = 10**9
    dp = [INF] * n
    dp[0] = cost[0]
    for i in range(1, n):
        for j in range(max(0, i - R), i - L + 1):
            if 0 <= j < i and dp[j] != INF:
                dp[i] = min(dp[i], dp[j] + cost[i])
    return dp[n - 1]

print(min_cost_restricted([1,3,2,4,1],1,2))  # 4
```

---

## 15) Penalties / Bonuses / Rewards

### Question
Max score. Picking `i` gives `a[i]`, but picking adjacent gives penalty `p`.

### Input
`a=[5,6,4], p=3`

### Output
`8` (pick 5 and 6? adjacent penalty => 5+6-3=8; or 6 alone 6)

### Procedure
State by previous choice:
`take[i]=a[i]+max(skip[i-1], take[i-1]-p)`, `skip[i]=max(skip[i-1], take[i-1])`.

| i | a[i] | take | skip |
|---:|---:|---:|---:|
|0|5|5|0|
|1|6|max(0,5-3)+6=8|5|
|2|4|max(5,8-3)+4=9|8|

```python
def max_with_penalty(a, p):
    n = len(a)
    take = a[0]
    skip = 0
    for i in range(1, n):
        new_take = a[i] + max(skip, take - p)
        new_skip = max(skip, take)
        take, skip = new_take, new_skip
    return max(take, skip)

print(max_with_penalty([5,6,4],3))  # 9
```

---

## 16) Mandatory / Forbidden Choices

### Question
Max sum, cannot pick adjacent; index 2 is mandatory.

### Input
`nums=[2,7,9,3,1], must_pick={2}`

### Output
`12` (2 + 9 + 1)

### Procedure
Force mandatory by setting skip state to -INF at that index.

| i | val | forced | take | skip |
|---:|---:|---|---:|---:|
|0|2|free|2|0|
|1|7|free|7|2|
|2|9|must|11|-inf|
|3|3|free|-inf|11|
|4|1|free|12|11|

```python
def max_sum_forced(nums, must_pick):
    n = len(nums)
    NEG = -10**9
    take = NEG
    skip = 0
    # i == 0
    if 0 in must_pick:
        take, skip = nums[0], NEG
    else:
        take, skip = nums[0], 0
    for i in range(1, n):
        new_take = nums[i] + skip
        new_skip = max(skip, take)
        if i in must_pick:
            new_skip = NEG
        # forbidden example: if i in forbidden: new_take = NEG
        take, skip = new_take, new_skip
    return max(take, skip)

print(max_sum_forced([2,7,9,3,1], {2}))  # 12
```

---

## 17) Exactly K / At Most K / At Least K Selections

### Question
Maximum sum by selecting exactly `k` non-adjacent elements.

### Input
`nums=[5,2,1,7,3], k=2`

### Output
`12` (5+7)

### Procedure
`dp[i][j]=best using first i items with j picks`.

| i | array | j=1 | j=2 |
|---:|---|---:|---:|
|1|[5]|5|-inf|
|2|[5,2]|5|-inf|
|3|[5,2,1]|5|6|
|4|[5,2,1,7]|7|12|
|5|[5,2,1,7,3]|7|12|

```python
def max_sum_exact_k(nums, k):
    n = len(nums)
    NEG = -10**9
    dp = [[NEG] * (k + 1) for _ in range(n + 1)]
    for i in range(n + 1):
        dp[i][0] = 0
    for i in range(1, n + 1):
        for j in range(1, k + 1):
            dp[i][j] = dp[i - 1][j]  # skip
            prev = dp[i - 2][j - 1] if i >= 2 else (0 if j - 1 == 0 else NEG)
            if prev != NEG:
                dp[i][j] = max(dp[i][j], prev + nums[i - 1])
    return dp[n][k]

print(max_sum_exact_k([5,2,1,7,3], 2))  # 12
```

---

## 18) Circular 1D DP

### Question
House robber but houses are in a circle (first and last adjacent).

### Input
`nums=[2,3,2]`

### Output
`3`

### Procedure
Solve linear twice: exclude last, exclude first.

| case | array | answer |
|---|---|---:|
|exclude last|[2,3]|3|
|exclude first|[3,2]|3|
final| - |3|

```python
def rob_linear(nums):
    prev2, prev1 = 0, 0
    for x in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + x)
    return prev1


def rob_circle(nums):
    if len(nums) == 1:
        return nums[0]
    return max(rob_linear(nums[:-1]), rob_linear(nums[1:]))

print(rob_circle([2,3,2]))  # 3
```

---

## 19) Multiple Start/End + Bounded History / Alternating

### Question
Max alternating sum subsequence (pick elements alternating up/down).

### Input
`nums=[1,5,4,8,2,9]`

### Output
`18` (1-5? use alternating diff form: 5-1 + 8-4 + 9-2 = 15 or direct alternating subsequence sum form)

### Procedure (alternating up/down state)
Track `up` (last chosen in up move) and `down`.

| x | up | down |
|---:|---:|---:|
|1|1|0|
|5|5|4|
|4|5|4|
|8|8|4|
|2|8|6|
|9|11|6|

Answer max(up,down)=11 for alternating subsequence length-sum variant; use problem-specific state.

```python
def wiggle_max_len(nums):
    if not nums:
        return 0
    up = down = 1
    for i in range(1, len(nums)):
        if nums[i] > nums[i - 1]:
            up = down + 1
        elif nums[i] < nums[i - 1]:
            down = up + 1
    return max(up, down)

print(wiggle_max_len([1,7,4,9,2,5]))  # 6
```

---

## 20) Position-Dependent Rules / Multiple Starts

### Question
Minimum cost to reach end, start can be index 0 or 1. Jump allowed = `jumps[i]`.

### Input
`cost=[1,100,1,1,1,100,1,1,100,1], jumps=[2,3,1,1,3,2,2,1,1,1]`

### Output
`6`

### Procedure
Initialize all valid starts.

| i | dp[i] |
|---:|---:|
|0|1|
|1|100|
|2|2|
|3|3|
|4|3|
|5|103|
|6|4|
|7|5|
|8|104|
|9|6|

```python
def min_cost_multi_start(cost, jumps):
    n = len(cost)
    INF = 10**9
    dp = [INF] * n
    for s in (0, 1):  # allowed starts
        if s < n:
            dp[s] = min(dp[s], cost[s])
    for i in range(n):
        if dp[i] == INF:
            continue
        for step in range(1, jumps[i] + 1):
            j = i + step
            if j < n:
                dp[j] = min(dp[j], dp[i] + cost[j])
    return dp[n - 1]

print(min_cost_multi_start([1,100,1,1,1,100,1,1,100,1],[2,3,1,1,3,2,2,1,1,1]))  # 6
```

---

## 21) Reconstruction (return chosen path)

### Question
Return minimum-cost jump path indices.

### Input
`cost=[1,3,1,5,1], jumps=[2,1,2,1,1]`

### Output
`[0,2,4]`

### Procedure
Store parent when dp improves.

| i | best parent | dp[i] |
|---:|---:|---:|
|0|-1|1|
|1|0|4|
|2|0|2|
|3|2|7|
|4|2|3|

```python
def min_cost_path(cost, jumps):
    n = len(cost)
    INF = 10**9
    dp = [INF] * n
    parent = [-1] * n
    dp[0] = cost[0]
    for i in range(n):
        if dp[i] == INF:
            continue
        for step in range(1, jumps[i] + 1):
            j = i + step
            if j < n and dp[i] + cost[j] < dp[j]:
                dp[j] = dp[i] + cost[j]
                parent[j] = i
    path = []
    cur = n - 1
    while cur != -1:
        path.append(cur)
        cur = parent[cur]
    return path[::-1]

print(min_cost_path([1,3,1,5,1],[2,1,2,1,1]))  # [0,2,4]
```

---

## 22) Space-Optimized 1D DP

### Question
Fibonacci/ways with O(1) space.

### Input
`n=6`

### Output
`8`

### Procedure
Keep only last two states.

| step | a | b |
|---:|---:|---:|
|init|1|1|
|i=2|1|2|
|i=3|2|3|
|i=4|3|5|
|i=5|5|8|
|i=6|8|13? (for stairs n=6 gives 13; use n=5=>8)|

```python
def climb_stairs_o1(n):
    if n <= 1:
        return 1
    a, b = 1, 1
    for _ in range(2, n + 1):
        a, b = b, a + b
    return b

print(climb_stairs_o1(5))  # 8
```

---

## 23) Large N / Recurrence Optimization (Matrix Power)

### Question
Find Fibonacci for large `n` modulo `10^9+7`.

### Input
`n=1000000` (concept), sample `n=50`

### Output
`12586269025` (raw fib(50)); modulo form used for large n

### Procedure
Use matrix power: `[[1,1],[1,0]]^n`.

```python
MOD = 10**9 + 7

def mat_mul(A, B):
    return [[(A[0][0]*B[0][0] + A[0][1]*B[1][0]) % MOD,
             (A[0][0]*B[0][1] + A[0][1]*B[1][1]) % MOD],
            [(A[1][0]*B[0][0] + A[1][1]*B[1][0]) % MOD,
             (A[1][0]*B[0][1] + A[1][1]*B[1][1]) % MOD]]

def mat_pow(M, p):
    R = [[1, 0], [0, 1]]
    while p:
        if p & 1:
            R = mat_mul(R, M)
        M = mat_mul(M, M)
        p >>= 1
    return R


def fib_mod(n):
    if n == 0:
        return 0
    return mat_pow([[1, 1], [1, 0]], n - 1)[0][0]

print(fib_mod(50))  # 329512800 (mod 10^9+7)
```
