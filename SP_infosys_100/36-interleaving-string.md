# 36. Interleaving String

**Difficulty:** Medium | **Pattern:** Dynamic Programming (2D grid) | **One-line idea:** Can `s3` be formed by mixing `s1` and `s2` while keeping each string's order?

## 1. Problem (simple words)

You get three strings `s1`, `s2`, `s3`. We want to build `s3` by merging `s1` and `s2`.
In the merge, the characters of `s1` stay in their original order, and the characters
of `s2` stay in their original order. We take each next character from either `s1` or
`s2`. Return `true` if `s3` can be built this way, else `false`.

Input: three strings. Output: a boolean.
Constraints: lengths up to about 1000. First check `len(s1)+len(s2)==len(s3)`.

## 2. Sample Input / Output

Example 1
```
Input: s1 = "aabcc", s2 = "dbbca", s3 = "aadbbcbcac"
Output: true
Explanation: Take a,a from s1, then d,b,b,c from s2, then b,c,a,c from s1.
```

Example 2
```
Input: s1 = "aabcc", s2 = "dbbca", s3 = "aadbbbaccc"
Output: false
Explanation: The counts match, but no valid order of taking characters can form s3.
```

Example 3
```
Input: s1 = "", s2 = "", s3 = ""
Output: true
Explanation: Empty merge of two empty strings is valid.
```

## 3. Brute Force Idea

At each step try taking the next char from `s1` or from `s2`, and recurse.
This branches two ways per step, about `O(2^(n+m))`. Many states repeat, so we memoize.

## 4. Optimal Approach (step by step)

Pattern: **2D grid DP**. Let `dp[i][j]` be true if the first `i` chars of `s1` and the
first `j` chars of `s2` can form the first `i+j` chars of `s3`.

State table:

| State | Meaning |
|-------|---------|
| `i` | chars used from `s1` |
| `j` | chars used from `s2` |
| `dp[i][j]` | can we make `s3[:i+j]` |

Transition:
- Take from `s1` if `dp[i-1][j]` is true and `s1[i-1] == s3[i+j-1]`.
- Take from `s2` if `dp[i][j-1]` is true and `s2[j-1] == s3[i+j-1]`.
- `dp[i][j]` is true if either option works.

Base: `dp[0][0] = true`. First row and first column are filled using only one string.

We can keep one row of size `m+1` and update `dp[j]` using:
`dp[j] = (dp[j] and s1[i-1]==s3[i+j-1]) or (dp[j-1] and s2[j-1]==s3[i+j-1])`.

Dry run on sample 1:
- Row 0: match `s2` prefix to `s3` -> works while chars agree.
- Each next row tries to add one more `s1` char or one more `s2` char.
- The final cell `dp[n][m]` becomes true, so answer is true.

Pseudo-code:
```
dp[0][0] = true
for i in 0..n:
  for j in 0..m:
    if i>0 and dp[i-1][j] and s1[i-1]==s3[i+j-1]: dp[i][j]=true
    if j>0 and dp[i][j-1] and s2[j-1]==s3[i+j-1]: dp[i][j]=true
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

bool isInterleave(const string& s1, const string& s2, const string& s3) {
    int n = (int)s1.size(), m = (int)s2.size();
    if (n + m != (int)s3.size()) return false;

    vector<char> dp(m + 1, false);
    dp[0] = true;
    for (int j = 1; j <= m; ++j) {
        dp[j] = dp[j - 1] && (s2[j - 1] == s3[j - 1]);
    }

    for (int i = 1; i <= n; ++i) {
        dp[0] = dp[0] && (s1[i - 1] == s3[i - 1]);
        for (int j = 1; j <= m; ++j) {
            bool take1 = dp[j] && (s1[i - 1] == s3[i + j - 1]);
            bool take2 = dp[j - 1] && (s2[j - 1] == s3[i + j - 1]);
            dp[j] = take1 || take2;
        }
    }

    return dp[m];
}

int main() {
    cout << boolalpha;
    cout << isInterleave("aabcc", "dbbca", "aadbbcbcac") << "\n";
    cout << isInterleave("aabcc", "dbbca", "aadbbbaccc") << "\n";
    cout << isInterleave("", "", "") << "\n";
    return 0;
}
```

Output:
```
true
false
true
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n * m) | O(m) | Fill `n*m` cells; keep one row of size `m+1`. |

## 7. Edge Cases & Common Mistakes

- Always check `n + m == len(s3)` first; otherwise answer is false.
- Two empty strings and empty target -> true.
- One empty string means the other must equal `s3` exactly.
- Character counts alone are not enough; order also matters.
- `dp[j-1]` must be from the current row, so iterate `j` upward here.
- Do not index `s3[i+j-1]` before the length check.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Interleaving of Three Strings** - add a third source and use 3D DP.
- **Longest Common Subsequence** - same grid, take `max` of two choices.
- **Edit Distance** - same grid, cost of insert/delete/replace.
- **Wildcard Matching** - grid over pattern and text with `*`.
- **Regular Expression Matching** - grid with `.` and `*` transitions.
- **Reverse problem: split `s3` into two subsequences** - same DP; assign each char to `s1` or `s2`.
- **Count Interleavings** - replace boolean OR with addition of counts.
- **Shortest Common Supersequence** - the reverse direction: merge to shortest result.
- **Valid Shuffle of Two Strings** - another name for the same check.
- **Interleaving with duplicate characters** - same DP still handles duplicates correctly.

## 9. Quick Revision Notes

- First check total length.
- `dp[i][j]` = first `i` of `s1` plus first `j` of `s2` can make prefix of `s3`.
- Take from `s1` if it matches `s3[i+j-1]` and previous state is true.
- Take from `s2` the same way; OR the two options.
- One row is enough; update `j` upward.

## 10. Interview Tips

- Say the length check aloud; it is the fastest rejection.
- Draw the grid and mark which side each move came from.
- Explain why counting characters is not sufficient (order matters).
- Time budget: 4 minutes for state, 8 minutes for code, 3 minutes for tests.
