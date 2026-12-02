# 35. Distinct Subsequences

**Difficulty:** Hard | **Pattern:** Dynamic Programming (2D counting) | **One-line idea:** Count how many ways we can delete characters from `s` to get `t`.

## 1. Problem (simple words)

We have two strings `s` and `t`. We delete some characters from `s` (possibly none)
without changing the order of the remaining characters. Count how many different ways
produce exactly `t`. Two ways are different if we delete different positions.

Input: strings `s` and `t`. Output: number of ways (fits in 32-bit in the classic problem).
Constraints: lengths up to 1000 each. Only letters are used.

## 2. Sample Input / Output

Example 1
```
Input: s = "rabbbit", t = "rabbit"
Output: 3
Explanation: We must delete one of the three 'b' characters, giving 3 ways.
```

Example 2
```
Input: s = "babgbag", t = "bag"
Output: 5
Explanation: There are 5 ways to pick 'b', then 'a', then 'g' in order.
```

Example 3
```
Input: s = "abc", t = ""
Output: 1
Explanation: Delete everything from s to get the empty string; only 1 way.
```

## 3. Brute Force Idea

Generate every subsequence of `s` (there are `2^n` of them) and check if it equals `t`.
This is `O(2^n * n)`, far too slow. We need to count without listing them.

## 4. Optimal Approach (step by step)

Pattern: **2D counting DP**. Let `dp[i][j]` = number of ways to form the first `j`
characters of `t` using the first `i` characters of `s`.

Base:
- `dp[i][0] = 1` for all `i` (empty target needs one way: delete all).
- `dp[0][j] = 0` for `j > 0` (cannot form a non-empty target from nothing).

Transition when looking at `s[i-1]` and `t[j-1]`:
- If they are equal, we may **use** this char: `dp[i-1][j-1]`.
  We may also **skip** it: `dp[i-1][j]`. So add both.
- If they differ, we must skip it: `dp[i][j] = dp[i-1][j]`.

Table for the important rule:

| Case | Formula |
|------|---------|
| `s[i-1] == t[j-1]` | `dp[i][j] = dp[i-1][j-1] + dp[i-1][j]` |
| `s[i-1] != t[j-1]` | `dp[i][j] = dp[i-1][j]` |

We can keep only one row of size `m+1`. Loop `j` from `m` down to 1, so `dp[j-1]` is
still from the previous row (not overwritten this step).

Dry run on sample 1, `s="rabbbit"`, `t="rabbit"`:
- The only extra char in `s` is an extra `b` (there are three `b`s where `t` needs two).
- Choosing which `b` to skip gives exactly 3 ways, matching the output.

Pseudo-code:
```
dp[0] = 1
for ch in s:
    for j from len(t) down to 1:
        if ch == t[j-1]:
            dp[j] += dp[j-1]
return dp[len(t)]
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

unsigned long long numDistinct(const string& s, const string& t) {
    int m = (int)t.size();
    vector<unsigned long long> dp(m + 1, 0);
    dp[0] = 1;

    for (char ch : s) {
        for (int j = m; j >= 1; --j) {
            if (ch == t[j - 1]) {
                dp[j] += dp[j - 1];
            }
        }
    }

    return dp[m];
}

int main() {
    cout << numDistinct("rabbbit", "rabbit") << "\n";
    cout << numDistinct("babgbag", "bag") << "\n";
    cout << numDistinct("abc", "") << "\n";
    return 0;
}
```

Output:
```
3
5
1
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n * m) | O(m) | Process each `s` char, loop over `t` length; only one row stored. |

## 7. Edge Cases & Common Mistakes

- Empty `t`: answer is 1 (delete everything).
- Empty `s` with non-empty `t`: answer is 0.
- `len(t) > len(s)`: answer is 0 early.
- Loop `j` **downward**; upward reuses `dp[j-1]` already changed this step.
- Do not reset `dp[j]` when chars differ; the old value must carry forward.
- If counts are huge, take modulo as the problem asks. In C++, use `unsigned long long` or modulo arithmetic.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Number of Distinct Subsequences (LC 940)** - count different strings, not position ways - use `last[char]` to subtract duplicates.
- **Longest Common Subsequence** - take `max` instead of adding counts.
- **Edit Distance** - count minimum insert/delete/replace moves, not ways.
- **Wildcard Matching** - boolean DP where `*` matches any sequence.
- **Regular Expression Matching** - boolean DP with `.` and `*`.
- **Count Palindromic Subsequences** - interval DP `dp[i][j]` on one string.
- **Delete Operation for Two Strings** - answer is `n + m - 2 * LCS`.
- **Reverse problem: build `t` from `s` by insertions** - count insertion ways; similar two-string DP.
- **Distinct Subsequences with modulo** - same DP, add `% MOD` after each update.
- **Shortest Common Supersequence** - uses LCS length, a sibling of this DP.

## 9. Quick Revision Notes

- `dp[j]` = ways to form the first `j` chars of `t`.
- `dp[0] = 1` always.
- On a match, `dp[j] += dp[j-1]`.
- Loop `j` from `m` down to 1.
- No match means the value stays unchanged.

## 10. Interview Tips

- Draw the `(i, j)` table; it makes the match/no-match rule obvious.
- Say clearly why we add both choices on a match (use or skip this character).
- Mention the 1D space optimization and the downward loop.
- Time budget: 4 minutes for recurrence, 8 minutes for code, 3 minutes for edges.
