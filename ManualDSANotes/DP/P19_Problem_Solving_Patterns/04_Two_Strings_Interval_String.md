# Pattern: Two Strings / String Interval / String Partition

## Two prefixes
`dp[i][j]` over s[:i], t[:j]
- LCS, edit distance, wildcard, distinct subsequences, interleaving

## One interval
`dp[i][j]` over s[i..j]
- LPS, palindromic substrings, scramble string

## Partition
`dp[i]` over prefix
- word break, palindrome partition, decode ways
