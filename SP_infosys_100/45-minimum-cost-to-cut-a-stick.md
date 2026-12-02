# 45. Minimum Cost to Cut a Stick

**Difficulty:** Hard | **Pattern:** Interval DP | **One-line idea:** Choose the last cut in a segment; the segment length is paid once, then solve the left and right parts.

## 1. Problem (simple words)

You have a wooden stick of length `n` and a list `cuts` of positions where you must cut.
Each cut costs the length of the current piece you are cutting. You may do the cuts in
any order. Find the minimum total cost to make all cuts.

Input: integer `n`, array `cuts`. Output: minimum total cost.
Constraints: `n` up to `10^6`, number of cuts up to about 100.

## 2. Sample Input / Output

Example 1
```
Input: n = 7, cuts = [1,3,4,5]
Output: 16
Explanation: Cut at 3 (cost 7), then 1 (cost 3) and 5 (cost 4), then 4 (cost 2) = 16.
```

Example 2
```
Input: n = 9, cuts = [5,6,1,4,2]
Output: 22
Explanation: Sort the cuts first, then choose the best order using interval DP.
```

Example 3
```
Input: n = 7, cuts = []
Output: 0
Explanation: No cuts needed, so the cost is 0.
```

## 3. Brute Force Idea

Try all orders of the cuts. There are `k!` orders, which is too slow when `k` is large.
Many subproblems repeat, so interval DP is the right tool.

## 4. Optimal Approach (step by step)

Pattern: **Interval DP**. First add the two stick ends `0` and `n` to the cut list and
sort it. Now the stick is divided into boundaries.

Let `dp[i][j]` = minimum cost to make all cuts strictly between boundary `i` and
boundary `j`. The cost to cut this segment at any inner point is `points[j] - points[i]`
(the current segment length).

Recurrence: choose the **last** cut `k` between `i` and `j`:
```
dp[i][j] = (points[j] - points[i]) + min over k in (i, j) of (dp[i][k] + dp[k][j])
```
Why the last cut? After all cuts are done, the segment between `i` and `j` was last cut
at some `k` when it was still one piece, so it paid the full length once.

Base: `dp[i][j] = 0` when `j = i + 1` (no cut inside).

Fill by increasing segment length: `length` from 2 to `m-1`.

Dry run on sample 1, `n=7`, `cuts=[1,3,4,5]`, points `[0,1,3,4,5,7]`:
- Best last cut for `[0,7]` is at 3: pay 7, then solve `[0,3]` and `[3,7]`.
- `[0,3]` cost 3 (cut at 1), `[3,7]` cost 6 (cut at 5 then 4, or 4 then 5).
- Total `7 + 3 + 6 = 16`.

## 5. C++ Code

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <climits>

using namespace std;

int minCost(int n, vector<int> cuts) {
    if (cuts.empty()) return 0;

    vector<int> points;
    points.push_back(0);
    for (int c : cuts) points.push_back(c);
    points.push_back(n);
    sort(points.begin(), points.end());

    int m = (int)points.size();
    vector<vector<int>> dp(m, vector<int>(m, 0));

    for (int len = 2; len < m; ++len) {
        for (int i = 0; i + len < m; ++i) {
            int j = i + len;
            int best = INT_MAX;
            for (int k = i + 1; k < j; ++k) {
                best = min(best, dp[i][k] + dp[k][j]);
            }
            dp[i][j] = best + (points[j] - points[i]);
        }
    }

    return dp[0][m - 1];
}

int main() {
    cout << minCost(7, {1, 3, 4, 5}) << "\n";
    cout << minCost(9, {5, 6, 1, 4, 2}) << "\n";
    cout << minCost(7, {}) << "\n";
    return 0;
}
```

Output:
```
16
22
0
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(k^3) | O(k^2) | `O(k^2)` intervals, each tries `O(k)` split points. |

Here `k` is the number of cuts (plus 2 boundaries).

## 7. Edge Cases & Common Mistakes

- No cuts: return 0.
- Sort the cuts and add `0` and `n` boundaries.
- Use a very large initial best value; a segment always has at least one cut when `j > i+1`.
- Segment length is `points[j] - points[i]`, not `j - i`.
- Fill shorter intervals before longer ones.
- Duplicate or unsorted cuts: sorting handles them; duplicates are usually not allowed.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Burst Balloons** - choose the last balloon to burst; multiply neighbors - interval DP.
- **Remove Boxes** - remove same-colored boxes with bonus - 3D interval DP.
- **Strange Printer** - print characters with turns - interval DP on string.
- **Minimum Score Triangulation of Polygon** - choose triangles - interval DP.
- **Matrix Chain Multiplication** - choose split point for parentheses - same recurrence shape.
- **Egg Dropping** - choose a floor to test - interval DP over floors.
- **Palindrome Partitioning II** - minimum cuts for palindromes - interval/linear DP.
- **Reverse problem: merge sticks with minimum cost** - same as optimal merge pattern; use a min-heap (Huffman).
- **Cut cost is fixed (not segment length)** - drop the `points[j]-points[i]` term.
- **Boolean Parenthesization** - interval DP counting true/false ways.

## 9. Quick Revision Notes

- Add `0` and `n`, sort.
- `dp[i][j]` = min cost to cut strictly inside `(i, j)`.
- Pay `points[j] - points[i]` once per interval.
- Try every inner `k` as the last cut.
- Iterate by increasing interval length.

## 10. Interview Tips

- Explain "choose the last cut" clearly; it is the key to the recurrence.
- Mention sorting and why the ends are added as fake boundaries.
- Point out that this is the same shape as Matrix Chain Multiplication and Burst Balloons.
- Time budget: 5 minutes for modeling, 10 minutes for loops, 3 minutes for edge cases.
