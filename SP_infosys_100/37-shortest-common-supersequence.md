# 37. Shortest Common Supersequence

**Difficulty:** Hard | **Pattern:** DP on LCS + reconstruction | **One-line idea:** The shortest string containing both inputs is `n + m - LCS` long; rebuild it from the LCS table.

## 1. Problem (simple words)

You get two strings `s1` and `s2`. Find the shortest string that has both `s1` and `s2`
as subsequences. A subsequence means we can delete some characters but keep the order.
The answer string itself must contain both, in order, not necessarily continuously.

Input: two strings. Output: one shortest common supersequence (SCS).
Constraints: lengths up to about 1000. Any valid shortest answer is accepted.

## 2. Sample Input / Output

Example 1
```
Input: s1 = "abac", s2 = "cab"
Output: "cabac"
Explanation: Length 5, and it contains "abac" and "cab" in order.
```

Example 2
```
Input: s1 = "abc", s2 = "abc"
Output: "abc"
Explanation: Both are the same, so the shortest supersequence is just "abc".
```

Example 3
```
Input: s1 = "geek", s2 = "eke"
Output: "gekek"
Explanation: Length 5 = 4 + 3 - 2, because LCS "ee" is shared.
```

## 3. Brute Force Idea

Try all possible merged strings and keep the shortest one containing both.
The search space is enormous (like `2^(n+m)`), so this is not usable.
Instead, reuse the **Longest Common Subsequence (LCS)**: shared characters are written once.

## 4. Optimal Approach (step by step)

Key fact: `length(SCS) = len(s1) + len(s2) - len(LCS)`.
Every character not in the LCS appears only in one string and must be added once.
Characters in the LCS are shared and added once instead of twice.

Steps:
1. Build the LCS length table `dp[i][j]` for prefixes of `s1` and `s2`.
2. Walk from `(n, m)` backwards to `(0, 0)`:
   - If `s1[i-1] == s2[j-1]`, this char is common: add it once, move diagonally.
   - Else move in the direction of the larger LCS value, adding that side's char.
3. Add any leftover characters from either string.
4. Reverse the collected characters.

Dry run on sample 1, `s1="abac"`, `s2="cab"`:
- LCS is `"ab"`, length 2, so SCS length = 4 + 3 - 2 = 5.
- Walk adds `c`, `a`, `b`, `a`, `c` from the end.
- Reversed result: `"cabac"`, which has length 5.

Pseudo-code:
```
build LCS dp
i=n, j=m, out=[]
while i>0 and j>0:
    if s1[i-1]==s2[j-1]: out.append(s1[i-1]); i--; j--
    elif dp[i-1][j] >= dp[i][j-1]: out.append(s1[i-1]); i--
    else: out.append(s2[j-1]); j--
append remaining chars
return reverse(out)
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

string shortestCommonSupersequence(const string& s1, const string& s2) {
    int n = (int)s1.size(), m = (int)s2.size();

    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
    for (int i = 1; i <= n; ++i) {
        for (int j = 1; j <= m; ++j) {
            if (s1[i - 1] == s2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            } else {
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }

    int i = n, j = m;
    string out;
    while (i > 0 && j > 0) {
        if (s1[i - 1] == s2[j - 1]) {
            out.push_back(s1[i - 1]);
            --i; --j;
        } else if (dp[i - 1][j] >= dp[i][j - 1]) {
            out.push_back(s1[i - 1]);
            --i;
        } else {
            out.push_back(s2[j - 1]);
            --j;
        }
    }

    while (i > 0) { out.push_back(s1[i - 1]); --i; }
    while (j > 0) { out.push_back(s2[j - 1]); --j; }

    reverse(out.begin(), out.end());
    return out;
}

int main() {
    cout << shortestCommonSupersequence("abac", "cab") << "\n";
    cout << shortestCommonSupersequence("abc", "abc") << "\n";
    cout << shortestCommonSupersequence("geek", "eke") << "\n";
    return 0;
}
```

Output:
```
cabac
abc
gekek
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n * m) | O(n * m) | Build LCS table, then one linear walk; table needed to rebuild the answer. |

## 7. Edge Cases & Common Mistakes

- Both strings empty: answer is empty string.
- One string empty: answer is the other string.
- Identical strings: answer is that string, not doubled.
- Do not forget leftover characters after one string ends.
- Reversing is needed because we build the answer from the end.
- Use `>=` or `>` consistently; both give valid shortest answers.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Longest Common Subsequence** - core subproblem; only lengths needed.
- **Print LCS** - reconstruction uses only diagonal and one direction.
- **SCS length only** - answer is `n + m - LCS`, no rebuild needed; use `O(m)` space.
- **SCS of Three Strings** - use 3D DP for LCS of three, then `sum lengths - 2*LCS3`.
- **Shortest Uncommon Subsequence** - different: shortest string not a subsequence of either.
- **Delete Operation for Two Strings** - minimum deletes = `n + m - 2 * LCS`.
- **Edit Distance** - similar grid; insert/delete costs instead of sharing.
- **Reverse problem: number of distinct SCS** - count different shortest supersequences using DP.
- **SCS when strings share no characters** - answer is just `s1 + s2`.
- **SCS with repeated characters** - same LCS DP works; the walk still gives a shortest answer.

## 9. Quick Revision Notes

- `SCS length = len(s1) + len(s2) - LCS length`.
- Build LCS table first.
- Walk backward: equal chars go once; unequal chars follow the larger side.
- Add leftovers, then reverse.
- The answer shares the LCS; only extra chars are added.

## 10. Interview Tips

- State the length formula first; it shows you understand why the DP works.
- Explain the backward walk clearly: equal means share, unequal means pick a side.
- Mention that any valid shortest answer is accepted, so tie-breaking does not matter.
- Time budget: 5 minutes for idea, 10 minutes for table and rebuild, 3 minutes for edges.
