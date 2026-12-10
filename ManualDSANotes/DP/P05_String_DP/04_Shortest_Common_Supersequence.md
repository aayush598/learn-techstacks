# 4. Shortest Common Supersequence (SCS)

## 1. Problem
Shortest string that has both A and B as subsequences.

## 2. Length
`len(A)+len(B)-LCS(A,B)`.

## 3. Build SCS
```python
def shortestCommonSupersequence(a,b):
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
        elif dp[i-1][j] >= dp[i][j-1]:
            res.append(a[i-1]); i-=1
        else:
            res.append(b[j-1]); j-=1
    while i>0: res.append(a[i-1]); i-=1
    while j>0: res.append(b[j-1]); j-=1
    return ''.join(reversed(res))
```

## 4. Edge cases
- one empty => other
- same strings => same
- no common chars => concatenation (but shortest is len(a)+len(b), many orders)
- multiple valid answers

## 5. Question bank

### A) LC 1092 Shortest Common Supersequence
### B) GFG Shortest Common Supersequence
### C) Minimum insertions to make string A contain B as subsequence
SCS-like.
### D) Print SCS (GFG)
### E) SCS length only
just formula.
### F) Minimum number of deletions and insertions (GFG)
`(n-lcs) + (m-lcs)`.
### G) Make string palindrome by inserting chars (LC 1312)
SCS(s, reverse(s)) relation / LPS.
### H) Merge two strings alternately? no.

## 6. Pattern
LCS gives common skeleton; SCS inserts non-common chars around it.
