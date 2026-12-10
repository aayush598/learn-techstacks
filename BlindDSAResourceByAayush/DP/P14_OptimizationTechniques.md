# P14 — DP Optimization Techniques

## Pattern
When plain DP is too slow, optimize state, transition, or memory.

---

## 1) Space Optimization (Rolling Array)

### Question
0/1 Knapsack with O(W) space.

### Input
`wt=[1,3,4,5], val=[1,4,5,7], W=7`

### Output
`9`

### Procedure
Use 1D array, iterate `w` from right to left.

| step item | dp array (w=0..7) |
|---|---|
|init|[0,0,0,0,0,0,0,0]|
|item(1,1)|[0,1,1,1,1,1,1,1]|
|item(3,4)|[0,1,1,4,5,5,5,5]|
|item(4,5)|[0,1,1,4,5,6,6,9]|
|item(5,7)|[0,1,1,4,5,7,8,9]|

```python
def knapsack_01_space(wt, val, W):
    dp = [0] * (W + 1)
    for i in range(len(wt)):
        for w in range(W, wt[i] - 1, -1):
            dp[w] = max(dp[w], dp[w - wt[i]] + val[i])
    return dp[W]

print(knapsack_01_space([1,3,4,5],[1,4,5,7],7))  # 9
```

---

## 2) Prefix/Suffix Precomputation

### Question
Count ways to split array into 3 parts with equal sum.

### Input
`arr=[1,2,3,0,3]`

### Output
`2`

### Procedure
Total 9, each part sum 3.
Find prefix positions with sum 3 and suffix positions with sum 3.
Answer 2.

```python
def ways_split_3_equal(arr):
    total = sum(arr)
    if total % 3 != 0:
        return 0
    target = total // 3
    n = len(arr)
    suffix = [0] * n
    s = 0
    for i in range(n - 1, -1, -1):
        s += arr[i]
        suffix[i] = 1 if s == target else 0
    # suffix count from right
    for i in range(n - 2, -1, -1):
        suffix[i] += suffix[i + 1]
    ans = 0
    s = 0
    for i in range(n - 2):
        s += arr[i]
        if s == target:
            ans += suffix[i + 2]
    return ans

print(ways_split_3_equal([1,2,3,0,3]))  # 2
```

---

## 3) Binary Lifting on DP (kth ancestor concept)

### Question
Find 5th ancestor of node 6.

### Input
Tree parent: 1->2->3->4->5->6

### Output
`1`

### Procedure
`up[v][j] = 2^j ancestor of v`.

| node | up[node][0] | up[node][1] (2nd) | up[node][2] (4th) |
|---:|---:|---:|---:|
|1|0|0|0|
|2|1|0|0|
|3|2|1|0|
|4|3|2|0|
|5|4|3|1|
|6|5|4|2|

5th ancestor of 6 = 4th ancestor of parent(6)=5 => 1.

```python
def kth_ancestor(parent, n, node, k):
    LOG = k.bit_length()
    up = [[0] * (LOG + 1) for _ in range(n + 1)]
    for v in range(1, n + 1):
        up[v][0] = parent.get(v, 0)
    for j in range(1, LOG + 1):
        for v in range(1, n + 1):
            up[v][j] = up[up[v][j - 1]][j - 1]
    cur = node
    bit = 0
    while k:
        if k & 1:
            cur = up[cur][bit]
        k >>= 1
        bit += 1
        if cur == 0:
            break
    return cur

parent = {2:1,3:2,4:3,5:4,6:5}
print(kth_ancestor(parent, 6, 6, 5))  # 1
```

---

## 4) Monotonic Queue Optimization (Max Sliding Window DP)

### Question
Max in every window of size k.

### Input
`nums=[1,3,-1,-3,5,3,6,7], k=3`

### Output
`[3,3,5,5,6,7]`

### Procedure
Keep deque of indices with decreasing values.

| i | window | deque values | answer |
|---:|---|---|---:|
|0|[1]|[1]| |
|1|[1,3]|[3]| |
|2|[1,3,-1]|[3,-1]|3|
|3|[3,-1,-3]|[3,-1,-3]|3|
|4|[-1,-3,5]|[5]|5|

```python
from collections import deque

def max_sliding_window(nums, k):
    dq = deque()  # indices
    ans = []
    for i, x in enumerate(nums):
        while dq and dq[0] <= i - k:
            dq.popleft()
        while dq and nums[dq[-1]] <= x:
            dq.pop()
        dq.append(i)
        if i >= k - 1:
            ans.append(nums[dq[0]])
    return ans

print(max_sliding_window([1,3,-1,-3,5,3,6,7], 3))  # [3,3,5,5,6,7]
```

---

## 5) Convex Hull Trick / Knuth note (awareness)

### Question
When to use advanced optimization?

### Procedure
| Technique | Use when |
|---|---|
| Space optimization | next row depends only on previous row |
| Prefix sums | transition sums over range |
| Monotonic queue | min/max over sliding range |
| Divide & Conquer optimization | `opt(i,j) <= opt(i,j+1)` |
| Knuth optimization | interval DP + quadrangle inequality |
| Convex Hull Trick | transition like `dp[i]=min(dp[j]+m_j*x_i+b_j)` |

```python
# No single code: choose optimization based on transition shape.
print("optimize only after correct plain DP")
```
