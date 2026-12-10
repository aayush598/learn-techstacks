# Part 5 — String Dynamic Programming

## Core states
- `dp[i][j]` = answer for prefixes `s[0:i]`, `t[0:j]`
- `dp[i][j]` = answer for substring `s[i..j]` (interval-style)
- `dp[i][j]` = can/match/count starting at i,j

## Edge cases
- empty string
- same string
- one char
- repeated chars
- case sensitivity
- Unicode (if relevant)
- indices by length vs index

## Files
1. `01_LCS.md`
2. `02_Print_LCS_And_Variants.md`
3. `03_Longest_Common_Substring.md`
4. `04_Shortest_Common_Supersequence.md`
5. `05_Palindrome_Subsequence_DP.md`
6. `06_Edit_Distance_Family.md`
7. `07_Wildcard_And_Regex_Matching.md`
8. `08_Distinct_Subsequences.md`
9. `09_Interleaving_And_Multi_String.md`
10. `10_Word_Break_Family.md`
11. `11_Palindrome_Partitioning.md`
12. `12_Advanced_String_DP.md`
