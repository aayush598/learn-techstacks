# 01. Trapping Rain Water

**Difficulty:** Hard | **Pattern:** Two Pointers | **One-line idea:** Water above a bar is limited by the smaller of the tallest bars on its left and right.

## 1. Problem (simple words)

Imagine a row of walls with different heights. After rain, water can get stuck in the low spots between taller walls. We want to know how much water is trapped in total.

**Real-life example:** Think of books of different heights on a shelf. Rainwater can collect in the gaps between tall books.

**What we need to return:** The total number of water units trapped.

**Input/constraints in plain words:**
- You get a list of numbers called `height`. Each number is one wall's height.
- Each wall has width 1.
- Heights can be 0 or bigger.
- The list can be long (up to 100,000 walls), so our method must be fast.

## 2. Sample Input / Output

Example 1
```
Input:  height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
Explanation: Water sits in the gaps. For example, index 2 holds 1 unit and index 5 holds 2 units.
```

Example 2
```
Input:  height = [4,2,0,3,2,5]
Output: 9
Explanation: 2 + 4 + 1 + 2 = 9 units are trapped.
```

## 3. Brute Force Idea

For each wall, look left to find the tallest wall on its left, and look right to find the tallest wall on its right. The water above this wall is `smaller of those two - current height`, if that is positive. This works, but it checks many walls again and again, so it becomes slow for big lists.

## 4. Optimal Approach (step by step)

### The simple idea

We put one finger at the left end and one at the right end. We also remember the tallest wall seen so far from the left and from the right. The shorter side decides the water level, because water cannot rise higher than the shorter boundary.

### Real-life analogy

Imagine water between two mountains. The water level is limited by the shorter mountain. If the left mountain is shorter, the left side's water level is already decided.

### Step-by-step procedure

1. Set `left = 0`, `right = last index`, `leftMax = 0`, `rightMax = 0`, and `water = 0`.
2. While `left < right`, compare `height[left]` and `height[right]`.
3. If the left wall is smaller, handle the left side. This is safe because the right side already has a tall enough wall.
   - If `height[left] >= leftMax`, update `leftMax`. No water can sit on top of a tallest-so-far wall.
   - Otherwise, add `leftMax - height[left]` to `water`.
   - Move `left` one step to the right.
4. If the right wall is smaller or equal, handle the right side in the same way.
   - Update `rightMax`, or add `rightMax - height[right]` to `water`.
   - Move `right` one step to the left.
5. When the two fingers meet, `water` is the answer.

### Small example: see data change

Sample: `height = [4,2,0,3,2,5]`

| Step | Current left/right values | leftMax, rightMax | What happened | Total water |
|------|---------------------------|-------------------|----------------|-------------|
| 1 | left=4, right=5 | 4, 0 | Left is smaller. 4 becomes leftMax. | 0 |
| 2 | left=2, right=5 | 4, 5 | Left is smaller. Add 4-2 = 2. | 2 |
| 3 | left=0, right=5 | 4, 5 | Left is smaller. Add 4-0 = 4. | 6 |
| 4 | left=3, right=5 | 4, 5 | Left is smaller. Add 4-3 = 1. | 7 |
| 5 | left=2, right=5 | 4, 5 | Left is smaller. Add 4-2 = 2. | 9 |
| 6 | pointers meet | - | Stop. | 9 |

### Pseudo-code

```text
left = 0, right = n-1
leftMax = 0, rightMax = 0, water = 0

while left < right:
    if height[left] < height[right]:
        if height[left] >= leftMax:
            leftMax = height[left]
        else:
            water = water + (leftMax - height[left])
        left = left + 1
    else:
        if height[right] >= rightMax:
            rightMax = height[right]
        else:
            water = water + (rightMax - height[right])
        right = right - 1

return water
```

### Why this is easy to remember

- Two fingers move from both ends toward the middle.
- Always move the side with the smaller wall.
- The shorter side's tallest-so-far wall decides the water level.
- Add only positive water: `tallest so far - current height`.
- Each wall is checked once, so it is fast.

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

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | O(n) | Each finger moves across the list only once. |
| Space | O(1) | We only keep a few numbers: left, right, leftMax, rightMax, and water. |

## 7. Edge Cases & Common Mistakes

- Empty list or fewer than 3 walls: answer is 0 because water needs a left and right boundary.
- All walls same height: answer is 0 because there are no gaps.
- Walls only going up or only going down: answer is 0.
- Do not add negative water. If the current wall is taller than the tallest seen so far, just update the tallest.
- Remember each wall has width 1.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Container With Most Water** - maximize `min(h[l], h[r]) * (r-l)` - use two pointers and move the shorter side.
- **Trapping Rain Water II (2D)** - water on a 3D grid - use a min-heap (a structure that always gives the smallest value first) starting from the border.
- **Largest Rectangle in Histogram** - same bars, find max area - use a monotonic stack (a stack that keeps values in order).
- **Maximal Rectangle** - 2D version of histogram - build row-wise histograms.
- **Product of Array Except Self** - prefix/suffix idea instead of water - multiply left and right products.
- **Trapping Rain Water with width array** - each bar has width `w[i]` - multiply each trapped gap by its width.
- **Reverse the problem: drain the water** - given final water levels, find original heights - subtract the trapped amount.
- **Candy** - similar left/right scan but for candies - two passes with peaks.
- **Sum of Subarray Minimums** - monotonic stack over bars - compute contribution per bar.

## 9. Quick Revision Notes

- Water at a wall = `smaller tallest side - current height`, never below 0.
- Two pointers: move the smaller side.
- Update tallest-so-far before adding water.
- Each wall is checked once.
- Fast answer: O(n) time, O(1) extra space.

## 10. Interview Tips

- Start with the simple idea: water level is limited by the shorter tallest wall.
- Mention the slow method first, then explain why two pointers are better.
- Say clearly why moving the smaller side is safe.
- Test with an empty list or all-equal heights.
