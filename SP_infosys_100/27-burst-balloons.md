# 27. Burst Balloons

**Difficulty:** Hard | **Pattern:** Interval DP | **One-line idea:** choose which balloon is burst LAST in a range; its neighbours are then the fixed boundary balloons.

## 1. Problem (simple words)

You have `n` balloons in a row. Balloon i has value `nums[i]`. When you burst balloon i, you earn:

```text
nums[left] * nums[i] * nums[right]
```

Here left and right are the balloons next to i that are still unbursted. After bursting, i disappears and its neighbours become adjacent.

If there is no balloon on a side, pretend its value is 1.

Burst all balloons and maximize the total coins earned.

- Input: integer array nums.
- Output: maximum coins.
- Constraints: n up to about 300, values up to about 100.

## 2. Sample Input / Output

Example 1:

```text
Input: nums = [3, 1, 5, 8]
Output: 167
Explanation: Burst 1 (3*1*5=15), then 5 (3*5*8=120), then 3 (1*3*8=24),
then 8 (1*8*1=8). Total = 15 + 120 + 24 + 8 = 167.
```

Example 2:

```text
Input: nums = [1, 5]
Output: 10
Explanation: Burst 1 first: 1*1*5 = 5, then 5: 1*5*1 = 5. Total 10.
```

Example 3:

```text
Input: nums = []
Output: 0
Explanation: No balloons, so no coins.
```

Example 4:

```text
Input: nums = [7]
Output: 7
Explanation: 1 * 7 * 1 = 7.
```

## 3. Brute Force Idea

Try every possible order of bursting all balloons. There are n! orders, which is far too slow even for n = 15. Recursion with memoization on the set of remaining balloons is also exponential in the number of balloons. We need a better state, and the trick is to think about the last balloon in a range.

## 4. Optimal Approach (step by step)

Pattern: interval DP with virtual boundary balloons.

Step 1: add 1 at both ends.

Create `a = [1] + nums + [1]`. These virtual balloons are never burst, but they act as the neighbours when the real range has no balloon on a side.

Step 2: define the state.

Let `dp[i][j]` = maximum coins from bursting all balloons strictly between i and j (not including the boundary balloons i and j). The boundaries `a[i]` and `a[j]` stay alive.

Step 3: choose the LAST balloon to burst.

For a range (i, j), pick k with `i < k < j` as the last balloon burst inside this range. When k is burst last, all balloons between i and k, and between k and j, are already gone. So k's neighbours are exactly i and j. The coins from bursting k last are:

```text
a[i] * a[k] * a[j]
```

The total is:

```text
dp[i][k] + dp[k][j] + a[i] * a[k] * a[j]
```

Take the maximum over all k. This is the key reversal: instead of guessing the first balloon, guess the last one.

Step 4: fill by increasing interval length.

- Start with length 2 (no room for a k), which gives 0.
- Then length 3, 4, up to the full array.

The answer is `dp[0][n+1]`, where `n = len(nums)` and the padded array has length `n + 2`.

Dry run on nums = [3, 1, 5, 8], so a = [1, 3, 1, 5, 8, 1]. The best total is 167. One optimal choice of last balloons gives: burst 1 first in its zone, then 5, then 3, then 8, as in the sample.

Pseudo-code:

```text
a = [1] + nums + [1]
for length in 2..len(a)-1:
  for i in 0..len(a)-length-1:
    j = i + length
    for k in i+1..j-1:
      dp[i][j] = max(dp[i][j],
                     dp[i][k] + dp[k][j] + a[i]*a[k]*a[j])
return dp[0][len(a)-1]
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int maxCoins(vector<int> nums) {
    vector<int> a;
    a.push_back(1);
    for (int x : nums) a.push_back(x);
    a.push_back(1);

    int n = (int)a.size();
    vector<vector<int>> dp(n, vector<int>(n, 0));

    for (int len = 2; len < n; ++len) {
        for (int i = 0; i + len < n; ++i) {
            int j = i + len;
            for (int k = i + 1; k < j; ++k) {
                int coins = dp[i][k] + dp[k][j] + a[i] * a[k] * a[j];
                if (coins > dp[i][j]) dp[i][j] = coins;
            }
        }
    }

    return dp[0][n - 1];
}

int main() {
    cout << maxCoins({3, 1, 5, 8}) << "\n";
    cout << maxCoins({1, 5}) << "\n";
    cout << maxCoins({}) << "\n";
    cout << maxCoins({7}) << "\n";
    return 0;
}
```

Output:

```text
167
10
0
7
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n^3) | O(n^2) | There are O(n^2) intervals and each tries O(n) split points. The table is n+2 by n+2. |

## 7. Edge Cases & Common Mistakes

- Empty array: answer 0. The padded array is [1, 1] and the loops do nothing.
- One balloon: answer is its value, because 1 * value * 1 = value.
- Do not burst the virtual 1s. They are only boundaries.
- The state is "strictly inside" the boundaries. Off-by-one here is the most common bug.
- Zero values are fine. They can make some products zero, and the DP still works.
- Do not try to simulate removing balloons. The last-balloon trick avoids that.
- The interval length loop must include the full array. Use `len < n` when n is the padded length, so the largest interval has length n-1.
- Values can be large in other variants; use `long long` in C++ if needed.

## 8. Pattern Family / Variations

- **Burst Balloons with a different score formula** - for example sum instead of product - keep the same last-balloon decomposition and change the score term.
- **Remove Boxes** - removing k equal adjacent boxes gives k*k points - add a third state for the count of equal boxes attached to a boundary.
- **Zuma Game / Strange Printer** - interval DP where equal ends merge - state includes how many same-colour items are attached.
- **Minimum Cost to Cut a Stick** - cuts split an interval and cost the stick length - reverse it to "last cut" and use interval DP.
- **Minimum Score Triangulation of Polygon** - choose a triangle, then solve the two sides - same `dp[i][k] + dp[k][j]` shape with a triangle cost.
- **Burst Balloons in a circle** - the row wraps around - try each balloon as the final one, or break the circle at one point and compare cases.
- **Reverse the problem: maximize coins with at most k bursts** - add a burst-count dimension - state `(i, j, bursts)`.
- **Weighted interval removal with a fixed removal order** - if the order is given, simulate with a linked list instead of DP.
- **Matrix Chain Multiplication** - same interval split pattern but the cost is `p[i-1]*p[k]*p[j]` - useful to compare the two recurrences.

## 9. Quick Revision Notes

- Pad with 1 at both ends.
- `dp[i][j]` = best coins strictly between i and j.
- Pick the LAST balloon k in the range.
- Formula: `dp[i][k] + dp[k][j] + a[i]*a[k]*a[j]`.
- Fill by increasing interval length.
- Answer at `dp[0][n+1]` for the original n balloons.

## 10. Interview Tips

- The "last balloon" idea is the whole interview. Explain why the neighbours are fixed when k is last.
- Write the padded array on the board so boundary indices are clear.
- Distinguish this from "first balloon" recursion, which needs the full remaining set as state.
- Time budget: about 15 minutes. Test empty, single, and the sample.
