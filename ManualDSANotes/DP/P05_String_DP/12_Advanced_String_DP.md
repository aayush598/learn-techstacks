# 12. Advanced String DP

## Question bank

### A) Scramble String (LC 87)
Interval DP on two strings.
`dp[i][j][len]` or memo (s1[i:i+l], s2[j:j+l]).

### B) Distinct Subsequences II (LC 940)
count unique subsequences.
`dp[i] = 2*dp[i-1] - dp[last[ch]-1]`

### C) Count Different Palindromic Subsequences (LC 730)
hard interval DP.

### D) Interleaving String (LC 97)

### E) Minimum ASCII Delete Sum (LC 712)

### F) Strange Printer (LC 664)
interval DP.

### G) Remove Boxes (LC 546)
3D interval DP.

### H) Longest Valid Parentheses (LC 32)
DP or stack.

### I) Word Break / Concatenated Words

### J) K-th smallest subsequence in lexicographic order
graph+DP counting.

## Edge cases
- duplicates
- empty
- mod
- string length 1000 means O(n^3) borderline in Python

## Pattern summary
- two strings prefixes => dp[i][j]
- one string interval => dp[i][j]
- one string prefix partition => dp[i]
- parse/count strings => dp with states
