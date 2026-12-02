# 36. Interleaving String

**Difficulty:** Medium | **Pattern:** Dynamic Programming (2D grid) | **One-line idea:** Check whether `s3` can be formed by mixing `s1` and `s2` while keeping each string's order.

## 1. Problem (simple words)

You get three strings: `s1`, `s2`, and `s3`. You want to build `s3` by mixing characters from `s1` and `s2`. You can take the next character from either string, but you cannot change the order inside `s1` or inside `s2`.

**Real-life example:** Imagine two stacks of cards, each in a fixed order. You make one new pile by always taking the top card from either stack. Can you create the exact target pile `s3`?

**What we need to return:** `true` if `s3` can be formed this way, otherwise `false`.

**Input/constraints in plain words:**
- Three strings: `s1`, `s2`, `s3`.
- Characters from `s1` must stay in `s1` order.
- Characters from `s2` must stay in `s2` order.
- Total length must match: `len(s1) + len(s2) == len(s3)`.

## 2. Sample Input / Output

Example 1
```
Input: s1 = "aabcc", s2 = "dbbca", s3 = "aadbbcbcac"
Output: true
Explanation: You can interleave s1 and s2 to form s3.
```

Example 2
```
Input: s1 = "aabcc", s2 = "dbbca", s3 = "aadbbbaccc"
Output: false
Explanation: The letters exist, but no valid interleaving order can form s3.
```

Example 3
```
Input: s1 = "", s2 = "", s3 = ""
Output: true
Explanation: Empty strings make an empty string.
```

## 3. Brute Force Idea

At every step, try taking the next character from `s1` or from `s2` if it matches `s3`. This creates many branches and repeats the same situations. It becomes too slow for long strings.

## 4. Optimal Approach (step by step)

### The simple idea

We use a table to remember possible states. Let `dp[i][j]` mean: "Can the first `i` characters of `s1` and first `j` characters of `s2` form the first `i+j` characters of `s3`?" We can also save memory by keeping only one row.

### Real-life analogy

Think of two queues at a ticket counter. You build one final line by picking the next person from queue 1 or queue 2. At any point, the question is: "Using i people from queue 1 and j from queue 2, could I have formed this much of the final line?"

### Step-by-step procedure

1. **Check total length first.** If `len(s1)+len(s2) != len(s3)`, return `false`.
   - Why: you cannot form a different length string.
2. **Create a DP row.** `dp[j]` means first `i` chars of `s1` and first `j` chars of `s2` can form `s3` prefix.
   - Set `dp[0] = true` for empty + empty.
3. **Fill first row (i = 0).** Use only `s2`: `dp[j] = dp[j-1] && s2[j-1] == s3[j-1]`.
   - Why: no chars from `s1` yet.
4. **Fill next rows for each `i`.** 
   - Start column: `dp[0] = dp[0] && s1[i-1] == s3[i-1]`.
   - For each `j`, `dp[j]` is true if we can take from `s1` or from `s2`:
     - take `s1` when `dp[j]` was true for `i-1,j` and `s1[i-1] == s3[i+j-1]`
     - take `s2` when `dp[j-1]` is true for `i,j-1` and `s2[j-1] == s3[i+j-1]`
5. **Return `dp[m]`.** It tells whether full `s1` and `s2` form full `s3`.

### Small example: see data change

Example: `s1="ab"`, `s2="cd"`, `s3="acbd"` (a small true case).

| Step | i (from s1) | j (from s2) | s3 prefix made | `dp` row for j=0..2 | What happened |
|------|-------------|-------------|----------------|---------------------|---------------|
| Start | 0 | - | "" | `[T, F, F]` | Empty matches empty. |
| Row 0 | 0 | 1 | "c"? no, s3 starts "a" | `[T, F, F]` | Cannot form "a" using only `s2`. |
| Row 1 | 1 | 0 | "a" | `[T, F, F]` | "a" matches `s1[0]`. |
| Row 1 | 1 | 1 | "ac" | `[T, T, F]` | Take `c` from `s2` after "a". |
| Row 1 | 1 | 2 | "acd"? no | `[T, T, F]` | "acd" does not match "acb". |
| Row 2 | 2 | 0 | "ab"? no | `[F, T, F]` | "ab" does not match "ac". |
| Row 2 | 2 | 1 | "acb" | `[F, T, F]` | Can take `b` from `s1` to make "acb". |
| Row 2 | 2 | 2 | "acbd" | `[F, T, T]` | Take `d` from `s2`, full match. |

Answer is `true` because `dp[2]` is `T`.

### Pseudo-code

```text
if len(s1)+len(s2) != len(s3): return false

dp[0..len(s2)] = false
dp[0] = true
for j from 1 to len(s2):
    dp[j] = dp[j-1] and s2[j-1] == s3[j-1]

for i from 1 to len(s1):
    dp[0] = dp[0] and s1[i-1] == s3[i-1]
    for j from 1 to len(s2):
        take1 = dp[j] and s1[i-1] == s3[i+j-1]
        take2 = dp[j-1] and s2[j-1] == s3[i+j-1]
        dp[j] = take1 or take2

return dp[len(s2)]
```

### Why this is easy to remember

- **Length check first.** Quick reject.
- **State is (i,j).** How much used from each string.
- **Two choices:** next char comes from `s1` or `s2`.
- **OR means either way works.**
- **One row is enough** to save space.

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

| Time | Space | Reason in plain words |
|------|-------|------------------------|
| O(n * m) | O(m) | We check every pair `(i,j)` once. We keep one row of length `m+1`. |

## 7. Edge Cases & Common Mistakes

- Always check `n + m == len(s3)` first.
- Two empty strings and empty target -> `true`.
- One empty string means the other must equal `s3` exactly.
- Same letters but wrong order should return `false`.
- When using 1D DP, `dp[j-1]` must be the current row value, so loop `j` upward.
- Do not access `s3[i+j-1]` before the length check.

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
- `dp[i][j]` = prefix of `s1` + prefix of `s2` can make prefix of `s3`.
- Take from `s1` or `s2` if char matches and previous state is true.
- OR the two options.
- 1D DP uses `O(m)` space.

## 10. Interview Tips

- Say the length check first; it is a quick win.
- Draw a small grid to show `take from s1` and `take from s2`.
- Explain why character counts are not enough; order matters.
- Test empty strings and a false case with same letters.
