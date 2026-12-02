# 22. Edit Distance

**Difficulty:** Hard | **Pattern:** 2D String DP (table-based remembering) | **One-line idea:** Build a table where each cell tells the minimum edits to change the first part of word1 into the first part of word2.

## 1. Problem (simple words)

You have two words. You want to change the first word into the second word. You can do three actions, and each action costs 1 step:

- **Insert** a letter.
- **Delete** a letter.
- **Replace** a letter with another letter.

**Real-life example:** You typed "horse" but wanted "ros". You can fix it by changing, deleting, or adding letters, like editing a message before sending.

**What we need to return:** The smallest number of steps needed.

**Input/constraints in plain words:**
- Two strings: `word1` and `word2`.
- They can be empty.
- Length is usually up to 500.
- Letters are lowercase English letters.

## 2. Sample Input / Output

Example 1:

```text
Input: word1 = "horse", word2 = "ros"
Output: 3
Explanation: horse -> rorse (replace h with r) -> rose (delete r) -> ros (delete e).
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
Explanation: Insert a, b, c. Three inserts are needed.
```

## 3. Brute Force Idea

At every position, try insert, delete, and replace. This creates many branches again and again. The same small problem gets solved many times, so it becomes very slow. It grows like an explosion of choices.

## 4. Optimal Approach (step by step)

### The simple idea

Use a table to remember answers for smaller starting parts of the strings. `dp[i][j]` means: minimum steps to change first `i` letters of `word1` into first `j` letters of `word2`. DP means "Dynamic Programming" - a fancy name for "remember small answers in a table".

### Real-life analogy

Think of editing a draft into a final message. You compare the draft up to some point and the final message up to some point. If the last letters already match, no extra edit. If not, you try the cheapest fix: delete, insert, or replace.

### Step-by-step procedure

1. **Make a table.** Create `(m+1) x (n+1)` cells, where `m` and `n` are string lengths. The extra row and column are for empty strings.
2. **Fill the first column.** `dp[i][0] = i` because changing `i` letters into empty needs `i` deletes.
3. **Fill the first row.** `dp[0][j] = j` because changing empty into `j` letters needs `j` inserts.
4. **Fill other cells.** For each pair of letters `word1[i-1]` and `word2[j-1]`, check if they match.
5. **If letters match:** `dp[i][j] = dp[i-1][j-1]`. No new edit needed.
6. **If letters do not match:** take 1 + minimum of delete (`dp[i-1][j]`), insert (`dp[i][j-1]`), replace (`dp[i-1][j-1]`).
7. **Answer is bottom-right cell.** `dp[m][n]` is the final answer.

### Small example: see data change

Example 1: `word1 = "horse"`, `word2 = "ros"`.

| Step | Cell | Comparing | Value | What happened |
|------|------|-----------|-------|---------------|
| 1 | `dp[0][0..3]` | empty vs "",r,ro,ros | 0,1,2,3 | Empty word1 needs inserts |
| 2 | `dp[1..5][0]` | h,ho,... vs empty | 1..5 | Empty word2 needs deletes |
| 3 | `dp[1][1]` | `h` vs `r` | 1 | Different: replace h with r |
| 4 | `dp[2][2]` | `ho` vs `ro` | 1 | `o==o`, take diagonal `dp[1][1]=1` |
| 5 | `dp[5][3]` | `horse` vs `ros` | 3 | Final answer after filling whole table |

Full table for clarity:

|   | "" | r | o | s |
|---|----|---|---|---|
| "" | 0 | 1 | 2 | 3 |
| h | 1 | 1 | 2 | 3 |
| ho | 2 | 2 | 1 | 2 |
| hor | 3 | 2 | 2 | 2 |
| hors | 4 | 3 | 3 | 2 |
| horse | 5 | 4 | 4 | 3 |

### Pseudo-code

```text
make dp table of size (m+1) x (n+1)
set first row = 0..n
set first column = 0..m

for i from 1 to m:
    for j from 1 to n:
        if word1[i-1] == word2[j-1]:
            dp[i][j] = dp[i-1][j-1]
        else:
            dp[i][j] = 1 + min(
                dp[i-1][j],    # delete
                dp[i][j-1],    # insert
                dp[i-1][j-1]   # replace
            )

return dp[m][n]
```

### Why this is easy to remember

- **Table of starting parts:** row = how much of word1, column = how much of word2.
- **Match = diagonal:** same last letter, no extra cost.
- **Mismatch = 1 + best move:** delete = up, insert = left, replace = diagonal.
- **Edges are easy:** empty string needs all inserts or all deletes.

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

| Time | Space | Why in plain words |
|------|-------|--------------------|
| O(m * n) | O(m * n) | We fill one table cell for every pair of prefix lengths. Each cell takes a small fixed amount of work. |

You can save space to O(n) by keeping only two rows, but the full table is easier to understand.

## 7. Edge Cases & Common Mistakes

- **Empty string:** `"" -> "abc"` needs 3 inserts; `"abc" -> "abc"` needs 0.
- **First row/column missing:** forgetting base cases makes the whole table wrong.
- **Wrong index:** compare `word1[i-1]` with `word2[j-1]` because the table has an extra empty row and column.
- **Replace cost:** replace costs 1 in this problem.
- **Space-saving trap:** when using one row, save the old diagonal value before overwriting it.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Delete Operation for Two Strings** - only delete is allowed. Answer is `m + n - 2 * LCS`, where LCS means longest common subsequence (longest shared order).
- **Minimum ASCII Delete Sum** - deleting a character costs its ASCII value. Same table idea, but cost is character value instead of 1.
- **Longest Common Subsequence** - no edit cost, just find longest shared order. Same table shape; match gives `+1`, mismatch takes max of left and top.
- **Shortest Common Supersequence** - build a string that contains both. Length is `m + n - LCS`, then rebuild by walking the table.
- **One Edit Distance** - check if distance is exactly 1. Scan once and skip at most one mismatch.
- **Edit distance with only insert and delete** - replace is not allowed. Answer becomes `m + n - 2 * LCS`.
- **Damerau-Levenshtein distance** - swapping two nearby letters is allowed as one operation. Add one more case for that swap.
- **Weighted edit distance** - insert, delete, replace have different costs. Use the same table with given costs.

## 9. Quick Revision Notes

- `dp[i][j]` = edit distance for first `i` and first `j` chars.
- Match: diagonal. Mismatch: 1 + min(up, left, diagonal).
- Up = delete, left = insert, diagonal = replace.
- Base row/column = string length.
- Answer is `dp[m][n]`.

## 10. Interview Tips

- Say the three operations and point to table directions: up, left, diagonal.
- Draw the small "horse"/"ros" table.
- Mention O(n) space saving after the clear solution.
- Test empty string and equal strings.
