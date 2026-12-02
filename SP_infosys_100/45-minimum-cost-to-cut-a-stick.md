# 45. Minimum Cost to Cut a Stick

## 1. Problem (simple words)

You have a wooden stick of length `n`. You are given positions where you must cut it. Every time you make a cut, you pay a cost equal to the length of the stick piece you are cutting right now. You can choose the order of cuts. Find the smallest total cost.

**Real-life example:** Imagine cutting a long chocolate bar at marked points. Cutting a big piece feels like more effort. If you choose a smart order, total effort can be less.

**What we need to return:** The minimum total cost to make all required cuts.

**Input/constraints in plain words:**
- `n`: total stick length.
- `cuts`: positions where cuts must happen.
- You can do cuts in any order.
- Cost of one cut = length of the current piece being cut.
- There can be around 100 cuts, so trying every order is too slow.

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

Try every possible order of cuts. If there are `k` cuts, there are `k!` orders (factorial, which grows very fast). This is impossible for large `k`. Also, the same stick segment gets solved again and again.

## 4. Optimal Approach (step by step)

### The simple idea

Add the stick ends `0` and `n` to the cuts and sort them. For a segment between two boundaries, think about which cut is done **last** inside that segment. That last cut costs the whole segment length. After that, left and right parts become smaller independent problems. This is Interval DP (DP on ranges/segments: save answers for small ranges, build bigger ranges).

### Real-life analogy

Think of cutting a cake slice at marked lines. The last cut inside that slice happened when the slice was still whole, so that cut "pays" for the whole slice size.

### Step-by-step procedure

1. **Build boundary list.** Make `points = [0] + cuts + [n]` and sort it.
2. **Define `dp[i][j]`.** It means minimum cost to do all cuts strictly between `points[i]` and `points[j]`.
3. **Base case:** if `j == i+1`, there is no cut between them, so cost is 0.
4. **Try every possible last cut `k` inside segment.** `k` is between `i+1` and `j-1`.
5. **Use formula:** `dp[i][j] = (points[j] - points[i]) + min(dp[i][k] + dp[k][j])`.
6. **Fill by increasing segment length.** Small segments first, because big segments need them.
7. **Answer is `dp[0][m-1]`.** This covers the whole stick.

### Small example: see data change

Example 1: `n=7, cuts=[1,3,4,5]`, points = `[0,1,3,4,5,7]`

| Step | Segment (points) | Segment length cost | Last cut tried | Left + Right cost | Total | Best |
|------|-------------------|---------------------|----------------|-------------------|-------|------|
| 1 | `[0,1,3]` | 3 | at 1 | 0 + 0 | 3 | 3 |
| 2 | `[3,4,5]` | 2 | at 4 | 0 + 0 | 2 | 2 |
| 3 | `[3,4,5,7]` | 4 | at 4 | 0 + 2 | 6 | 6 |
| 4 | `[3,4,5,7]` | 4 | at 5 | 2 + 0 | 6 | 6 |
| 5 | `[0..7]` | 7 | at 3 | 3 + 6 | 16 | 16 |

Result is 16.

### Pseudo-code

```text
points = sorted([0] + cuts + [n])
m = len(points)
dp = m x m filled with 0

for length from 2 to m-1:
    for i from 0 to m-length-1:
        j = i + length
        best = very large
        for k from i+1 to j-1:
            best = min(best, dp[i][k] + dp[k][j])
        dp[i][j] = best + (points[j] - points[i])

return dp[0][m-1]
```

### Why this is easy to remember

- **Add ends 0 and n.** Every segment becomes clear.
- **Last cut pays full segment length.** This is the key trick.
- **Split left and right.** After last cut, sides are independent.
- **Small ranges first.** Big ranges use saved small answers.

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

| Time | Space | Why in simple words |
|------|-------|---------------------|
| O(k^3) | O(k^2) | `k` is number of cuts. We check all segments and try every possible last cut inside them. The table stores answers for segment pairs. |

## 7. Edge Cases & Common Mistakes

- **No cuts:** return 0.
- **Forgetting 0 and n:** boundaries are required.
- **Not sorting cuts:** points must be in order.
- **Wrong cost:** segment cost is `points[j] - points[i]`, not `j-i`.
- **Wrong fill order:** compute smaller segments before larger ones.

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

- Add `0` and `n`, sort cuts.
- `dp[i][j]` = min cost for cuts inside segment `(i,j)`.
- Try last cut `k`: `segment length + dp[i][k] + dp[k][j]`.
- Fill by increasing length.
- Answer is `dp[0][m-1]`.

## 10. Interview Tips

- Explain the "last cut" idea clearly; it is the main insight.
- Say why first-cut thinking is harder: the piece splits change future costs.
- Compare with Matrix Chain Multiplication if useful.
- Test empty cuts and unsorted cuts.
