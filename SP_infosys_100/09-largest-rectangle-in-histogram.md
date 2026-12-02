# 09. Largest Rectangle in Histogram

**Difficulty:** Hard | **Pattern:** Monotonic Stack | **One-line idea:** For each bar, find the nearest smaller bar on both sides to get the widest rectangle using that bar's height.

## 1. Problem (simple words)

You are given bar heights in a histogram. Each bar has width 1 and stands next to the others. You want to find the largest rectangle area that can fit inside these bars.

**Real-life example:** Imagine buildings of different heights standing in a row. You want to place the biggest rectangular billboard that fits fully inside the skyline shape.

**What we need to return:** The maximum rectangle area.

**Input/constraints in plain words:**
- `heights` is a list of non-negative integers.
- Each bar has width 1.
- The list can have up to 100,000 bars, so the solution must be fast.
- The rectangle must stay inside the bars.

## 2. Sample Input / Output

Example 1
```
Input:  heights = [2,1,5,6,2,3]
Output: 10
Explanation: Bars with heights 5 and 6 form a rectangle of height 5 and width 2, area 10.
```

Example 2
```
Input:  heights = [2,4]
Output: 4
Explanation: The single bar of height 4 gives area 4.
```

Example 3
```
Input:  heights = [6,2,5,4,5,1,6]
Output: 12
Explanation: Bars at indices 2,3,4 form height 4 over width 3, area 12.
```

## 3. Brute Force Idea

For each bar, treat it as the rectangle height and expand left and right while bars are not shorter. Calculate area for each bar and keep the best one. This is easy to understand but can be slow for big inputs.

## 4. Optimal Approach (step by step)

### The simple idea

We use a stack (a list where you add/remove from the top) that keeps bar indexes in increasing height order. When we see a bar that is shorter than the bar on top of the stack, it means the top bar's rectangle cannot extend further to the right. So we pop it and calculate its area.

### Real-life analogy

Think of people standing in a row by height in increasing order. When a shorter person arrives, all taller people before them know their "right boundary" has arrived. They can now measure the widest space where they were the shortest.

### Step-by-step procedure

1. Add a sentinel height `0` at the end. This forces remaining bars in the stack to be processed.
2. Create an empty stack for indexes.
3. Go through each index `i` and height `h = heights[i]`.
4. While stack is not empty and `heights[top of stack] > h`, pop the top. Let its height be `poppedHeight`.
5. The width for popped bar is `i` if stack becomes empty, otherwise `i - stack.top() - 1`. This is because the new top is the nearest smaller bar on the left, and `i` is the nearest smaller bar on the right.
6. Update best area with `poppedHeight * width`.
7. Push current index `i` onto the stack.
8. After the loop, return the best area.

### Small example: see data change

Sample: `heights = [2,1,5,6,2,3]` (with sentinel 0 at end)

| Step | i, height | Stack before (heights) | Pop? | Area calculated | Best area |
|------|-----------|------------------------|------|-----------------|-----------|
| 1 | 0,2 | [] | No | - | 0 |
| 2 | 1,1 | [2] | Pop 2: width 1 | 2*1=2 | 2 |
| 3 | 2,5 | [1] | No | - | 2 |
| 4 | 3,6 | [1,5] | No | - | 2 |
| 5 | 4,2 | [1,5,6] | Pop 6: width 1, Pop 5: width 2 | 6, 10 | 10 |
| 6 | 5,3 | [1,2] | No | - | 10 |
| 7 | 6,0 | [1,2,3] | Pop 3,2,1 | 3, 4, 6 | 10 |

### Pseudo-code

```text
heights.append(0)  // sentinel
stack = empty
best = 0

for i from 0 to end:
    while stack not empty and heights[stack.top] > heights[i]:
        h = heights[stack.pop]
        left boundary = stack.top if exists else -1
        width = i - left boundary - 1
        best = max(best, h * width)
    stack.push(i)

return best
```

### Why this is easy to remember

- Stack keeps increasing heights.
- A smaller current bar means "right boundary found" for taller bars.
- Pop, calculate width, update area.
- Sentinel 0 cleans up everything at the end.
- Each bar is pushed and popped once.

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

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | O(n) | Each bar index is pushed once and popped once. |
| Space | O(n) | The stack can hold all bar indexes in the worst case. |

## 7. Edge Cases & Common Mistakes

- Empty list: return 0.
- Single bar: answer is that bar's height.
- Bars with height 0: they act as separators and give area 0.
- Width formula is `i - leftBoundary - 1`; off-by-one is common.
- Do not forget the sentinel `0`, or bars left in stack will not be processed.
- Use the correct comparison (`>`) when popping.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Maximal Rectangle** - 2D grid - build histogram for each row and reuse this algorithm.
- **Trapping Rain Water** - find water between bars - two pointers or stack.
- **Largest Rectangle with All 1s** - same as maximal rectangle - histogram per row.
- **Sum of Subarray Minimums** - monotonic stack contributions - find previous/next smaller.
- **Sum of Subarray Maximums** - mirror of minimums - find previous/next greater.
- **Next Smaller Element** - the stack logic used here - output next smaller index.
- **Reverse the problem: given max area, build heights** - construct bars under an area bound - greedy placement.
- **Maximum Width Ramp** - indexes with `a[i] <= a[j]` - monotonic stack of candidates.
- **Remove K Digits** - monotonic stack for smallest number - different pop rule.

## 9. Quick Revision Notes

- Stack keeps indexes with increasing heights.
- Pop when current height is smaller than stack top height.
- Width = `i - previous smaller index - 1`.
- Add sentinel `0` to flush the stack.
- Each index is pushed and popped once.

## 10. Interview Tips

- Explain "nearest smaller on left and right" in simple words.
- Draw the stack on a small example; it makes the idea clear.
- Mention why the sentinel avoids extra cleanup code.
- Connect this problem to Maximal Rectangle.
