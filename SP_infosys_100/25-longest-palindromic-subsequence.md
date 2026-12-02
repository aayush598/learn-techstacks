# 25. Longest Palindromic Subsequence

**Difficulty:** Medium | **Pattern:** Interval DP on strings | **One-line idea:** dp[i][j] is the longest palindromic subsequence length inside s[i..j]; matching ends add 2, otherwise drop one end.

## 1. Problem (simple words)

Given a string `s`, find the length of the longest subsequence that is a palindrome.

A subsequence keeps the original order but may skip characters. A palindrome reads the same forwards and backwards.

- Input: one string s.
- Output: one integer, the maximum palindrome subsequence length.
- Constraints: length up to about 1000. Only lowercase English letters.

Note: this is a subsequence, not a substring. The characters do not need to be next to each other.

## 2. Sample Input / Output

Example 1:

```text
Input: s = "bbbab"
Output: 4
Explanation: The longest palindromic subsequence is "bbbb" (skip the a).
```

Example 2:

```text
Input: s = "cbbd"
Output: 2
Explanation: "bb" is a palindrome of length 2.
```

Example 3:

```text
Input: s = "a"
Output: 1
Explanation: A single character is a palindrome.
```

Example 4:

```text
Input: s = "abcde"
Output: 1
Explanation: All characters are different, so only one character can be chosen.
```

## 3. Brute Force Idea

Try every subsequence, check whether it is a palindrome, and keep the longest. There are 2^n subsequences, so the time is O(2^n * n). This is far too slow. A better brute force is recursion on the two ends with memoization, which already gives the DP solution.

## 4. Optimal Approach (step by step)

Pattern: interval DP. The state is a range `[i, j]` of the string.

Let `dp[i][j]` = length of the longest palindromic subsequence in `s[i..j]`.

Base case:

- `dp[i][i] = 1` for every i. A single character is a palindrome.

Transition, for ranges of length 2 and more:

- If `s[i] == s[j]`, we can use both ends: `dp[i][j] = dp[i+1][j-1] + 2`.
- If `s[i] != s[j]`, at least one end cannot be in the best palindrome: `dp[i][j] = max(dp[i+1][j], dp[i][j-1])`.

Fill order matters. Each cell needs the range inside it, so process ranges by increasing length, not by a plain row-by-row scan.

Why it works: any palindrome inside `s[i..j]` either uses both matching ends or it does not. If it uses both, the middle is the best palindrome of the inner range. If not, it lies fully in one of the two shorter ranges.

Dry run on s = "bbbab" (indices 0..4). Some cells:

| Range | Chars | Result | Why |
|-------|-------|--------|-----|
| [0,0] | b | 1 | base |
| [0,1] | bb | 2 | ends match, 0 + 2 |
| [1,4] | bbab | 3 | ends b,b match, inner "ba" gives 1, so 1+2 |
| [0,4] | bbbab | 4 | ends b,b match, inner "bba" gives 2, so 2+2 |

Answer `dp[0][4] = 4`.

Pseudo-code:

```text
for i in 0..n-1: dp[i][i] = 1
for length in 2..n:
  for i in 0..n-length:
    j = i + length - 1
    if s[i] == s[j]:
      dp[i][j] = (dp[i+1][j-1] if length > 2 else 0) + 2
    else:
      dp[i][j] = max(dp[i+1][j], dp[i][j-1])
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int longestPalindromeSubseq(const string& s) {
    int n = (int)s.size();
    if (n == 0) return 0;

    vector<vector<int>> dp(n, vector<int>(n, 0));
    for (int i = 0; i < n; ++i) dp[i][i] = 1;

    for (int len = 2; len <= n; ++len) {
        for (int i = 0; i + len - 1 < n; ++i) {
            int j = i + len - 1;
            if (s[i] == s[j]) {
                int inner = (len > 2) ? dp[i + 1][j - 1] : 0;
                dp[i][j] = inner + 2;
            } else {
                dp[i][j] = max(dp[i + 1][j], dp[i][j - 1]);
            }
        }
    }

    return dp[0][n - 1];
}

int main() {
    cout << longestPalindromeSubseq("bbbab") << "\n";
    cout << longestPalindromeSubseq("cbbd") << "\n";
    cout << longestPalindromeSubseq("a") << "\n";
    cout << longestPalindromeSubseq("abcde") << "\n";
    cout << longestPalindromeSubseq("") << "\n";
    return 0;
}
```

Output:

```text
4
2
1
1
0
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n^2) | O(n^2) | There are about n^2 ranges, each takes O(1). The table can be reduced to two rows because a range only needs shorter ranges. |

## 7. Edge Cases & Common Mistakes

- Empty string: return 0. Do not index `dp[0][n-1]` when n is 0.
- Single character: answer 1.
- Do not confuse subsequence with substring. "abcba" as a substring needs contiguous chars; here we can skip.
- Be careful with `dp[i+1][j-1]` when the range has length 2. It points outside the valid middle; use 0 for that inner length.
- Fill by increasing range length. A row-by-row scan may read cells that are not computed yet.
- All distinct characters: answer 1, not 0.
- If the problem asks for the actual subsequence, reconstruct by walking the table from `(0, n-1)`.

## 8. Pattern Family / Variations

- **Longest Palindromic Substring** - the chosen characters must be contiguous - use expand-around-center or a different DP where a range is fully palindromic.
- **Palindrome Partitioning II** - split the string into the fewest palindromes - precompute palindrome ranges, then do a 1D cut DP.
- **Count Palindromic Subsequences** - count all palindromic subsequences, not just the longest - use a counting DP and handle duplicates with inclusion-exclusion.
- **Longest Palindromic Subsequence after deleting at most k chars** - add a dimension for the budget - state `(i, j, k)`.
- **Minimum insertions to make a string palindrome** - answer is `n - LPS(s)` - the characters not in the LPS must be paired with inserted copies.
- **Minimum deletions to make a string palindrome** - also `n - LPS(s)` - delete everything outside the LPS.
- **Longest Common Subsequence of s and reverse(s)** - LPS(s) equals LCS(s, reverse(s)) - use the LCS table of size n by n.
- **Reverse the problem: build the shortest palindrome** - use LPS to find the largest palindromic prefix, then mirror the rest.
- **Palindromic substrings count** - count all palindromic substrings - expand around each center in O(n^2) or use Manacher in O(n).

## 9. Quick Revision Notes

- `dp[i][j]` = LPS length in `s[i..j]`.
- Equal ends: inner + 2. Different ends: max of dropping left or right.
- Base: every single char is 1.
- Fill by increasing length, because inner ranges must be ready first.
- Answer at `dp[0][n-1]`.
- LPS(s) = LCS(s, reverse(s)); use this as a quick cross-check.

## 10. Interview Tips

- Say clearly that order is kept but characters may be skipped. This separates it from substring problems.
- Draw the length-by-length fill order. It is the main thing interviewers check.
- Mention the LCS-with-reverse alternative as a sanity check.
- Time budget: about 10 minutes. Then test empty, single char, and all-distinct strings.
