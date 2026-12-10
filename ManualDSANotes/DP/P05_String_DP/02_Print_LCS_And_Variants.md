# 2. Print LCS / All LCS / LCS Variants

## 1. Print one LCS
Build dp table, then backtrack.

```python
def printLCS(a,b):
    n,m=len(a),len(b)
    dp=[[0]*(m+1) for _ in range(n+1)]
    for i in range(1,n+1):
        for j in range(1,m+1):
            if a[i-1]==b[j-1]: dp[i][j]=1+dp[i-1][j-1]
            else: dp[i][j]=max(dp[i-1][j],dp[i][j-1])
    i,j=n,m; res=[]
    while i>0 and j>0:
        if a[i-1]==b[j-1]:
            res.append(a[i-1]); i-=1; j-=1
        elif dp[i-1][j] > dp[i][j-1]: i-=1
        elif dp[i-1][j] < dp[i][j-1]: j-=1
        else:
            # tie: choose one policy; for lexicographically smallest need care
            i-=1
    return ''.join(reversed(res))
```

## 2. Edge cases
- multiple LCS ("abc", "acb" => "ab" or "ac")
- empty
- no common
- very long strings (backtracking ok)

## 3. Question bank

### A) Print LCS (GFG)
Return any LCS.

### B) Print all LCS in lexicographic order (GFG hard)
Backtrack all paths from (n,m), memoize by (i,j) -> set of strings.
```python
from functools import lru_cache
@lru_cache(None)
def rec(i,j):
    if i==0 or j==0: return {""}
    if a[i-1]==b[j-1]:
        return {x+a[i-1] for x in rec(i-1,j-1)}
    if dp[i-1][j] > dp[i][j-1]: return rec(i-1,j)
    if dp[i][j-1] > dp[i-1][j]: return rec(i,j-1)
    return rec(i-1,j) | rec(i,j-1)
```
Edge case: may produce many strings; dedupe.

### C) Longest Repeating Subsequence (GFG)
LCS(s,s) but only when `i!=j`.
```python
if s[i-1]==s[j-1] and i!=j: dp[i][j]=1+dp[i-1][j-1]
else dp[i][j]=max(dp[i-1][j],dp[i][j-1])
```
Example: `AABEBCDD` => `ABD`.

### D) Shortest Common Supersequence print (LC 1092)
When chars match include once; when mismatch include char from direction you move and move.

### E) Minimum insertions/deletions to convert A->B
Use LCS.

### F) Longest Common Substring print
different table.

### G) LCS of 3 strings
3D DP.

### H) LCS for arrays (LC 1035 Uncrossed Lines)
same as LCS.

### I) Max dot product of two subsequences (LC 1458)
```python
# dp[i][j]
if a[i-1]*b[j-1] > 0:
  take = a[i-1]*b[j-1] + max(0, dp[i-1][j-1])
...
```
Edge case: all positive vs all negative pairings.

### J) Check if string is subsequence of another
2 pointers; DP not needed but related.

## 4. Pattern
- Need actual string => keep DP table.
- Need count => integer DP.
- Need all answers => backtrack + memo.
