# 23. Regular Expression Matching

**Difficulty:** Hard | **Pattern:** 2D String DP | **One-line idea:** dp[i][j] says whether the first i chars of s match the first j chars of pattern p, with special handling for "." and "*".

## 1. Problem (simple words)

You are given a text string `s` and a pattern `p`. Decide if the whole text matches the whole pattern.

The pattern has two special characters:

- `.` (dot) matches any single character.
- `*` matches zero or more copies of the character **just before it**. For example, `a*` means "", "a", "aa", "aaa", and so on.

The match must cover the entire string. Input: two strings s and p. Output: true or false. Constraints: lengths up to about 20 to 30 in the classic problem, and up to 10^3 in harder versions.

## 2. Sample Input / Output

Example 1:

```text
Input: s = "aa", p = "a*"
Output: true
Explanation: "a*" can produce "aa" (two copies of a).
```

Example 2:

```text
Input: s = "ab", p = ".*"
Output: true
Explanation: "." matches "a" and "*" repeats it, so ".*" can produce "ab".
```

Example 3:

```text
Input: s = "mississippi", p = "mis*is*p*."
Output: false
Explanation: The pattern cannot cover the trailing "pi" correctly.
```

Example 4 (empty text):

```text
Input: s = "", p = "a*"
Output: true
Explanation: "a*" can match zero copies, so it matches the empty string.
```

## 3. Brute Force Idea

Use recursion: at each step compare the next pattern token with the next text character. If the token has a `*`, try using it zero times or one more time. This branches a lot and can take exponential time, around O((m+n) * 2^(m+n)) in the worst case. The same (text index, pattern index) states repeat, so memoization or a DP table fixes it.

## 4. Optimal Approach (step by step)

Pattern: 2D string DP, but the `*` token looks two cells back.

Let `dp[i][j]` = true if `s[0:i]` matches `p[0:j]`.

Base cases:

- `dp[0][0] = true`: empty text matches empty pattern.
- For the first row, `dp[0][j]` is true only when `p[j-1] == '*'` and `dp[0][j-2]` is true. This means the `x*` token is used zero times.
- `dp[i][0] = false` for i > 0: a non-empty text cannot match an empty pattern.

Transition for `i >= 1`, `j >= 1`:

1. If `p[j-1]` is a normal character equal to `s[i-1]`, or `p[j-1] == '.'`:
   `dp[i][j] = dp[i-1][j-1]`. We consume one text char and one pattern char.
2. Else if `p[j-1] == '*'`, look at the character before it, `p[j-2]`:
   - Zero copies: `dp[i][j] = dp[i][j-2]`.
   - One or more copies: if `p[j-2] == '.'` or `p[j-2] == s[i-1]`, then `dp[i][j] = dp[i-1][j]`. We consume one text char but keep the same pattern token.
   - Combine them with OR.
3. Else: `dp[i][j] = false`.

Why it works: each cell only depends on smaller prefixes. The `*` case explicitly separates "use zero" from "use one more and stay on the same token".

Dry run on s = "aa", p = "a*" (rows are s prefixes, columns p prefixes):

|       | "" | a  | a* |
|-------|----|----|----|
| ""    | T  | F  | T  |
| a     | F  | T  | T  |
| aa    | F  | F  | T  |

The answer `dp[2][2]` is true.

Pseudo-code:

```text
dp[0][0] = true
for j in 1..n:
  if p[j-1] == '*' and dp[0][j-2]: dp[0][j] = true
for i in 1..m:
  for j in 1..n:
    if p[j-1] == '.' or p[j-1] == s[i-1]: dp[i][j] = dp[i-1][j-1]
    elif p[j-1] == '*':
      zero = dp[i][j-2]
      more = (p[j-2] == '.' or p[j-2] == s[i-1]) and dp[i-1][j]
      dp[i][j] = zero or more
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

bool isMatch(const string& s, const string& p) {
    int m = (int)s.size(), n = (int)p.size();
    vector<vector<bool>> dp(m + 1, vector<bool>(n + 1, false));
    dp[0][0] = true;

    for (int j = 2; j <= n; ++j) {
        if (p[j - 1] == '*' && dp[0][j - 2]) {
            dp[0][j] = true;
        }
    }

    for (int i = 1; i <= m; ++i) {
        for (int j = 1; j <= n; ++j) {
            if (p[j - 1] == '.' || p[j - 1] == s[i - 1]) {
                dp[i][j] = dp[i - 1][j - 1];
            } else if (p[j - 1] == '*') {
                bool zero = dp[i][j - 2]; // use starred token zero times
                bool more = (p[j - 2] == '.' || p[j - 2] == s[i - 1]) && dp[i - 1][j];
                dp[i][j] = zero || more;
            }
        }
    }

    return dp[m][n];
}

int main() {
    cout << boolalpha;
    cout << isMatch("aa", "a*") << "\n";
    cout << isMatch("ab", ".*") << "\n";
    cout << isMatch("mississippi", "mis*is*p*.") << "\n";
    cout << isMatch("", "a*") << "\n";
    cout << isMatch("aab", "c*a*b") << "\n";
    return 0;
}
```

Output:

```text
true
true
false
true
true
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(m * n) | O(m * n) | Every cell of the table is computed once with O(1) work. Space can be reduced to O(n) with rolling rows. |

## 7. Edge Cases & Common Mistakes

- `*` is not a standalone wildcard here. It always repeats the previous token, so `p = "*"` is invalid input.
- A pattern like `a*` can match the empty text. Set the first row correctly using `dp[0][j-2]`.
- Consecutive stars like `a**` are invalid in the standard problem; do not write transitions that assume they are fine.
- Do not treat `.` as matching zero characters. Dot always matches exactly one character.
- Watch the index `j-2` when `j` is 1. The loop for base cases starts at 2; the transition only uses `j-2` when a valid `*` token exists.
- `.*` is very powerful: it can match any string, including empty, because the dot can repeat.
- If the pattern has no `*`, the answer is simply a position-by-position match with dots.
- Do not confuse this with wildcard matching, where `*` alone matches any sequence and `?` matches one character.

## 8. Pattern Family / Variations

- **Wildcard Matching** - `?` matches one char, `*` matches any sequence - different recurrence: `*` uses `dp[i-1][j] or dp[i][j-1]`.
- **Simple pattern match with dot only** - no star tokens - just check equal length and compare each char, allowing dot to match anything.
- **Glob matching for file paths** - `*` can cross folders, `**` can cross more - usually a greedy or DP scan with special path rules.
- **Support `+` (one or more)** - change the zero-copy base so `x+` requires at least one copy - split it into `x` followed by `x*`.
- **Support `?` (zero or one)** - `x?` is either empty or one `x` - recurrence becomes `dp[i][j-2] or match and dp[i-1][j-2]`.
- **Reverse the problem: generate a matching string** - build a length-k string that matches a pattern - use DP for feasibility, then backtrack or count.
- **Count the number of matching strings of length k** - replace boolean OR with addition to count ways, using memoization.
- **Regex with character classes like `[a-z]`** - a class consumes one char if it is inside the range - add a helper `matchesToken(token, ch)`.
- **Regex with anchors and alternation** - split the pattern on `|`, run the DP for each branch, and combine results.

## 9. Quick Revision Notes

- `dp[i][j]` = does `s[:i]` match `p[:j]`.
- Match or dot: copy the diagonal.
- Star: `dp[i][j-2]` (zero copies) OR `(p[j-2] matches s[i-1]) and dp[i-1][j]` (one more).
- First row: a `*` token can vanish, so `dp[0][j] = dp[0][j-2]` when `p[j-1] == '*'`.
- Answer at `dp[len(s)][len(p)]`.
- Remember: star looks two columns back, not one.

## 10. Interview Tips

- State clearly that `*` is tied to the previous character. This is the biggest source of confusion.
- Write the four cases on the board: match, dot, star-zero, star-more.
- Trace `s = "aa"`, `p = "a*"` by hand to prove the base cases.
- Time budget: about 15 minutes. Code the table first, then mention the O(n) rolling-row space option.
