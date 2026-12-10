# 5. Palindromic Subsequence DP

## 1. Longest Palindromic Subsequence (LPS) LC 516
State: `dp[i][j]` = LPS length in s[i..j].

```python
def longestPalindromeSubseq(s):
    n=len(s)
    dp=[[0]*n for _ in range(n)]
    for i in range(n-1,-1,-1):
        dp[i][i]=1
        for j in range(i+1,n):
            if s[i]==s[j]:
                dp[i][j]=2 + (dp[i+1][j-1] if i+1<=j-1 else 0)
            else:
                dp[i][j]=max(dp[i+1][j], dp[i][j-1])
    return dp[0][n-1]
```

Also `LCS(s, reverse(s))`.

## 2. Longest Palindromic Substring (LC 5)
Contiguous. Expand around center or interval DP.
```python
# expand center
def longestPalindrome(s):
    res=''
    for i in range(len(s)):
        for l,r in ((i,i),(i,i+1)):
            while l>=0 and r<len(s) and s[l]==s[r]: l-=1; r+=1
            if r-l-1 > len(res): res=s[l+1:r]
    return res
```

## 3. Edge cases
- empty
- single char
- all same "aaaa"
- "ab" => "a"
- case sensitivity

## 4. Question bank

### A) LC 516 Longest Palindromic Subsequence
### B) LC 5 Longest Palindromic Substring
### C) LC 647 Palindromic Substrings (count)
`dp[i][j]` boolean palindrome.

### D) LC 1312 Min insertions to make palindrome
`n - LPS`.

### E) Min deletions to make palindrome (GFG)
`n - LPS`.

### F) LC 1216 Valid Palindrome III (k deletions)
check if LPS >= n-k.

### G) LC 730 Count Different Palindromic Subsequences (hard)
3D/interval DP with char counting.

### H) LC 1682 Longest Palindromic Subsequence II
alternating not equal adjacent in subsequence.

### I) Palindrome partitioning (LC 131/132)
uses palindrome table.

### J) Longest palindromic substring after one replacement
advanced.

## 5. Fast recognition
- "subsequence palindrome" => LPS / interval DP
- "substring palindrome" => expand / boolean interval DP
- "min insert/delete to palindrome" => n-LPS
