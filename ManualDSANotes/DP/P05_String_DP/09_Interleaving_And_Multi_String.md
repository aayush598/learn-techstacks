# 9. Interleaving / Multi-String DP

## 1. Interleaving String (LC 97)
`dp[i][j]` = can form s3[:i+j] using s1[:i] and s2[:j].

```python
def isInterleave(s1,s2,s3):
    n,m=len(s1),len(s2)
    if n+m!=len(s3): return False
    dp=[[False]*(m+1) for _ in range(n+1)]
    dp[0][0]=True
    for i in range(n+1):
        for j in range(m+1):
            if i>0 and s1[i-1]==s3[i+j-1]: dp[i][j]|=dp[i-1][j]
            if j>0 and s2[j-1]==s3[i+j-1]: dp[i][j]|=dp[i][j-1]
    return dp[n][m]
```

## 2. Edge cases
- length mismatch
- empty strings
- common prefixes
- s1="aabcc", s2="dbbca", s3="aadbbcbcac"

## 3. Question bank

### A) LC 97 Interleaving String
### B) LCS of 3 strings
`dp[i][j][k]`.
### C) Distinct subsequences across strings
### D) Shortest supersequence of multiple strings
hard (TSP+DP).
### E) Is subsequence with wildcards
### F) Check if s3 is shuffle of s1,s2 (order preserved)
same as interleaving.

## 4. Pattern
Two pointers/indices moving in two sources => 2D DP.
