# 20. Median in a Row-wise Sorted Matrix

**Difficulty:** Hard | **Pattern:** Binary Search on Value + Binary Search per Row | **One-line idea:** Guess a value, count how many numbers are `<=` it in every row, and binary search for the middle position.

## 1. Problem (simple words)

You are given a matrix with `R` rows and `C` columns.
**Each row is sorted** in ascending order, but the columns are **not** necessarily sorted.
Find the **median** of all `R * C` elements.

Input: a matrix `matrix` where every row is sorted.
Output: one integer, the median value.

Constraints: `1 <= R, C <= 500`, `R * C` is **odd** (so the median is a single value),
and `-10^9 <= matrix[i][j] <= 10^9`.

## 2. Sample Input / Output

Example 1:
```
Input: matrix = [[1, 3, 5], [2, 6, 9], [3, 6, 9]]
Output: 5
Explanation: Sorted values are 1,2,3,3,5,6,6,9,9. The middle (5th) is 5.
```

Example 2:
```
Input: matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
Output: 5
Explanation: The middle of 1..9 is 5.
```

Example 3:
```
Input: matrix = [[7, 10, 20]]
Output: 10
Explanation: With one row, the median is the middle element.
```

## 3. Brute Force Idea

Copy all `R * C` values into a list, sort it, and return the middle element.
Time is `O(R*C log(R*C))` and space is `O(R*C)`.
For a `500 x 500` matrix this is still okay, but the sorted rows are not used.
The binary search method avoids storing and sorting all values.

## 4. Optimal Approach (step by step)

Name: **Binary search on the value + count per row**.

The median is the `need = (R*C)//2 + 1`-th smallest element (because the total is odd).
The answer lies between the smallest value (`min` of first column) and the largest
value (`max` of last column).

For a guessed value `mid`, count how many elements are `<= mid`:
- In each sorted row, use `upper_bound(row.begin(), row.end(), mid)`, which gives the number of elements
  `<= mid` in that row.
- Sum these counts over all rows.

If the total count is at least `need`, then the median is `<= mid`, so move the high
bound down. Otherwise move the low bound up. The final low is the median.

Why it works: the count function only grows as `mid` grows. The smallest value whose
count reaches `need` is exactly the `need`-th smallest value, which is the median.

Dry run on sample 1:

- `need = 5`, low = 1, high = 9.
- `mid = 5`: counts per row are `upper_bound([1,3,5],5)=3`,
  `upper_bound([2,6,9],5)=1`, `upper_bound([3,6,9],5)=1`. Total = 5 >= 5. `high = 5`.
- `mid = 3`: counts are 2, 1, 1 -> total 4 < 5. `low = 4`.
- `mid = 4`: counts are 2, 1, 1 -> total 4 < 5. `low = 5`.
- Now `low == high == 5`. Answer `5`.

Pseudo-code:
```
need = (R*C)//2 + 1
lo = min(row[0] for row in matrix)
hi = max(row[-1] for row in matrix)
while lo < hi:
    mid = (lo + hi)//2
    count = sum(upper_bound(row, mid) for row in matrix)
    if count >= need: hi = mid
    else: lo = mid + 1
return lo
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int medianRowWise(const vector<vector<int>>& matrix) {
    int rows = static_cast<int>(matrix.size());
    int cols = static_cast<int>(matrix[0].size());
    int need = (rows * cols) / 2 + 1;

    int lo = INT_MAX;
    int hi = INT_MIN;
    for (const auto& row : matrix) {
        lo = min(lo, row.front());
        hi = max(hi, row.back());
    }

    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        int count = 0;
        for (const auto& row : matrix) {
            count += static_cast<int>(upper_bound(row.begin(), row.end(), mid) - row.begin());
        }
        if (count >= need) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }

    return lo;
}

int main() {
    cout << medianRowWise({{1, 3, 5}, {2, 6, 9}, {3, 6, 9}}) << "\n"; // 5
    cout << medianRowWise({{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}) << "\n"; // 5
    cout << medianRowWise({{7, 10, 20}}) << "\n";                     // 10
    return 0;
}
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(R * log C * log(max - min)) | O(1) | Each count uses `upper_bound` on every row; value binary search takes `log(range)` steps. |

## 7. Edge Cases & Common Mistakes

- The problem normally guarantees `R * C` is odd. If it is even, define the median as
  the average of the two middle values; the code above returns the upper middle.
- `lo` must start at the minimum of the first column, not at `0`, to handle negatives.
- `hi` must start at the maximum of the last column, not at the matrix maximum blindly.
- Use `upper_bound` to count `<= mid`; `lower_bound` counts `< mid` and is wrong here.
- Do not binary search on indices; the matrix is not globally sorted.
- Rows may have different lengths only if the problem allows it; handle with care.
- In C++, use 64-bit types if values can be large.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Kth Smallest Element in a Sorted Matrix** - rows and columns both sorted - use a staircase count in `O(n)`.
- **Median in a Row-wise Sorted Matrix** - this problem - binary search value plus per-row binary search.
- **Median of Two Sorted Arrays** - two arrays only - binary search the partition.
- **Kth Smallest Pair Distance** - binary search a distance and count pairs - another value binary search.
- **Find Kth Smallest Sum of a Matrix with Sorted Rows** - pick one element per row - heap or binary search.
- **Median of a Data Stream** - values arrive over time - two heaps.
- **Kth Largest Element in an Array** - quickselect or heap - no row sorting needed.
- **Reverse the problem:** find the k-th largest element - use `(R*C - k + 1)`-th smallest.
- **Constraint change:** columns also sorted - the faster staircase count applies.
- **Constraint change:** even number of elements - return the average of the two middle values.

## 9. Quick Revision Notes

- Median position: `need = (R*C)//2 + 1`.
- Search range: `min(first column)` to `max(last column)`.
- Count `<= mid` in each row with `upper_bound`.
- If count `>= need`, the answer is at most `mid`.
- Return `lo` when `lo == hi`.
- Complexity: `O(R log C log(range))`.

## 10. Interview Tips

- Explain that only rows are sorted, so a staircase walk on columns does not apply.
- Show the count function on one row to make `upper_bound` clear.
- Mention the odd-size assumption and how to handle even sizes.
- Test a single row and a matrix with negative numbers.
