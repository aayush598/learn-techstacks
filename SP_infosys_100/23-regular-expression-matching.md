# 23. Regular Expression Matching

**Difficulty:** Hard | **Pattern:** 2D String DP (table-based remembering) | **One-line idea:** Use a table to check if first parts of text and pattern match, with special rules for `.` and `*`.

## 1. Problem (simple words)

You are given a text string `s` and a pattern `p`. You need to check if the **whole** text matches the **whole** pattern.

The pattern has two special characters:

- `.` (dot) matches any single character.
- `*` means "zero or more of the character just before it". For example, `a*` can be "", "a", "aa", and so on.

**Real-life example:** Think of a simple search pattern. `.` is like a blank card that can stand for any one letter. `a*` is like saying "you may have no `a`, or many `a`s".

**What we need to return:** `true` if the whole string matches, otherwise `false`.

**Input/constraints in plain words:**
- `s` is the text string.
- `p` is the pattern string.
- `s` and `p` can be empty.
- `*` always comes after a character or a dot in valid input.

## 2. Sample Input / Output

Example 1:

```text
Input: s = "aa", p = "a*"
Output: true
Explanation: "a*" can become "aa" (two copies of a).
```

Example 2:

```text
Input: s = "ab", p = ".*"
Output: true
Explanation: "." can match "a", and "*" can repeat it, so ".*" can match "ab".
```

Example 3:

```text
Input: s = "mississippi", p = "mis*is*p*."
Output: false
Explanation: The pattern cannot match the whole text.
```

Example 4 (empty text):

```text
Input: s = "", p = "a*"
Output: true
Explanation: "a*" can match zero copies, so it matches empty string.
```

## 3. Brute Force Idea

Try to match character by character. When you see `x*`, you can try using it zero times, one time, two times, and so on. This creates many branches and repeats the same checks. It becomes very slow for bigger inputs.

## 4. Optimal Approach (step by step)

### The simple idea

Use a table `dp[i][j]`. It means: "Do the first `i` characters of `s` match the first `j` characters of `p`?" We fill this table using smaller answers we already know. DP means remembering small answers in a table.

### Real-life analogy

Imagine checking tickets at a gate with a flexible rule card. You check the text step by step. When the rule card says "repeat previous letter", you can either skip that rule or use it one more time if the current letter fits.

### Step-by-step procedure

1. **Make a table.** Create `(m+1) x (n+1)` table filled with false, where `m=len(s), n=len(p)`.
2. **Empty matches empty.** Set `dp[0][0] = true`.
3. **Fill first row.** Empty text can match patterns like `a*`, `a*b*`, etc. If `p[j-1] == '*'`, set `dp[0][j] = dp[0][j-2]` (use `x*` as zero times).
4. **Fill the table.** For each text char `s[i-1]` and pattern char `p[j-1]`, apply rules.
5. **Normal char or dot:** if they match (`p[j-1]=='.'` or same letter), copy diagonal: `dp[i][j] = dp[i-1][j-1]`.
6. **Star `*`:** look at char before star, `p[j-2]`. Option A: use `x*` zero times -> `dp[i][j-2]`. Option B: if `p[j-2]` matches `s[i-1]`, use one more char -> `dp[i-1][j]`. `dp[i][j]` is true if either option is true.
7. **Answer is bottom-right.** Return `dp[m][n]`.

### Small example: see data change

Example 1: `s = "aa"`, `p = "a*"`.

| Step | Cell | Comparing | Value | What happened |
|------|------|-----------|-------|---------------|
| 1 | `dp[0][0]` | empty vs empty | true | Empty matches empty |
| 2 | `dp[0][2]` | empty vs `a*` | true | `a*` can become empty |
| 3 | `dp[1][1]` | `a` vs `a` | true | Same letter, diagonal was true |
| 4 | `dp[1][2]` | `a` vs `a*` | true | `a*` can be "a" (one copy) |
| 5 | `dp[2][2]` | `aa` vs `a*` | true | `a*` can take one more `a` |

Table:

|   | "" | a | a* |
|---|----|---|----|
| "" | T | F | T |
| a  | F | T | T |
| aa | F | F | T |

### Pseudo-code

```text
dp[0][0] = true
for j from 2 to n:
    if p[j-1] == '*': dp[0][j] = dp[0][j-2]

for i from 1 to m:
    for j from 1 to n:
        if p[j-1] == '.' or p[j-1] == s[i-1]:
            dp[i][j] = dp[i-1][j-1]
        else if p[j-1] == '*':
            zero = dp[i][j-2]                 # use x* zero times
            more = (p[j-2] == '.' or p[j-2] == s[i-1]) and dp[i-1][j]
            dp[i][j] = zero or more

return dp[m][n]
```

### Why this is easy to remember

- **Dot is easy:** it matches any one character.
- **Star has two choices:** zero times, or one more time if it fits.
- **Zero times looks left by 2:** `dp[i][j-2]`.
- **One more time looks up:** `dp[i-1][j]`, but only if current char matches the char before `*`.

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

| Time | Space | Why in plain words |
|------|-------|--------------------|
| O(m * n) | O(m * n) | We fill every cell in the table once, and each cell takes a small fixed amount of work. |

## 7. Edge Cases & Common Mistakes

- **`*` is not alone.** It always works with the character before it.
- **Empty text cases:** `""` matches `a*` or `a*b*`, but not `a`.
- **First row is important:** handle patterns that can become empty.
- **Confusing with wildcard matching:** here `*` repeats previous char; in wildcard problem `*` matches any sequence by itself.
- **Index `j-2`:** when using `*` as zero times, go two pattern chars back.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Wildcard Matching** - `?` matches one char, `*` matches any sequence. Different rule: `*` is standalone.
- **Regex with `+` (one or more)** - similar to `*`, but zero times is not allowed.
- **Regex with `?` (zero or one)** - choose zero or one occurrence of previous char.
- **Simple pattern match with dot only** - no star, just compare char by char.
- **File glob matching** - like wildcard matching with path rules.
- **String matching automata** - advanced method for complex patterns.

## 9. Quick Revision Notes

- `dp[i][j]` = first `i` of `s` matches first `j` of `p`.
- Dot or same char: take diagonal.
- Star: zero times (`j-2`) OR one more time (`i-1`) if previous char matches.
- First row handles patterns that can become empty.
- Answer is `dp[m][n]`.

## 10. Interview Tips

- Clearly say: "`*` belongs to the previous character."
- Draw the small `aa` vs `a*` table.
- Explain the two star choices: skip it, or use it again.
- Test empty string, `.*`, and a failing case.
