# 22. Edit Distance

**Difficulty:** Hard | **Pattern:** 2D String DP | **One-line idea:** dp[i][j] is the minimum insert/delete/replace operations to turn the first i chars of word1 into the first j chars of word2.

## 1. Problem (simple words)

You are given two strings, word1 and word2. You may do three operations on word1:

- Insert one character.
- Delete one character.
- Replace one character with any other character.

Find the minimum number of operations needed to change word1 into word2.

- Input: two strings word1 and word2.
- Output: one integer, the minimum operation count.
- Constraints: lengths up to about 500 (some versions up to 10^3). Only lowercase English letters.

This is also called Levenshtein distance. It is the classic example of a 2D string DP table.

## 2. Sample Input / Output

Example 1:

```text
Input: word1 = "horse", word2 = "ros"
Output: 3
Explanation: horse -> rorse (replace h) -> rose (delete r) -> ros (delete e).
```

Example 2:

```text
Input: word1 = "intention", word2 = "execution"
Output: 5
Explanation: intention -> inention (delete t) -> enention (replace i with e)
-> exention (replace n with x) -> exection (replace n with c) -> execution (insert u).
```

Example 3 (empty string):

```text
Input: word1 = "", word2 = "abc"
Output: 3
Explanation: insert a, b, c. Three inserts are needed.
```

## 3. Brute Force Idea

Try every possible operation at every position using recursion. Each step branches into insert, delete, and replace, so the number of paths grows exponentially. Time is roughly O(3^(m+n)), which is far too slow. The same subproblem (i, j) is solved again and again, so memoization or a DP table is needed.

## 4. Optimal Approach (step by step)

Pattern: build a 2D table where rows are prefixes of word1 and columns are prefixes of word2.

Let `dp[i][j]` = minimum operations to convert `word1[0:i]` into `word2[0:j]`.

Base cases:

- `dp[i][0] = i`: delete all i characters of word1.
- `dp[0][j] = j`: insert all j characters of word2.

Transition for `i >= 1`, `j >= 1`:

- If `word1[i-1] == word2[j-1]`: the last characters already match, so `dp[i][j] = dp[i-1][j-1]`.
- Else take 1 plus the best of:
  - `dp[i-1][j]` + delete `word1[i-1]`
  - `dp[i][j-1]` + insert `word2[j-1]`
  - `dp[i-1][j-1]` + replace `word1[i-1]` with `word2[j-1]`

Important: the table is filled top to bottom, left to right, because each cell uses the cell above, the cell to the left, and the diagonal cell.

Dry run on word1 = "horse", word2 = "ros" (only the needed part shown):

|       | "" | r | o | s |
|-------|----|---|---|---|
| ""    | 0  | 1 | 2 | 3 |
| h     | 1  | 1 | 2 | 3 |
| ho    | 2  | 2 | 1 | 2 |
| hor   | 3  | 2 | 2 | 2 |
| hors  | 4  | 3 | 3 | 2 |
| horse | 5  | 4 | 4 | 3 |

Answer is `dp[5][3] = 3`.

Pseudo-code:

```text
for i in 1..m:
  for j in 1..n:
    if w1[i-1] == w2[j-1]: dp[i][j] = dp[i-1][j-1]
    else: dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int minDistance(const string& word1, const string& word2) {
    int m = (int)word1.size(), n = (int)word2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));

    for (int i = 0; i <= m; ++i) dp[i][0] = i;
    for (int j = 0; j <= n; ++j) dp[0][j] = j;

    for (int i = 1; i <= m; ++i) {
        for (int j = 1; j <= n; ++j) {
            if (word1[i - 1] == word2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1];
            } else {
                dp[i][j] = 1 + min({dp[i - 1][j],      // delete from word1
                                    dp[i][j - 1],      // insert into word1
                                    dp[i - 1][j - 1]}); // replace
            }
        }
    }
    return dp[m][n];
}

int main() {
    cout << minDistance("horse", "ros") << "\n";
    cout << minDistance("intention", "execution") << "\n";
    cout << minDistance("", "abc") << "\n";
    cout << minDistance("abc", "abc") << "\n";
    return 0;
}
```

Output:

```text
3
5
3
0
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(m * n) | O(m * n) | Every cell of an (m+1) by (n+1) table is filled once. Space can be cut to O(n) by keeping only two rows. |

## 7. Edge Cases & Common Mistakes

- Empty strings: both empty gives 0; one empty gives the length of the other.
- Identical strings: answer must be 0. The match branch handles it.
- Do not forget the base row and base column. Without them the table is wrong.
- The replace cost is 1, not the difference of characters.
- If costs differ (custom insert/delete/replace costs), put those costs in the transition instead of 1.
- Do not confuse this with "one edit distance", where you only check a single possible edit.
- Watch out for using the current row when you need the previous row in the space-optimized version. Keep a `prevDiag` variable for the diagonal.

## 8. Pattern Family / Variations

- **Delete Operation for Two Strings** - only deletion is allowed on both strings - answer is `m + n - 2 * LCS(m, n)`. Compute LCS with the same table.
- **Minimum ASCII Delete Sum** - deleting a character costs its ASCII value - DP cell uses character value as the cost instead of 1.
- **Longest Common Subsequence** - no edit cost, just find the longest shared order - same table, match gives `dp[i-1][j-1] + 1`, else max of left and top.
- **Shortest Common Supersequence** - build a string that contains both as subsequences - length is `m + n - LCS`, then reconstruct by walking the table.
- **One Edit Distance** - decide if the distance is exactly 1 - scan once and skip at most one mismatch; O(m+n) time.
- **Edit distance with only insert and delete (no replace)** - replace costs two operations - answer becomes `m + n - 2 * LCS`.
- **Damerau-Levenshtein distance** - transposition of two adjacent characters is allowed as one operation - add a fourth case checking `word1[i-1]==word2[j-2] and word1[i-2]==word2[j-1]`.
- **Weighted edit distance** - insert, delete, replace have different costs - same recurrence with the given weights.
- **Reverse the problem: check distance <= k** - only a narrow band around the diagonal matters - use banded DP of width 2k+1 for O(k * min(m, n)) time.

## 9. Quick Revision Notes

- `dp[i][j]` = answer for prefixes of length i and j.
- Match: copy the diagonal. Mismatch: 1 + min(up, left, diagonal).
- Base row and base column equal the index.
- Inserts move left, deletes move up, replaces move diagonal.
- Answer sits at `dp[m][n]`.
- Space can be reduced to two rows or one row plus a saved diagonal.

## 10. Interview Tips

- Say the three operations and map each one to a direction in the table. This shows you understand the recurrence, not just memorized code.
- Draw the small table on paper for "horse"/"ros". Interviewers like seeing the base cases.
- Mention the O(n) space optimization after writing the clear O(mn) version.
- Time budget: about 10 minutes to explain and code, then test empty strings and equal strings.
