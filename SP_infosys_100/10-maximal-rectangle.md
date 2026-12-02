# 10. Maximal Rectangle

**Difficulty:** Hard | **Pattern:** Histogram per Row (Monotonic Stack) | **One-line idea:** Treat each row as the base of a histogram of consecutive 1s and find the largest rectangle in it.

## 1. Problem (simple words)

You are given a grid filled with `'0'` and `'1'`. You want the biggest rectangle made only of `'1'`s. The rectangle's area is `height * width`.

**Real-life example:** Imagine a floor map where `1` means clean tile and `0` means broken tile. You want the largest rectangular carpet that covers only clean tiles.

**What we need to return:** The area of the largest rectangle containing only `'1'`.

**Input/constraints in plain words:**
- `matrix` is a 2D grid of characters `'0'` and `'1'`.
- The grid can be up to 200 rows and 200 columns (or similar size).
- We need an efficient way, not checking every possible rectangle by brute force.
- If the grid is empty, return 0.

## 2. Sample Input / Output

Example 1
```
Input:
matrix = [
  ["1","0","1","0","0"],
  ["1","0","1","1","1"],
  ["1","1","1","1","1"],
  ["1","0","0","1","0"]
]
Output: 6
Explanation: The rectangle of height 2 and width 3 in the bottom-right area gives area 6.
```

Example 2
```
Input: matrix = [["0"]]
Output: 0
Explanation: There are no 1s.
```

Example 3
```
Input: matrix = [["1"]]
Output: 1
Explanation: A single 1 gives area 1.
```

## 3. Brute Force Idea

Try every possible top-left and bottom-right corner and check if that rectangle has only `1`s. There are many rectangles, and checking each one takes time. This becomes too slow.

## 4. Optimal Approach (step by step)

### The simple idea

For each row, build a histogram (bar chart) of how many consecutive `1`s are above each column, including the current row. Then run the "Largest Rectangle in Histogram" algorithm on that histogram. The best histogram rectangle over all rows is the answer.

### Real-life analogy

Imagine stacking clean blocks column by column. If a column gets a broken tile (`0`), that stack falls to zero. At every row, look at the skyline of stacks and find the biggest rectangle you can fit.

### Step-by-step procedure

1. Create a `heights` array of length `cols`, filled with 0.
2. For each row, update `heights[c]` for every column `c`:
   - If `matrix[row][c] == '1'`, do `heights[c] += 1`.
   - If it is `'0'`, set `heights[c] = 0`.
3. Now `heights` is a histogram where each bar means consecutive 1s ending at this row.
4. Compute the largest rectangle area in this histogram using a monotonic stack (a stack that keeps heights in increasing order).
5. Keep the maximum area across all rows.
6. Return that maximum area.

### Small example: see data change

Sample matrix from Example 1:

| Row | heights after update | Largest rectangle in this histogram | Best so far |
|-----|----------------------|-------------------------------------|-------------|
| 0 | [1,0,1,0,0] | 1 | 1 |
| 1 | [2,0,2,1,1] | 3 | 3 |
| 2 | [3,1,3,2,2] | 6 | 6 |
| 3 | [4,0,0,3,0] | 4 | 6 |

The answer is `6`.

### Pseudo-code

```text
heights = array of zeros with length cols
best = 0

for each row in matrix:
    for each col:
        if cell is '1': heights[col] += 1
        else: heights[col] = 0

    best = max(best, largestRectangleArea(heights))

return best
```

### Why this is easy to remember

- Each row becomes a histogram base.
- `1` grows the column height, `0` resets it.
- Reuse the histogram rectangle trick.
- Take the best answer among all rows.
- Each row is processed quickly.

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

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | O(rows * cols) | Each row updates heights and runs a linear histogram pass. |
| Space | O(cols) | We keep one heights array and a stack of column indexes. |

## 7. Edge Cases & Common Mistakes

- Empty matrix: return 0.
- All zeros: answer is 0.
- All ones: answer is rows * cols.
- Reset height to 0 on `'0'`; do not keep old height.
- The matrix has chars `'0'`/`'1'`, not numbers 0/1.
- Make sure histogram function gets a copy or handles its sentinel without breaking future rows.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Largest Rectangle in Histogram** - the 1D subproblem - monotonic stack.
- **Maximal Square** - largest all-1 square - dynamic programming (building answer from smaller parts) with `min(up, left, diag) + 1`.
- **Count Submatrices with All Ones** - sum over histogram contributions - use stack to count.
- **Max Square of Ones in a Matrix** - same DP but track side length.
- **Largest Submatrix with Rearrangements** - reorder columns freely - sort each row's heights.
- **Maximal Rectangle with Forbidden Cells** - same idea, reset on forbidden cells.
- **Reverse the problem: given area, build a matrix** - place a rectangle of that area - construct all 1s.
- **Maximum Sum Rectangle** - values, not binary - Kadane's algorithm on column ranges.
- **Largest Plus Sign** - different shape - DP in four directions.

## 9. Quick Revision Notes

- Convert each row into a histogram of consecutive 1s.
- `'1'` increases height, `'0'` resets it.
- Run histogram largest rectangle for every row.
- Keep the global maximum.
- O(rows*cols) time, O(cols) space.

## 10. Interview Tips

- Say clearly: "I reduce 2D to many 1D histogram problems."
- Explain the height update rule first; it is simple and powerful.
- Be ready to explain the histogram stack if asked.
- Test with an empty matrix and a single-cell matrix.
