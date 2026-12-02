# 09. Largest Rectangle in Histogram

**Difficulty:** Hard | **Pattern:** Monotonic Stack | **One-line idea:** For each bar, find the nearest smaller bar on both sides to get the widest rectangle using that bar's height.

## 1. Problem (simple words)

You are given an array `heights` where each number is the height of a bar of width 1. All bars sit side by side. Find the largest rectangle area you can draw inside the histogram.

- Input: array of non-negative integer heights.
- Output: the maximum rectangle area.
- Constraint: `n` up to `10^5`, so the solution should be O(n).

## 2. Sample Input / Output

Example 1
```
Input:  heights = [2,1,5,6,2,3]
Output: 10
Explanation: The best rectangle uses bars at indices 2 and 3 with height 5, giving 5 * 2 = 10.
```

Example 2
```
Input:  heights = [2,4]
Output: 4
Explanation: The single bar of height 4 gives area 4, or two bars of height 2 give 4.
```

Example 3
```
Input:  heights = [6,2,5,4,5,1,6]
Output: 12
Explanation: Bars at indices 2..4 with height 4 give 4 * 3 = 12.
```

## 3. Brute Force Idea

For each bar, expand left and right while the neighboring bars are at least as tall. This finds the widest rectangle for that bar. It takes O(n) per bar, so O(n^2) total. Too slow for large input.

## 4. Optimal Approach (step by step)

Pattern: **Monotonic increasing stack**.

Idea: a bar's rectangle can only extend until it hits a shorter bar. If we keep indices in increasing height order, then when a shorter bar appears, we can finalize rectangles for all taller bars on the stack.

Steps:
- Add a sentinel `0` height at the end so all bars get popped.
- Maintain a stack of indices with increasing heights.
- For each index `i`:
  - While the stack is non-empty and `heights[stack[-1]] > heights[i]`:
    - Pop the top index; its height is `h`.
    - The left boundary is the new top (or -1 if empty).
    - Width = `i - left_boundary - 1`.
    - Update the best area.
  - Push `i`.
- Return the best area.

Why it works: when a bar is popped, every bar between the new stack top and `i` is at least as tall, so the rectangle of height `h` can span that whole range.

Dry run on sample 1 `[2,1,5,6,2,3]`:
- Push 2. Bar 1 pops 2: area 2*1=2. Push 1,5,6.
- Bar 2 pops 6: area 6*1=6. Pops 5: width 2 (indices 2..3), area 10. Push 2,3.
- Sentinel 0 pops 3 (area 3), 2 (area 6), 1 (area 6). Best = 10.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int largestRectangleArea(vector<int> heights) {
    heights.push_back(0); // sentinel
    vector<int> stack;
    int best = 0;

    for (int i = 0; i < static_cast<int>(heights.size()); ++i) {
        while (!stack.empty() && heights[stack.back()] > heights[i]) {
            int height = heights[stack.back()];
            stack.pop_back();
            int left = stack.empty() ? -1 : stack.back();
            int width = i - left - 1;
            best = max(best, height * width);
        }
        stack.push_back(i);
    }

    return best;
}

int main() {
    cout << largestRectangleArea({2, 1, 5, 6, 2, 3}) << "\n";     // 10
    cout << largestRectangleArea({2, 4}) << "\n";                 // 4
    cout << largestRectangleArea({6, 2, 5, 4, 5, 1, 6}) << "\n";  // 12
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n) | Each index is pushed and popped at most once. |
| Space | O(n) | Stack can hold all indices. |

## 7. Edge Cases & Common Mistakes

- Empty list: return 0.
- Single bar: answer is that bar's height.
- Bars of height 0: they act as separators and give area 0.
- Use `>` in the pop condition so equal heights are handled consistently.
- The sentinel `0` ensures leftovers are processed after the loop.
- Width uses `i - left - 1`, not `i - left`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Maximal Rectangle** - 2D grid - build a histogram for each row and reuse this function.
- **Trapping Rain Water** - find water between bars - two pointers or stacks.
- **Largest Rectangle with All 1s** - same as maximal rectangle - histogram per row.
- **Sum of Subarray Minimums** - monotonic stack contributions - find previous/next smaller.
- **Sum of Subarray Maximums** - mirror of minimums - find previous/next greater.
- **Next Smaller Element** - the stack logic used here - output the next smaller index.
- **Reverse the problem: given max area, build heights** - construct bars under an area bound - greedy placement.
- **Maximum Width Ramp** - indices with `a[i] <= a[j]` - monotonic stack of candidates.
- **Remove K Digits** - monotonic stack for smallest number - different pop rule.

## 9. Quick Revision Notes

- Stack stores indices with increasing heights.
- Pop while `heights[top] > current_height`.
- Width = `i - previous_index - 1`.
- Append a sentinel `0` to flush the stack.
- Each index pushed/popped once, so O(n).

## 10. Interview Tips

- Explain the "nearest smaller on both sides" idea clearly.
- Draw the stack after each bar on a small example.
- Mention the sentinel trick to avoid a separate cleanup loop.
- Connect it to Maximal Rectangle as a direct follow-up.
