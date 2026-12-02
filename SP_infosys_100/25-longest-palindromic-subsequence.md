# 25. Longest Palindromic Subsequence

**Difficulty:** Medium | **Pattern:** Interval DP on strings (table for string ranges) | **One-line idea:** Look at both ends of a string range: if they match, add 2; if not, try removing one end.

## 1. Problem (simple words)

You are given a string. A **subsequence** means you can pick some letters in the same order, but you may skip letters. A **palindrome** is a word that reads the same forward and backward, like "abba".

We want the longest subsequence that is a palindrome.

**Real-life example:** Imagine picking beads from a row in order to make a symmetric necklace. You can skip beads, but you cannot change their order.

**What we need to return:** The length (number) of that longest palindromic subsequence.

**Input/constraints in plain words:**
- One string `s`.
- String length can be up to about 1000.
- Letters are lowercase English letters.

## 2. Sample Input / Output

Example 1:

```text
Input: s = "bbbab"
Output: 4
Explanation: "bbbb" is a palindromic subsequence (skip the 'a').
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

Try every subsequence, check if it is a palindrome, and keep the longest one. There are too many subsequences (2^n), so this is very slow. We need a way to remember answers for smaller string ranges.

## 4. Optimal Approach (step by step)

### The simple idea

Use a table `dp[i][j]`. It means: "longest palindromic subsequence length inside `s[i..j]`" (from index `i` to `j`). We fill this table for small ranges first, then bigger ranges. DP means remembering small answers in a table.

### Real-life analogy

Think of checking a word from both ends. If both ends are the same, they can form the outside of a palindrome. If they are different, one of the ends is not useful, so you try removing left end or right end.

### Step-by-step procedure

1. **Make a table.** Create `n x n` table filled with 0.
2. **Base case.** Every single character is a palindrome of length 1, so `dp[i][i] = 1`.
3. **Fill by range length.** First solve length 2, then length 3, and so on. This is important because bigger ranges need answers from smaller ranges.
4. **If ends match:** `s[i] == s[j]`, then `dp[i][j] = dp[i+1][j-1] + 2`. We add both ends.
5. **If ends do not match:** `dp[i][j] = max(dp[i+1][j], dp[i][j-1])`. Try removing left end or right end, keep the better one.
6. **Answer is whole string.** Return `dp[0][n-1]`.

### Small example: see data change

Example 1: `s = "bbbab"` (indices 0..4).

| Step | Range | Chars | Value | What happened |
|------|-------|-------|-------|---------------|
| 1 | [0,0]..[4,4] | b,b,b,a,b | 1 | Single letters |
| 2 | [0,1] | "bb" | 2 | Ends match: 0 + 2 |
| 3 | [1,3] | "bba" | 2 | Ends differ: max of "bb" and "ba" |
| 4 | [1,4] | "bbab" | 3 | Ends match (b,b): inner "ba" gives 1, so 3 |
| 5 | [0,4] | "bbbab" | 4 | Ends match (b,b): inner "bba" gives 2, so 4 |

### Pseudo-code

```text
for i in 0..n-1: dp[i][i] = 1

for length from 2 to n:
  for i from 0 to n-length:
    j = i + length - 1
    if s[i] == s[j]:
      inner = dp[i+1][j-1] if length > 2 else 0
      dp[i][j] = inner + 2
    else:
      dp[i][j] = max(dp[i+1][j], dp[i][j-1])

return dp[0][n-1]
```

### Why this is easy to remember

- **Ends match = add 2.** They can be the outside of a palindrome.
- **Ends differ = drop one end.** Try left removed or right removed.
- **Fill small to big.** Bigger range needs inner range answer.
- **Single letter = 1.** Easy base case.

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

| Time | Space | Why in plain words |
|------|-------|--------------------|
| O(n^2) | O(n^2) | We check about n^2 ranges. Each range takes only a small fixed amount of work. |

## 7. Edge Cases & Common Mistakes

- **Empty string:** return 0.
- **Single character:** return 1.
- **Subsequence vs substring:** subsequence can skip letters; substring cannot.
- **Length 2 range:** inner range does not exist, so treat inner as 0.
- **Wrong fill order:** fill by increasing length, not simple row order.
- **All different letters:** answer is 1.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Longest Palindromic Substring** - letters must be next to each other. Different problem.
- **Palindrome Partitioning II** - split string into fewest palindromes. Uses palindrome checks + cut DP.
- **Count Palindromic Subsequences** - count all, not just longest. Harder counting DP.
- **Minimum insertions to make palindrome** - answer is `n - LPS(s)`.
- **Minimum deletions to make palindrome** - also `n - LPS(s)`.
- **LCS of s and reverse(s)** - gives same answer as LPS. Good cross-check.
- **Palindromic substrings count** - count contiguous palindromes.
- **Longest Common Subsequence** - similar table idea on two strings.

## 9. Quick Revision Notes

- `dp[i][j]` = LPS length in `s[i..j]`.
- Match ends: inner + 2.
- Different ends: max(drop left, drop right).
- Fill by increasing length.
- Answer is `dp[0][n-1]`.

## 10. Interview Tips

- Clearly say "subsequence can skip letters".
- Explain why fill order is by length.
- Mention `n - LPS` gives minimum insertions/deletions for palindrome.
- Test empty, single char, and all-different strings.
