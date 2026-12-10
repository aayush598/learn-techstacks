# 2. LIS O(n log n) (Patience Sorting)

## 1. Idea
`tails[k]` = minimum tail value of an increasing subsequence of length k+1.
For each x:
- find first index in tails >= x (lower_bound) for strictly increasing
- replace tails[i]=x or append

```python
import bisect
def lengthOfLIS(nums):
    tails=[]
    for x in nums:
        i=bisect.bisect_left(tails,x)
        if i==len(tails): tails.append(x)
        else: tails[i]=x
    return len(tails)
```

## 2. Edge cases
- duplicates:
  - strictly increasing: `bisect_left` (replace equal)
  - non-decreasing: `bisect_right`
- negative values ok
- tails is not actual LIS

## 3. Question bank

### A) LC 300 LIS length
### B) Russian Doll Envelopes (LC 354)
Sort width asc, height desc for same width; LIS on heights.
Why desc? prevents same width pairing.

```python
def maxEnvelopes(envelopes):
    envelopes.sort(key=lambda x:(x[0],-x[1]))
    tails=[]
    for _,h in envelopes:
        i=bisect.bisect_left(tails,h)
        if i==len(tails): tails.append(h)
        else: tails[i]=h
    return len(tails)
```

### C) Minimum deletions to make array sorted
n - len(LNDS).

### D) Longest non-decreasing subsequence
use bisect_right.

### E) Max increasing subsequence sum? not this.
### F) LC 1671 Mountain array removals
LIS from left/right.

### G) LC 2111 Minimum Operations to Make Array K-Increasing
split into k subsequences, need each non-decreasing.
ops = groupLen - LNDS(group).

### H) Pile of boxes / building bridges
sort + LIS.

### I) Find number of LIS still O(n^2) usually or Fenwick.

## 4. Common bug
Using wrong bisect for duplicates.
Example [1,2,2,3]: strict LIS len 3, non-decreasing 4.
