# 11. Palindrome Partitioning

## 1. Palindrome Partitioning I (LC 131)
Return all partitions where every part is palindrome.
Backtracking + palindrome check/precompute.

## 2. Palindrome Partitioning II (LC 132)
Minimum cuts.
```python
def minCut(s):
    n=len(s)
    pal=[[False]*n for _ in range(n)]
    for i in range(n-1,-1,-1):
        for j in range(i,n):
            pal[i][j] = (s[i]==s[j]) and (j-i<2 or pal[i+1][j-1])
    dp=[10**9]*n
    for i in range(n):
        if pal[0][i]: dp[i]=0
        else:
            for j in range(1,i+1):
                if pal[j][i]: dp[i]=min(dp[i],dp[j-1]+1)
    return dp[n-1]
```

## 3. Edge cases
- already palindrome => 0
- single char
- all same chars
- "abcbm" => 2

## 4. Question bank
- LC 131 Palindrome Partitioning
- LC 132 Palindrome Partitioning II
- LC 1278 Palindrome Partitioning III
- LC 1745 Palindrome Partitioning IV
- LC 647 Palindromic Substrings
- GFG Palindromic Partitioning

## 5. Pattern
Precompute isPalindrome table, then partition DP.
