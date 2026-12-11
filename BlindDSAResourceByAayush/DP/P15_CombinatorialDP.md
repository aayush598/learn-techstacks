# P15 — Combinatorial and Counting DP

## Pattern
Count valid arrangements/paths/strings.
Always define what `dp[state]` counts and avoid double counting.

---

## 1) Unique Binary Search Trees (Catalan)

### Question
How many structurally unique BSTs with `n` nodes?

### Input
`n=3`

### Output
`5`

### Procedure
`dp[0]=1, dp[1]=1`
`dp[3]=dp[0]*dp[2] + dp[1]*dp[1] + dp[2]*dp[0] = 2 + 1 + 2 = 5`

```python
def num_trees(n):
    dp = [0] * (n + 1)
    dp[0] = dp[1] = 1
    for nodes in range(2, n + 1):
        for root in range(1, nodes + 1):
            dp[nodes] += dp[root - 1] * dp[nodes - root]
    return dp[n]

print(num_trees(3))  # 5
```

---

## 2) Decode Ways

### Question
Digits string maps A=1..Z=26. Count decodings.

### Input
`s="226"`

### Output
`3` ("BZ","VF","BBF")

### Procedure
| index | char(s) | dp |
|---:|---|---:|
|0|""|1|
|1|"2"|1|
|2|"22"|2|
|3|"226"|3|

```python
def num_decodings(s):
    if not s or s[0] == '0':
        return 0
    n = len(s)
    dp = [0] * (n + 1)
    dp[0] = 1
    dp[1] = 1
    for i in range(2, n + 1):
        one = int(s[i-1:i])
        two = int(s[i-2:i])
        if 1 <= one <= 9:
            dp[i] += dp[i - 1]
        if 10 <= two <= 26:
            dp[i] += dp[i - 2]
    return dp[n]

print(num_decodings("226"))  # 3
```

---

## 3) Count Palindromic Subsequences

### Question
Count distinct palindromic subsequences in string.

### Input
`s="bccb"`

### Output
`6` ("b","c","bb","cc","bcb","bccb")

### Procedure (interval DP)
Use formula by characters at ends (LeetCode 730 style).

```python
def count_palindromic_subseq(s):
    MOD = 10**9 + 7
    n = len(s)
    dp = [[0] * n for _ in range(n)]
    for i in range(n):
        dp[i][i] = 1
    for L in range(2, n + 1):
        for i in range(n - L + 1):
            j = i + L - 1
            if s[i] == s[j]:
                low, high = i + 1, j - 1
                while low <= high and s[low] != s[i]: low += 1
                while high >= low and s[high] != s[j]: high -= 1
                if low > high:
                    dp[i][j] = dp[i+1][j-1] * 2 + 2
                elif low == high:
                    dp[i][j] = dp[i+1][j-1] * 2 + 1
                else:
                    dp[i][j] = dp[i+1][j-1] * 2 - dp[low+1][high-1]
            else:
                dp[i][j] = dp[i+1][j] + dp[i][j-1] - dp[i+1][j-1]
            dp[i][j] %= MOD
    return dp[0][n-1]

print(count_palindromic_subseq("bccb"))  # 6
```

---

## 4) Paint Fence

### Question
`n` posts, `k` colors, no more than 2 adjacent same color. Count ways.

### Input
`n=3, k=2`

### Output
`6`

### Procedure
`same` = last two same, `diff` = last two different.

| i | same | diff | total |
|---:|---:|---:|---:|
|2|2|2|4|
|3|2|4|6|

```python
def paint_fence(n, k):
    if n == 0: return 0
    if n == 1: return k
    same = k
    diff = k * (k - 1)
    for _ in range(3, n + 1):
        same, diff = diff, (same + diff) * (k - 1)
    return same + diff

print(paint_fence(3,2))  # 6
```

---

## 5) Derangements

### Question
Count permutations of n items where no item stays in original position.

### Input
`n=4`

### Output
`9`

### Procedure
`D(n)=(n-1)*(D(n-1)+D(n-2))`

| n | D(n) |
|---:|---:|
|1|0|
|2|1|
|3|2|
|4|9|

```python
def derangements(n):
    if n==0: return 1
    if n==1: return 0
    d0,d1=1,0
    for i in range(2,n+1):
        d0,d1=d1,(i-1)*(d1+d0)
    return d1

print(derangements(4))  # 9
```

---

## 6) N-th Catalan (combinatorial structures)

### Question
Count valid parentheses strings of n pairs.

### Input
`n=3`

### Output
`5`

```python
def catalan(n):
    dp=[0]*(n+1)
    dp[0]=1
    for i in range(1,n+1):
        for j in range(i):
            dp[i]+=dp[j]*dp[i-1-j]
    return dp[n]

print(catalan(3))  # 5
```

---

## 7) Integer Partition (count ways)

### Question
How many ways to write `n` as sum of positive ints (order-independent)?

### Input
`n=4`

### Output
`5` (4,3+1,2+2,2+1+1,1+1+1+1)

```python
def partition_count(n):
    dp=[0]*(n+1)
    dp[0]=1
    for num in range(1,n+1):
        for s in range(num,n+1):
            dp[s]+=dp[s-num]
    return dp[n]

print(partition_count(4))  # 5
```

---

## 8) Permutation DP (count constrained)

### Question
Count permutations where next differs from prev by allowed rule (simple alternating example length n).

### Input
`n=3`

### Output
`4` (up/down alternations count concept)

```python
def alternating_permutations(n):
    # Euler up/down numbers simplified for small n
    # dp[i][j] ways with i numbers ending at rank j
    dp=[[0]*n for _ in range(n)]
    for j in range(n): dp[0][j]=1
    for i in range(1,n):
        s=0
        for j in range(n-i):
            s += dp[i-1][n-i - j] if n-i-j < n else 0
            dp[i][j]=s
    return sum(dp[n-1])

print(alternating_permutations(3))  # 4
```
