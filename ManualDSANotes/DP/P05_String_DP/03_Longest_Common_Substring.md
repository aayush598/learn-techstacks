# 3. Longest Common Substring

## 1. Problem
Longest contiguous string present in both A and B.

## 2. State
`dp[i][j] = length of common suffix for prefixes A[:i], B[:j]`.

## 3. Transition
if `A[i-1]==B[j-1]`: `dp[i][j]=1+dp[i-1][j-1]`
else `0`

Answer is max cell.

## 4. Code
```python
def lcsubstring(a,b):
    n,m=len(a),len(b)
    dp=[[0]*(m+1) for _ in range(n+1)]
    ans=0; end=0
    for i in range(1,n+1):
        for j in range(1,m+1):
            if a[i-1]==b[j-1]:
                dp[i][j]=1+dp[i-1][j-1]
                if dp[i][j]>ans:
                    ans=dp[i][j]; end=i
    return a[end-ans:end]
```

## 5. Edge cases
- no common chars
- whole string common
- multiple same length answers
- case sensitivity
- spaces/special chars
- can optimize space to 1D but need to be careful (prev diagonal)

## 6. Question bank

### A) Longest Common Substring (GFG)
Return length or string.

### B) Longest Repeating Substring
suffix array/binary search+hash; DP also possible for small n.

### C) Longest Common Suffix
related.

### D) Maximum length of repeated subarray (LC 718)
same as LCSubstring but for arrays.
```python
# same DP
```

### E) Find length of longest common prefix of all strings
not DP.

### F) Common substring of k strings
harder.

### G) Minimum deletions to make sequence sorted? no.

### H) Longest palindromic substring (LC 5)
different: inside one string.

### I) Count common substrings
sum of dp values? not directly; need suffix structures.

## 7. Subsequence vs Substring
- subsequence: skip allowed => take max(dp[i-1][j],dp[i][j-1]) on mismatch
- substring: contiguous => reset to 0 on mismatch
