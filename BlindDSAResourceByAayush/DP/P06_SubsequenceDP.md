# P06 — Subsequence DP

## Pattern
Subsequence keeps order but not contiguous.
Common state: `dp[i]` = best answer ending at index i.

---

## 1) Longest Increasing Subsequence (LIS) O(n^2)

### Question
Length of LIS.

### Input
`nums=[10,9,2,5,3,7,101,18]`

### Output
`4` ([2,3,7,101])

### Procedure
| i | num | dp[i] (LIS ending here) |
|---:|---:|---:|
|0|10|1|
|1|9|1|
|2|2|1|
|3|5|2|
|4|3|2|
|5|7|3|
|6|101|4|
|7|18|4|

```python
def lis(nums):
    n = len(nums)
    dp = [1] * n
    for i in range(n):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp) if dp else 0

print(lis([10,9,2,5,3,7,101,18]))  # 4
```

---

## 2) LIS in O(n log n)

### Question
Same LIS but faster.

### Input
`nums=[10,9,2,5,3,7,101,18]`

### Output
`4`

### Procedure (tails array)
| num | tails after num |
|---:|---|
|10|[10]|
|9|[9]|
|2|[2]|
|5|[2,5]|
|3|[2,3]|
|7|[2,3,7]|
|101|[2,3,7,101]|
|18|[2,3,7,18]|

Length = 4.

```python
import bisect

def lis_fast(nums):
    tails = []
    for x in nums:
        i = bisect.bisect_left(tails, x)
        if i == len(tails):
            tails.append(x)
        else:
            tails[i] = x
    return len(tails)

print(lis_fast([10,9,2,5,3,7,101,18]))  # 4
```

---

## 3) Print LIS

### Question
Return one LIS.

### Input
`nums=[10,9,2,5,3,7,101,18]`

### Output
`[2,3,7,18]` (or [2,3,7,101])

### Procedure
Track `prev` index.

```python
def print_lis(nums):
    n = len(nums)
    dp = [1] * n
    prev_index = [-1] * n
    best_end = 0

    for i in range(n):
        for j in range(i):
            if nums[j] < nums[i] and dp[j] + 1 > dp[i]:
                dp[i] = dp[j] + 1
                prev_index[i] = j
        if dp[i] > dp[best_end]:
            best_end = i

    # rebuild sequence by walking back
    result = []
    current = best_end
    while current != -1:
        result.append(nums[current])
        current = prev_index[current]

    return result[::-1]


# Example
print(print_lis([10, 9, 2, 5, 3, 7, 101, 18]))
```

---

## 4) Count Number of LIS

### Question
Count how many LIS exist.

### Input
`nums=[1,3,5,4,7]`

### Output
`2`

### Procedure
LIS length 4. Sequences: [1,3,4,7], [1,3,5,7].

| i | num | len dp[i] | count[i] |
|---:|---:|---:|---:|
|0|1|1|1|
|1|3|2|1|
|2|5|3|1|
|3|4|3|1|
|4|7|4|2|

```python
def count_lis(nums):
    n = len(nums)
    dp = [1] * n
    cnt = [1] * n
    for i in range(n):
        for j in range(i):
            if nums[j] < nums[i]:
                if dp[j] + 1 > dp[i]:
                    dp[i] = dp[j] + 1
                    cnt[i] = cnt[j]
                elif dp[j] + 1 == dp[i]:
                    cnt[i] += cnt[j]
    best = max(dp)
    return sum(c for l, c in zip(dp, cnt) if l == best)

print(count_lis([1,3,5,4,7]))  # 2
```

---

## 5) Longest Bitonic Subsequence

### Question
Subsequence increases then decreases.

### Input
`nums=[1,11,2,10,4,5,2,1]`

### Output
`6` ([1,2,10,4,2,1])

### Procedure
`inc[i]` LIS ending at i, `dec[i]` LDS starting at i.
answer = max(inc[i]+dec[i]-1).

```python
def longest_bitonic(nums):
    n = len(nums)
    inc = [1] * n
    dec = [1] * n
    for i in range(n):
        for j in range(i):
            if nums[j] < nums[i]:
                inc[i] = max(inc[i], inc[j] + 1)
    for i in range(n - 1, -1, -1):
        for j in range(n - 1, i, -1):
            if nums[j] < nums[i]:
                dec[i] = max(dec[i], dec[j] + 1)
    ans = 0
    for i in range(n):
        ans = max(ans, inc[i] + dec[i] - 1)
    return ans

print(longest_bitonic([1,11,2,10,4,5,2,1]))  # 6
```

---

## 6) Maximum Sum Increasing Subsequence

### Question
Pick increasing subsequence with maximum sum.

### Input
`nums=[1,101,2,3,100,4,5]`

### Output
`106` ([1,2,3,100])

### Procedure
| i | num | dp sum |
|---:|---:|---:|
|0|1|1|
|1|101|102|
|2|2|3|
|3|3|6|
|4|100|106|
|5|4|10|
|6|5|15|

```python
def max_sum_is(nums):
    dp = nums[:]
    for i in range(len(nums)):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + nums[i])
    return max(dp) if dp else 0

print(max_sum_is([1,101,2,3,100,4,5]))  # 106
```

---

## 7) Longest String Chain

### Question
Word A is predecessor of B if inserting one letter in A makes B. Longest chain.

### Input
`words=["a","b","ba","bca","bda","bdca"]`

### Output
`4` (a -> ba -> bda -> bdca)

### Procedure
Sort by length. dp[word] = 1 + dp[predecessor].

```python
def longest_str_chain(words):
    words.sort(key=len)
    dp = {}
    ans = 1
    for w in words:
        best = 1
        for i in range(len(w)):
            pred = w[:i] + w[i+1:]
            if pred in dp:
                best = max(best, dp[pred] + 1)
        dp[w] = best
        ans = max(ans, best)
    return ans

print(longest_str_chain(["a","b","ba","bca","bda","bdca"]))  # 4
```

---

## 8) Longest Decreasing / Non-Decreasing Subsequence

### Question
Find LDS length.

### Input
`nums=[5,4,3,2,1]`

### Output
`5`

### Procedure
Reverse sign or negate values.

```python
def lds(nums):
    n=len(nums)
    dp=[1]*n
    for i in range(n):
        for j in range(i):
            if nums[j] > nums[i]:
                dp[i]=max(dp[i], dp[j]+1)
    return max(dp) if dp else 0

print(lds([5,4,3,2,1]))  # 5
```

---

## 9) Russian Doll Envelopes (2D LIS)

### Question
Max envelopes you can nest (`w` and `h` both strictly larger).

### Input
`envelopes=[[5,4],[6,4],[6,7],[2,3]]`

### Output
`3` ([2,3],[5,4],[6,7])

### Procedure
Sort width asc, height desc; LIS on heights.

```python
import bisect

def max_envelopes(env):
    env.sort(key=lambda x:(x[0], -x[1]))
    tails=[]
    for _,h in env:
        i=bisect.bisect_left(tails,h)
        if i==len(tails): tails.append(h)
        else: tails[i]=h
    return len(tails)

print(max_envelopes([[5,4],[6,4],[6,7],[2,3]]))  # 3
```

---

## 10) Longest Arithmetic Subsequence

### Question
Longest subsequence with same difference.

### Input
`nums=[3,6,9,12]`

### Output
`4`

### Procedure
`dp[i][diff]=length ending at i with diff`.

```python
def longest_arith_seq(nums):
    n=len(nums)
    dp=[{} for _ in range(n)]
    ans=0
    for i in range(n):
        for j in range(i):
            d=nums[i]-nums[j]
            dp[i][d]=dp[j].get(d,1)+1
            ans=max(ans,dp[i][d])
    return ans

print(longest_arith_seq([3,6,9,12]))  # 4
```
