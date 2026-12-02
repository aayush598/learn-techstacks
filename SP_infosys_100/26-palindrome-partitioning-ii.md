# 26. Palindrome Partitioning II

**Difficulty:** Hard | **Pattern:** Palindrome DP + 1D Cut DP | **One-line idea:** first mark which substrings are palindromes, then dp[i] is the fewest cuts for the first i characters.

## 1. Problem (simple words)

Given a string `s`, split it into pieces so that every piece is a palindrome. Find the minimum number of cuts needed.

A cut is placed between two characters. If the whole string is already a palindrome, zero cuts are needed.

- Input: one string s.
- Output: the minimum number of cuts.
- Constraints: length up to about 2000. Only lowercase English letters.

Example of cuts: "aab" can be cut as "aa" | "b", which needs 1 cut.

## 2. Sample Input / Output

Example 1:

```text
Input: s = "aab"
Output: 1
Explanation: Cut once into "aa" and "b". Both are palindromes.
```

Example 2:

```text
Input: s = "a"
Output: 0
Explanation: A single character is already a palindrome, so no cut is needed.
```

Example 3:

```text
Input: s = "ab"
Output: 1
Explanation: Cut into "a" and "b".
```

Example 4:

```text
Input: s = "racecar"
Output: 0
Explanation: The whole string is a palindrome.
```

## 3. Brute Force Idea

Try every possible cut position using recursion. For each piece, check whether it is a palindrome. This explores up to 2^(n-1) ways of cutting and can take O(n * 2^n) time. The same suffixes are solved many times, so we need DP.

## 4. Optimal Approach (step by step)

This problem has two DP layers.

Step 1: precompute palindromes.

Let `isPal[i][j]` be true if `s[i..j]` is a palindrome.

- Single characters are palindromes.
- A range is a palindrome if `s[i] == s[j]` and the inside `s[i+1..j-1]` is a palindrome (or the range has length 1 or 2).

Fill `i` from n-1 down to 0, and `j` from i up to n-1. Then `isPal[i+1][j-1]` is already known.

Step 2: minimum cuts.

Let `dp[i]` = minimum cuts for the prefix `s[0:i]` (first i characters).

- If `s[0:i]` itself is a palindrome, `dp[i] = 0`.
- Otherwise try every last piece `s[j:i]`. If it is a palindrome, we pay one cut before it: `dp[j] + 1`.
- Take the minimum over all valid j.
- Also remember the fallback of cutting every character: at most `i - 1` cuts.

Why it works: the last piece of any valid partition is some palindrome `s[j:i]`, and before it we need the best partition of `s[0:j]`. That is exactly the subproblem `dp[j]`.

Dry run on s = "aab":

| prefix i | substring | is palindrome? | best dp[i] |
|----------|-----------|----------------|------------|
| 1 | "a" | yes | 0 |
| 2 | "aa" | yes | 0 |
| 3 | "aab" | no | last piece "b" is pal, dp[2] + 1 = 1 |

Answer `dp[3] = 1`.

Pseudo-code:

```text
compute isPal[i][j]
dp[0] = 0
for i in 1..n:
  if isPal[0][i-1]: dp[i] = 0
  else:
    dp[i] = i - 1
    for j in 1..i-1:
      if isPal[j][i-1]:
        dp[i] = min(dp[i], dp[j] + 1)
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int minCut(const string& s) {
    int n = (int)s.size();
    if (n <= 1) return 0;

    vector<vector<bool>> isPal(n, vector<bool>(n, false));
    for (int i = n - 1; i >= 0; --i) {
        for (int j = i; j < n; ++j) {
            if (s[i] == s[j] && (j - i <= 2 || isPal[i + 1][j - 1])) {
                isPal[i][j] = true;
            }
        }
    }

    vector<int> dp(n + 1, 0);
    for (int i = 1; i <= n; ++i) {
        if (isPal[0][i - 1]) {
            dp[i] = 0;
        } else {
            int best = i - 1;
            for (int j = 1; j < i; ++j) {
                if (isPal[j][i - 1]) {
                    best = min(best, dp[j] + 1);
                }
            }
            dp[i] = best;
        }
    }

    return dp[n];
}

int main() {
    cout << minCut("aab") << "\n";
    cout << minCut("a") << "\n";
    cout << minCut("ab") << "\n";
    cout << minCut("racecar") << "\n";
    cout << minCut("abcde") << "\n";
    return 0;
}
```

Output:

```text
1
0
1
0
4
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n^2) | O(n^2) | Palindrome table takes O(n^2); the cut DP scans j for each i, also O(n^2). The cut array itself is O(n). |

With the expand-around-center trick, the palindrome information can be generated in O(n^2) time and O(n^2) or O(n) space, and the cut DP can be merged into one pass for better constants.

## 7. Edge Cases & Common Mistakes

- Empty string: no cuts, return 0. Handle before building a table.
- Single character: return 0.
- The whole string may already be a palindrome. Check `isPal[0][i-1]` first.
- Off-by-one in `dp` indexing: `dp[i]` means the first i chars, not the char at index i.
- The inner check `isPal[i+1][j-1]` is only safe when `j - i <= 2`, because then the inside is empty or a single char.
- Do not count a cut after the last piece. The formula `dp[j] + 1` already counts only separators.
- A greedy split can fail; for example long palindromes on the right may be better than short ones on the left.
- If the problem asks for the actual pieces, store the chosen cut position and reconstruct.

## 8. Pattern Family / Variations

- **Palindrome Partitioning (list all partitions)** - output every valid partition, not the minimum - use backtracking with the same `isPal` table for pruning.
- **Palindrome Partitioning III** - at most k pieces, change one character at cost 1, minimize cost - 2D DP over prefix length and number of pieces.
- **Palindrome Partitioning IV** - decide if the string can be split into exactly three palindromes - precompute palindromes and try the two cut points.
- **Longest Palindromic Subsequence** - find the longest palindrome inside, not a partition - interval DP with equal-end plus 2.
- **Minimum insertions to make a palindrome** - answer is `n - LPS`, different from the cut count.
- **Split string into maximum palindromes** - maximize the number of pieces - use DP with max instead of min and add 1 per piece.
- **Reverse the problem: given the minimum cuts, find a string** - construct any string whose answer equals k - build k+1 palindrome blocks.
- **Partition into palindromes with a cost per piece** - each piece has a cost depending on its content - change `+1` to `+cost(j, i)`.
- **Count the number of minimum-cut partitions** - keep both the minimum cuts and the number of ways to reach it in the DP.

## 9. Quick Revision Notes

- Two steps: palindrome table first, then cut DP.
- `isPal[i][j]` = `s[i]==s[j] and (short range or isPal[i+1][j-1])`.
- `dp[i]` = min cuts for the first i characters.
- If prefix is a palindrome, `dp[i] = 0`; else `min(dp[j] + 1)` over palindromic last pieces.
- Answer at `dp[n]`.
- Cuts equal pieces minus one. Do not add a trailing cut.

## 10. Interview Tips

- Explain the two-layer structure before coding. Many candidates try to do everything in one table and get stuck.
- Show why the last-piece decomposition is valid.
- Mention the fallback of `i-1` cuts so the DP always has a value.
- Time budget: about 15 minutes. Test one char, already-palindrome, and all-distinct strings.
