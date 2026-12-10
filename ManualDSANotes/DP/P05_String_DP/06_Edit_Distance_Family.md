# 6. Edit Distance Family

## 1. Edit Distance (LC 72)
Operations: insert, delete, replace.
`dp[i][j]` min ops to convert a[:i] to b[:j].

```python
def minDistance(a,b):
    n,m=len(a),len(b)
    dp=[[0]*(m+1) for _ in range(n+1)]
    for i in range(n+1): dp[i][0]=i
    for j in range(m+1): dp[0][j]=j
    for i in range(1,n+1):
        for j in range(1,m+1):
            if a[i-1]==b[j-1]:
                dp[i][j]=dp[i-1][j-1]
            else:
                dp[i][j]=1+min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
    return dp[n][m]
```

## 2. Edge cases
- empty to empty
- one empty
- same strings
- completely different
- case sensitivity
- weighted costs (replace cost 2 etc.)

## 3. Question bank

### A) LC 72 Edit Distance
### B) GFG Edit Distance
### C) LC 583 Delete Operation for Two Strings
only delete: `n+m-2*lcs`.

### D) LC 712 Minimum ASCII Delete Sum
weighted deletions.
```python
if a[i-1]==b[j-1]: dp[i][j]=dp[i-1][j-1]
else dp[i][j]=min(dp[i-1][j]+ord(a[i-1]), dp[i][j-1]+ord(b[j-1]))
```

### E) LC 161 One Edit Distance
O(n) check.

### F) LC 1035/1143 subsequence variants
### G) Wildcard/regex matching (next)
### H) Minimum operations to convert string with only insert/delete
LCS.

### I) Damerau-Levenshtein (transposition)
extra operation.

### J) Print edit operations
backtrack.

### K) Word edit with dictionary
Word Ladder is BFS, not edit DP.

### L) Longest common subsequence as edit distance with only insert/delete
relation.

## 4. Mental model
- insert into a = move j
- delete from a = move i
- replace = move both
