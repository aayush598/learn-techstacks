# 27. Burst Balloons

**Difficulty:** Hard | **Pattern:** Interval DP (table for ranges) | **One-line idea:** Instead of choosing which balloon to burst first, choose which balloon is burst last in a range.

## 1. Problem (simple words)

You have balloons in a row. Each balloon has a number on it. When you burst a balloon, you get coins:

`coins = left number * burst balloon number * right number`

After bursting, that balloon is gone, so its left and right neighbors become next to each other. If there is no balloon on a side, treat that side as `1`.

**Real-life example:** Imagine popping balloons pinned on a board. The reward depends on which balloons are still next to it at the moment you pop it.

**What we need to return:** The maximum total coins you can get.

**Input/constraints in plain words:**
- `nums` is the list of balloon numbers.
- You must burst all balloons.
- Array length can be up to about 300.
- Values can be up to about 100.

## 2. Sample Input / Output

Example 1:

```text
Input: nums = [3, 1, 5, 8]
Output: 167
Explanation: One best order gives 167 total coins.
```

Example 2:

```text
Input: nums = [1, 5]
Output: 10
Explanation: Burst 1 first (1*1*5=5), then 5 (1*5*1=5). Total 10.
```

Example 3:

```text
Input: nums = []
Output: 0
Explanation: No balloons, no coins.
```

Example 4:

```text
Input: nums = [7]
Output: 7
Explanation: 1 * 7 * 1 = 7.
```

## 3. Brute Force Idea

Try every possible order of bursting balloons. For `n` balloons, there are `n!` orders. That is way too many. Also, when you burst one balloon, neighbors change, which makes direct simulation hard.

## 4. Optimal Approach (step by step)

### The simple idea

Think in reverse: pick which balloon is burst **last** in a range. If `k` is last in range `(i, j)`, then when `k` bursts, only boundaries `i` and `j` are left next to it. So coins from `k` are `a[i] * a[k] * a[j]`. DP means remembering best answers for ranges in a table.

### Real-life analogy

Imagine removing boxes from a shelf, but the last box removed in a section gives a bonus based on the two fixed walls around that section. If you decide the last removed box, the left and right sides become independent smaller problems.

### Step-by-step procedure

1. **Add virtual balloons.** Make array `a = [1] + nums + [1]`. These 1s act as walls.
2. **Define DP table.** `dp[i][j]` = maximum coins from bursting balloons strictly between `i` and `j`.
3. **Fill by range length.** Small ranges first, then bigger ranges.
4. **Try last balloon `k`.** For range `(i,j)`, try every `k` between them as last burst.
5. **Use formula.** `coins = dp[i][k] + dp[k][j] + a[i]*a[k]*a[j]`. Take maximum.
6. **Answer is full range.** `dp[0][n+1]`.

### Small example: see data change

Example 1: `nums=[3,1,5,8]`, padded `a=[1,3,1,5,8,1]`.

| Step | Range (i,j) | Last k tried | Value | What happened |
|------|-------------|--------------|-------|---------------|
| 1 | (0,2) | k=1 | 3 | Only balloon 3: 1*3*1 |
| 2 | (1,3) | k=2 | 15 | Only balloon 1: 3*1*5 |
| 3 | (2,4) | k=3 | 40 | Only balloon 5: 1*5*8 |
| 4 | (0,4) | best k | 135 | Best for first 3 balloons |
| 5 | (0,5) | best k | 167 | Whole array best answer |

### Pseudo-code

```text
a = [1] + nums + [1]
dp table filled with 0

for length from 2 to len(a)-1:
  for i from 0 to len(a)-length-1:
    j = i + length
    for k from i+1 to j-1:
      dp[i][j] = max(dp[i][j],
                     dp[i][k] + dp[k][j] + a[i]*a[k]*a[j])

return dp[0][len(a)-1]
```

### Why this is easy to remember

- **Add 1s at ends.** No special edge handling.
- **Last, not first.** Last burst makes neighbors fixed.
- **Split into left + right + last.** Classic range DP split.
- **Fill small ranges first.** Big ranges need small ones.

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

| Time | Space | Why in plain words |
|------|-------|--------------------|
| O(n^3) | O(n^2) | There are about n^2 ranges, and for each range we try n possible last balloons. |

## 7. Edge Cases & Common Mistakes

- **Empty array:** answer is 0.
- **Single balloon:** answer is `1 * value * 1`.
- **Forget virtual 1s:** boundaries become messy.
- **Choosing first instead of last:** neighbors keep changing, making DP hard.
- **Off-by-one range:** `dp[i][j]` means balloons strictly between `i` and `j`.
- **Big products:** in other variants use 64-bit integers.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Matrix Chain Multiplication** - same interval split idea, different cost.
- **Minimum Cost to Cut a Stick** - think of last cut instead of first cut.
- **Minimum Score Triangulation of Polygon** - split range by choosing a triangle.
- **Remove Boxes** - harder interval DP with extra state.
- **Stone Merge / Merge Stones** - interval merging cost problems.
- **Burst Balloons with different score** - same last-choice idea, change formula.
- **Strange Printer** - interval DP with matching ends.
- **Optimal BST** - interval DP with different cost.

## 9. Quick Revision Notes

- Pad array with 1 on both sides.
- `dp[i][j]` = best for balloons between `i` and `j`.
- Choose last balloon `k`.
- Formula: `dp[i][k] + dp[k][j] + a[i]*a[k]*a[j]`.
- Fill by increasing length.

## 10. Interview Tips

- Say the key trick: "choose last balloon in range".
- Explain why last makes neighbors fixed.
- Draw padded array on paper.
- Test empty array and single balloon.
