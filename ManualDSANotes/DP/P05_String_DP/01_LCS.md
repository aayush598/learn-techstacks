# 1. Longest Common Subsequence (LCS)

## Core pattern
Two strings/sequences, keep order, not necessarily contiguous.
State compares prefixes.

## State
`dp[i][j] = LCS length of a[:i], b[:j]`.

## Transition
- if `a[i-1]==b[j-1]`: `dp[i][j] = 1 + dp[i-1][j-1]`
- else `dp[i][j] = max(dp[i-1][j], dp[i][j-1])`

## Base
`dp[0][j]=dp[i][0]=0`.

## Code
```python
def lcs(a,b):
    n,m=len(a),len(b)
    dp=[[0]*(m+1) for _ in range(n+1)]
    for i in range(1,n+1):
        for j in range(1,m+1):
            if a[i-1]==b[j-1]:
                dp[i][j]=1+dp[i-1][j-1]
            else:
                dp[i][j]=max(dp[i-1][j],dp[i][j-1])
    return dp[n][m]
```
Space O(min(n,m)) possible if only length.

## Edge cases
- empty string => 0
- no common chars
- identical strings => min length
- case sensitive? ("A" != "a")
- Unicode/multichar tokens
- very long strings: O(n*m) may be tight in Python

## Question bank (same pattern)

### A) LCS length (LC 1143)
Base problem.

### B) Print LCS (GFG)
Backtrack from dp[n][m].
```python
i,j=n,m; ans=[]
while i>0 and j>0:
    if a[i-1]==b[j-1]: ans.append(a[i-1]); i-=1; j-=1
    elif dp[i-1][j] >= dp[i][j-1]: i-=1
    else: j-=1
return ''.join(reversed(ans))
```

### C) Print all LCS
Backtrack all paths (can be many) + memo/set.

### D) Shortest Common Supersequence length (LC 1092)
`n+m-lcs`.

### E) Shortest Common Supersequence string (LC 1092)
Build by merging using LCS table.

### F) Minimum insertions/deletions to convert A to B (GFG)
delete = `len(a)-lcs`, insert = `len(b)-lcs`.

### G) Minimum deletions to make strings equal (LC 583)
`n+m-2*lcs`.

### H) Longest Palindromic Subsequence (LC 516)
`lcs(s, s[::-1])`.

### I) Minimum insertions to make palindrome (LC 1312)
`n-lps`.

### J) Minimum deletions to make palindrome
same as insertions.

### K) Longest repeating subsequence (GFG)
LCS of string with itself but indices different:
`if a[i-1]==b[j-1] and i!=j: dp[i-1][j-1]+1`.

### L) Sequence Pattern Matching (LC 392 is two-pointer, but DP form exists)
Is s subsequence of t?

### M) LCS of 3 strings (GFG)
`dp[i][j][k]`.

### N) LCS with at most k changes
advanced state.

### O) Max dot product of two subsequences (LC 1458)
similar 2D DP but no zero option unless needed.

### P) Uncrossed lines (LC 1035)
Exactly LCS.

### Q) Minimum ASCII delete sum (LC 712)
weighted LCS/edit.

### R) Longest common substring (contiguous) - different
reset to 0 on mismatch.

## How to recognize
- "subsequence" in 2 strings
- "minimum insert/delete to make equal"
- "palindrome subsequence" (string + reverse)
- "supersequence"
