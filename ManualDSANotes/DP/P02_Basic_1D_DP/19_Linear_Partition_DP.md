# 19. Linear Partition DP (Pattern: last cut / last segment)

## 1. Pattern
Split prefix into valid segments.
`dp[i] = best answer for s[0:i]`.
Try last cut j: `dp[i] = best(dp[j] + cost(j,i))`.

## 2. Examples

### A) Word Break (LC 139)
```python
def wordBreak(s,wordDict):
    ws=set(wordDict); n=len(s)
    dp=[False]*(n+1); dp[0]=True
    for i in range(1,n+1):
        for j in range(i):
            if dp[j] and s[j:i] in ws:
                dp[i]=True; break
    return dp[n]
```

### B) Palindrome Partitioning II (LC 132)
min cuts.

### C) Extra Characters in String (LC 2707)

### D) Sentence screen fitting / decode ways
### E) Split array largest sum (also binary search)

### F) Partition array for maximum sum (LC 1043)
`dp[i]=max(dp[j] + max(arr[j:i])*(i-j))` for j in i-k..i-1.

## 3. Edge cases
- empty string
- no valid partition
- precompute palindrome/cost
- O(n^3) can be tight

## 4. Practice
- LC 139, 140, 132, 2707, 1043, 1105
- GFG Word Break
