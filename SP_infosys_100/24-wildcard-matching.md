# 24. Wildcard Matching

**Difficulty:** Hard | **Pattern:** 2D String DP | **One-line idea:** dp[i][j] says whether the first i chars of s match the first j chars of p, where "?" eats one char and "*" eats any run of chars.

## 1. Problem (simple words)

You are given a text string `s` and a pattern string `p`. Match the whole text against the whole pattern.

The pattern has two special characters:

- `?` matches exactly one character (any character).
- `*` matches any sequence of characters, including an empty sequence.

The match must cover the entire string and the entire pattern. Input: two strings s and p. Output: true or false. Constraints: lengths up to about 2000; only lowercase English letters and the two special characters.

## 2. Sample Input / Output

Example 1:

```text
Input: s = "aa", p = "*"
Output: true
Explanation: "*" can match the whole text "aa".
```

Example 2:

```text
Input: s = "cb", p = "?a"
Output: false
Explanation: "?" matches "c", but then "a" must match "b", which fails.
```

Example 3:

```text
Input: s = "adceb", p = "*a*b"
Output: true
Explanation: The first "*" matches "adc", then "a", then "*" matches "e", then "b".
```

Example 4:

```text
Input: s = "acdcb", p = "a*c?b"
Output: false
Explanation: After matching the middle, the last "?b" cannot cover "cb" correctly.
```

## 3. Brute Force Idea

Use recursion over the text index and pattern index. When the pattern has `*`, try every possible length of the text it can consume. This branches into many paths and takes exponential time, around O(m * 2^n) or worse. Because many (i, j) states repeat, a DP table or memoization makes it polynomial.

## 4. Optimal Approach (step by step)

Pattern: 2D string DP. This looks like edit distance, but here we only ask yes/no, and `*` is a standalone wildcard.

Let `dp[i][j]` = true if `s[0:i]` matches `p[0:j]`.

Base cases:

- `dp[0][0] = true`: empty text matches empty pattern.
- `dp[0][j] = dp[0][j-1]` when `p[j-1] == '*'`. A star can match an empty sequence, so it can vanish.
- `dp[i][0] = false` for i > 0: a non-empty text cannot match an empty pattern.

Transition for `i >= 1`, `j >= 1`:

1. If `p[j-1] == '*'`:
   - Use the star to match nothing: `dp[i][j-1]`.
   - Use the star to eat one more text character: `dp[i-1][j]`.
   - `dp[i][j] = dp[i-1][j] or dp[i][j-1]`.
2. Else if `p[j-1] == '?'` or `p[j-1] == s[i-1]`:
   - `dp[i][j] = dp[i-1][j-1]`.
3. Else:
   - `dp[i][j] = false`.

Key difference from regular expression matching: `*` here is not attached to the previous character. It stands alone and can match any run. In regex matching, `x*` means repeat `x`, and the recurrence looks at `dp[i][j-2]`.

Dry run on s = "adceb", p = "*a*b" (small table):

|        | "" | * | *a | *a* | *a*b |
|--------|----|---|----|-----|------|
| ""     | T  | T | F  | T   | F    |
| a      | F  | T | T  | T   | F    |
| ad     | F  | T | F  | T   | F    |
| adc    | F  | T | F  | T   | F    |
| adce   | F  | T | F  | T   | F    |
| adceb  | F  | T | F  | T   | T    |

The answer `dp[5][4]` is true.

Pseudo-code:

```text
dp[0][0] = true
for j in 1..n:
  if p[j-1] == '*': dp[0][j] = dp[0][j-1]
for i in 1..m:
  for j in 1..n:
    if p[j-1] == '*': dp[i][j] = dp[i-1][j] or dp[i][j-1]
    elif p[j-1] == '?' or p[j-1] == s[i-1]: dp[i][j] = dp[i-1][j-1]
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

bool isMatch(const string& s, const string& p) {
    int m = (int)s.size(), n = (int)p.size();
    vector<vector<bool>> dp(m + 1, vector<bool>(n + 1, false));
    dp[0][0] = true;

    for (int j = 1; j <= n; ++j) {
        if (p[j - 1] == '*') dp[0][j] = dp[0][j - 1];
    }

    for (int i = 1; i <= m; ++i) {
        for (int j = 1; j <= n; ++j) {
            if (p[j - 1] == '*') {
                dp[i][j] = dp[i - 1][j] || dp[i][j - 1]; // eat one char or match nothing
            } else if (p[j - 1] == '?' || p[j - 1] == s[i - 1]) {
                dp[i][j] = dp[i - 1][j - 1];
            }
        }
    }

    return dp[m][n];
}

int main() {
    cout << boolalpha;
    cout << isMatch("aa", "*") << "\n";
    cout << isMatch("cb", "?a") << "\n";
    cout << isMatch("adceb", "*a*b") << "\n";
    cout << isMatch("acdcb", "a*c?b") << "\n";
    cout << isMatch("", "*") << "\n";
    cout << isMatch("abc", "a?c") << "\n";
    return 0;
}
```

Output:

```text
true
false
true
false
true
true
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(m * n) | O(m * n) | Each cell is filled once with O(1) work. Two rows or one row plus a variable can reduce space to O(n). |

## 7. Edge Cases & Common Mistakes

- `*` must be handled in the first row. Multiple stars at the start all match empty, so `dp[0][j]` stays true.
- Empty text with pattern `"*"` is true, but with pattern `"?"` is false.
- Consecutive stars `**` are allowed. The recurrence handles them naturally.
- Do not attach `*` to the previous character. This is wildcard matching, not regex matching.
- `?` matches exactly one character, never zero.
- A star can match across the end of the text, so the answer can be true even when the text is shorter than the pattern.
- Do not forget that the whole text must be consumed. Do not return early on the first star.
- Greedy two-pointer matching also works but is harder to prove; DP is safer in an exam.

## 8. Pattern Family / Variations

- **Regular Expression Matching** - `*` repeats the previous token, dot matches one char - recurrence uses `dp[i][j-2]` for zero copies.
- **Only `*`, no `?`** - still the same DP; remove the `?` branch. Longest matching prefix versions are also common.
- **Only `?`, no `*`** - lengths must be equal; just compare position by position.
- **Glob matching with `**`** - `**` may cross path separators while `*` may not - add a branch on path separators.
- **String matching where `*` matches exactly k characters** - change the "eat one" transition to a bounded range, or use prefix sums to speed it up.
- **Reverse the problem: shortest matching string** - find the shortest text matched by a pattern - stars can be made empty, so remove redundant stars and replace `?` with a fixed char.
- **Count strings matched by a pattern** - count ways to fill `?` and split lengths among stars - use combinatorics or DP with counting.
- **Wildcard matching with a dictionary** - find dictionary words matching a pattern - run the same DP per word, or build a trie for speed.
- **Validate a pattern** - a pattern with no invalid characters is always valid here; check for unexpected symbols if the problem restricts the alphabet.

## 9. Quick Revision Notes

- `dp[i][j]` = does `s[:i]` match `p[:j]`.
- `*`: `dp[i-1][j] or dp[i][j-1]` (eat one char, or match nothing).
- `?` or equal char: copy the diagonal.
- First row: star can vanish, so `dp[0][j] = dp[0][j-1]`.
- Answer at `dp[len(s)][len(p)]`.
- Regex vs wildcard: regex star sticks to the previous char; wildcard star is free.

## 10. Interview Tips

- Draw the difference between `*` in wildcard and `*` in regex. Interviewers test this directly.
- Explain the two choices for a star: match nothing, or eat one character and stay on the same pattern position.
- Test empty text, only stars, and stars in the middle.
- Time budget: about 12 minutes for the DP, then mention the greedy O(m+n) two-pointer alternative.
