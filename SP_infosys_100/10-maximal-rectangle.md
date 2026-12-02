# 10. Maximal Rectangle

**Difficulty:** Hard | **Pattern:** Histogram per Row (Monotonic Stack) | **One-line idea:** Treat each row as the base of a histogram of consecutive 1s and find the largest rectangle in it.

## 1. Problem (simple words)

You are given a 2D binary matrix filled with `'0'` and `'1'`. Find the area of the largest rectangle that contains only `'1'`s.

- Input: `rows x cols` matrix of characters `'0'` and `'1'`.
- Output: the maximum rectangle area.
- Constraint: up to `200 x 200` or larger; we want roughly O(rows * cols).

## 2. Sample Input / Output

Example 1
```
Input:
matrix = [["1","0","1","0","0"],
          ["1","0","1","1","1"],
          ["1","1","1","1","1"],
          ["1","0","0","1","0"]]
Output: 6
Explanation: The 2x3 block of 1s in the middle-bottom gives area 6.
```

Example 2
```
Input:  matrix = [["0"]]
Output: 0
Explanation: There are no 1s.
```

Example 3
```
Input:  matrix = [["1"]]
Output: 1
Explanation: A single 1 gives area 1.
```

## 3. Brute Force Idea

Try every pair of top and bottom rows, and for each column check whether the whole column segment is all 1s. Then find the widest run of valid columns. This is O(rows^2 * cols) or worse. Too slow for large matrices.

## 4. Optimal Approach (step by step)

Pattern: **Reduce each row to a histogram, then use the Largest Rectangle in Histogram algorithm.**

Idea:
- Keep an array `heights` of size `cols`.
- For each row, for each column:
  - If the cell is `'1'`, increase `heights[c]` by 1 (the bar grows downward).
  - If the cell is `'0'`, reset `heights[c] = 0` (the bar is broken).
- Now `heights` describes the histogram of consecutive 1s ending at the current row.
- Compute the largest rectangle in this histogram with a monotonic stack.
- Keep the maximum over all rows.

Why it works: any rectangle has some bottom row. At that row, its height in each column is exactly the number of consecutive 1s above, so the histogram captures it.

Dry run on sample 1:
- Row 0 heights: `[1,0,1,0,0]`, best 1.
- Row 1: `[2,0,2,1,1]`, best 2.
- Row 2: `[3,1,3,2,2]`, best 6 (height 2 across 3 columns).
- Row 3: `[4,0,0,3,0]`, best 6 (height 3 on one column).
Answer 6.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int largestRectangleArea(vector<int> heights) {
    heights.push_back(0);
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

int maximalRectangle(const vector<vector<char>>& matrix) {
    if (matrix.empty() || matrix[0].empty()) return 0;
    int cols = static_cast<int>(matrix[0].size());
    vector<int> heights(cols, 0);
    int best = 0;

    for (const auto& row : matrix) {
        for (int c = 0; c < cols; ++c) {
            if (row[c] == '1') ++heights[c];
            else heights[c] = 0;
        }
        best = max(best, largestRectangleArea(heights));
    }

    return best;
}

int main() {
    vector<vector<char>> sample = {
        {'1', '0', '1', '0', '0'},
        {'1', '0', '1', '1', '1'},
        {'1', '1', '1', '1', '1'},
        {'1', '0', '0', '1', '0'}
    };
    cout << maximalRectangle(sample) << "\n";        // 6
    cout << maximalRectangle({{'0'}}) << "\n";       // 0
    cout << maximalRectangle({{'1'}}) << "\n";       // 1
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(rows * cols) | Each row runs a linear histogram pass. |
| Space | O(cols) | Heights array and stack are proportional to columns. |

## 7. Edge Cases & Common Mistakes

- Empty matrix or empty first row: return 0.
- All zeros: heights stay zero, answer 0.
- Single row or single column: handled naturally.
- Cells may be characters `'0'`/`'1'`; compare as characters or convert carefully.
- Reset a height to 0 whenever a `'0'` breaks the run.
- Reuse the histogram function; do not recompute from scratch inefficiently.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Largest Rectangle in Histogram** - the 1D subproblem - monotonic stack.
- **Maximal Square** - largest all-1 square - DP with `min(up, left, diag) + 1`.
- **Count Submatrices with All Ones** - sum over histogram contributions - use the stack to count.
- **Max Square of Ones in a Matrix** - same DP but track side length.
- **Largest Submatrix with Rearrangements** - reorder columns freely - sort each row's heights.
- **Maximal Rectangle with Forbidden Cells** - same idea, reset on forbidden cells.
- **Reverse the problem: given area, build a matrix** - place a rectangle of that area - construct all 1s.
- **Maximum Sum Rectangle** - values, not binary - Kadane's algorithm on column ranges.
- **Largest Plus Sign** - different shape - DP in four directions.

## 9. Quick Revision Notes

- Convert each row into a histogram of consecutive 1s.
- On `'1'` increment height; on `'0'` set height to 0.
- Run the O(cols) histogram stack per row.
- Total O(rows * cols), space O(cols).
- The answer is the maximum over all rows.

## 10. Interview Tips

- Start by stating the histogram reduction clearly.
- If asked, be ready to code the histogram function from scratch.
- Point out that each row is independent once heights are updated.
- Test with a single row and with a broken column to show resets work.
