# 5. Palindrome Partitioning / Interval Palindrome DP

## 1. Precompute palindrome table
`pal[i][j] = s[i]==s[j] and (j-i<2 or pal[i+1][j-1])`.

## 2. Min cuts (LC 132)
`dp[i]=min cuts for s[:i+1]`.
If pal[0][i] => 0 else min(dp[j-1]+1).

## 3. All partitions (LC 131)
Backtracking.

## 4. Palindrome Partitioning III (LC 1278)
change chars so string becomes k palindromic substrings.
- cost[i][j] = changes to make i..j palindrome
- dp[i][k] = min cost for prefix ending at i into k parts

## 5. Edge cases
- single char
- whole palindrome
- all same
- k==len(s)

## 6. Question bank
- LC 131,132,1278,1745
- LC 647 count palindromic substrings
- LC 516 LPS
- GFG palindromic patitioning
- Min insertions/deletions for palindrome
