# 01. Trapping Rain Water

**Difficulty:** Hard | **Pattern:** Two Pointers | **One-line idea:** Water above a bar is limited by the smaller of the tallest bars on its left and right.

## 1. Problem (simple words)

You are given an array `height`. Each number is the height of a wall of width 1. After rain, water gets trapped between the walls. Return the total units of water trapped.

- Input: `height` with `n` bars, `0 <= height[i] <= 10^5`.
- Output: total trapped water (an integer).
- Constraint: `n` can be up to `10^5`, so we need near O(n).

## 2. Sample Input / Output

Example 1
```
Input:  height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
Explanation: Water sits in the gaps, e.g. 1 unit above index 2 and 3 units above index 5.
```

Example 2
```
Input:  height = [4,2,0,3,2,5]
Output: 9
Explanation: 2 + 4 + 1 + 2 = 9 units are trapped between the bars.
```

## 3. Brute Force Idea

For each bar, look left and right to find the tallest walls. Water at that bar is `min(left_max, right_max) - height[i]` if positive. This is O(n^2) time and O(1) space. Too slow for large `n`.

## 4. Optimal Approach (step by step)

Pattern: **Two Pointers**. The water above a bar depends on the smaller maximum on its two sides.

Key fact: if `left_max < right_max`, the water at the left pointer is decided by `left_max` alone, because a taller wall exists somewhere on the right.

Steps:
- Keep `left = 0`, `right = n-1`, `left_max = 0`, `right_max = 0`, `water = 0`.
- Compare `height[left]` and `height[right]`.
- If left side is smaller, update `left_max`; if the bar is lower than `left_max`, add the gap, then move `left`.
- Otherwise do the same on the right side, then move `right`.
- Stop when pointers meet.

Dry run on sample 1 (short): left bar 0 is smaller than right bar 1, `left_max` becomes 0, move left. Bar 1 sets `left_max=1`. Bar 0 adds `1-0=1`. This continues and the total reaches 6.

Pseudo-code:
```
while left < right:
    if h[left] < h[right]:
        left_max = max(left_max, h[left])
        water += left_max - h[left]; left += 1
    else:
        right_max = max(right_max, h[right])
        water += right_max - h[right]; right -= 1
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int trap(const vector<int>& height) {
    if (height.empty()) return 0;
    int left = 0;
    int right = static_cast<int>(height.size()) - 1;
    int leftMax = 0;
    int rightMax = 0;
    int water = 0;

    while (left < right) {
        if (height[left] < height[right]) {
            if (height[left] >= leftMax) {
                leftMax = height[left];
            } else {
                water += leftMax - height[left];
            }
            ++left;
        } else {
            if (height[right] >= rightMax) {
                rightMax = height[right];
            } else {
                water += rightMax - height[right];
            }
            --right;
        }
    }
    return water;
}

int main() {
    cout << trap({0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1}) << "\n"; // 6
    cout << trap({4, 2, 0, 3, 2, 5}) << "\n";                      // 9
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n) | Each pointer moves inward once. |
| Space | O(1) | Only a few variables are stored. |

## 7. Edge Cases & Common Mistakes

- Empty array or fewer than 3 bars: answer is 0.
- All bars equal: answer is 0 (no gaps).
- Strictly increasing or decreasing heights: answer is 0.
- Do not add negative water when a bar is taller than the current max.
- Remember width is 1, so no multiplication by width.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Container With Most Water** - maximize `min(h[l], h[r]) * (r-l)` - use two pointers and move the shorter side.
- **Trapping Rain Water II (2D)** - water on a 3D grid - use a min-heap starting from the border.
- **Largest Rectangle in Histogram** - same bars, find max area - use a monotonic stack.
- **Maximal Rectangle** - 2D version of histogram - build row-wise histograms.
- **Product of Array Except Self** - prefix/suffix idea instead of water - multiply left and right products.
- **Trapping Rain Water with width array** - each bar has width `w[i]` - multiply each trapped gap by its width.
- **Reverse the problem: drain the water** - given final water levels, find original heights - subtract the trapped amount.
- **Candy** - similar left/right maxima scan but for candies - two passes of greedy peaks.
- **Sum of Subarray Minimums** - monotonic stack over bars - compute contribution per bar.

## 9. Quick Revision Notes

- Water at `i` = `min(max_left, max_right) - h[i]`, never below 0.
- Two-pointer rule: move the side with the smaller current wall.
- Update the running max before adding water.
- Width is always 1 in the basic problem.
- O(n) time and O(1) space is the target.

## 10. Interview Tips

- Explain the "smaller side decides" idea with one bar as an example.
- Mention the O(n) space prefix-max solution first, then improve to two pointers.
- Watch for the condition `height[left] < height[right]` and pointer updates.
- Budget about 10 minutes; code is short but the logic needs clean explanation.
