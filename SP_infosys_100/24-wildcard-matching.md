# 24. Wildcard Matching

**Difficulty:** Hard | **Pattern:** 2D String DP (table-based remembering) | **One-line idea:** Use a table to check if first parts of text and pattern match, where `?` matches one char and `*` matches any sequence.

## 1. Problem (simple words)

You are given a text string `s` and a pattern string `p`. You need to check if the **whole** text matches the **whole** pattern.

The pattern has two special characters:

- `?` matches exactly one character (any character).
- `*` matches any sequence of characters, including empty sequence.

**Real-life example:** Think of searching files. `?` is like one unknown letter in a name. `*` is like "anything can be here", even nothing.

**What we need to return:** `true` if the whole string matches, otherwise `false`.

**Input/constraints in plain words:**
- `s` is the text string.
- `p` is the pattern string.
- `s` and `p` can be empty.
- Pattern can contain letters, `?`, and `*`.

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

Try to match character by character. When you see `*`, try making it match empty, one char, two chars, and so on. This creates many branches and repeats work. It becomes very slow.

## 4. Optimal Approach (step by step)

### The simple idea

Use a table `dp[i][j]`. It means: "Do the first `i` characters of `s` match the first `j` characters of `p`?" We fill it using smaller answers. DP means remembering small answers in a table.

### Real-life analogy

Imagine matching a name with a template card. `?` means exactly one unknown letter. `*` is a stretchy blank that can cover nothing or many letters. You check step by step and remember what already matched.

### Step-by-step procedure

1. **Make a table.** Create `(m+1) x (n+1)` table filled with false, where `m=len(s), n=len(p)`.
2. **Empty matches empty.** Set `dp[0][0] = true`.
3. **Fill first row.** Empty text can match a pattern made of only stars. If `p[j-1] == '*'`, set `dp[0][j] = dp[0][j-1]`.
4. **Fill other cells.** For each `s[i-1]` and `p[j-1]`, use the matching rule.
5. **If pattern char is `*`:** it can match nothing (`dp[i][j-1]`) or eat one more text char (`dp[i-1][j]`). So `dp[i][j] = dp[i-1][j] or dp[i][j-1]`.
6. **If pattern char is `?` or same letter:** copy diagonal `dp[i-1][j-1]`.
7. **Otherwise false.** Return `dp[m][n]`.

### Small example: see data change

Example 3: `s = "adceb"`, `p = "*a*b"` (short view).

| Step | Cell | Comparing | Value | What happened |
|------|------|-----------|-------|---------------|
| 1 | `dp[0][0]` | empty vs empty | true | Base case |
| 2 | `dp[0][1]` | empty vs `*` | true | `*` can match empty |
| 3 | `dp[1][1]` | `a` vs `*` | true | `*` can match "a" |
| 4 | `dp[1][2]` | `a` vs `*a` | true | `*` empty, then `a==a` |
| 5 | `dp[5][4]` | `adceb` vs `*a*b` | true | Whole string matches whole pattern |

Small table:

|   | "" | * | a | * | b |
|---|----|---|---|---|---|
| "" | T | T | F | F | F |
| a | F | T | T | T | F |
| adceb | F | T | F | T | T |

(The middle rows are skipped in display, but DP fills them all.)

### Pseudo-code

```text
dp[0][0] = true
for j from 1 to n:
    if p[j-1] == '*': dp[0][j] = dp[0][j-1]

for i from 1 to m:
    for j from 1 to n:
        if p[j-1] == '*':
            dp[i][j] = dp[i-1][j] or dp[i][j-1]   # eat char or match empty
        else if p[j-1] == '?' or p[j-1] == s[i-1]:
            dp[i][j] = dp[i-1][j-1]
        else:
            dp[i][j] = false

return dp[m][n]
```

### Why this is easy to remember

- **`?` is simple:** matches exactly one char, like a normal match.
- **`*` has two choices:** match empty (left), or eat one char and stay on `*` (up).
- **`*` is standalone:** unlike regex, it does not depend on previous char.
- **First row matters:** only leading stars can match empty text.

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

| Time | Space | Why in plain words |
|------|-------|--------------------|
| O(m * n) | O(m * n) | We fill every cell once. Each cell checks only a few simple conditions. |

## 7. Edge Cases & Common Mistakes

- **Empty text and `*`:** `""` matches `"*"`, `"**"`, but not `"?"`.
- **Consecutive stars:** `**` works like one `*`.
- **Confusing with regex:** regex `*` repeats previous char; wildcard `*` matches any sequence by itself.
- **Whole match required:** do not return true if only part of string matches.
- **First row setup:** forgetting it breaks patterns starting with `*`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Regular Expression Matching** - `*` repeats previous char, `.` matches one char. Different star rule.
- **Only `?`, no `*`** - lengths must match; compare char by char.
- **Only `*`, no `?`** - same DP, just remove `?` branch.
- **File glob/path matching** - may have special rules for `/` or `**`.
- **Pattern matching with character classes** - like `[a-z]`; extend the match check.
- **Count matching strings** - count ways instead of true/false (different problem setup).

## 9. Quick Revision Notes

- `dp[i][j]` = first `i` of `s` matches first `j` of `p`.
- `*`: up or left (`dp[i-1][j] or dp[i][j-1]`).
- `?` or same letter: diagonal.
- First row: stars can match empty.
- Answer is `dp[m][n]`.

## 10. Interview Tips

- First explain difference between wildcard `*` and regex `*`.
- Explain star choices: "match nothing" or "eat one char and keep star".
- Draw a tiny table for `adceb` vs `*a*b`.
- Test empty string, all stars, and a mismatch case.
