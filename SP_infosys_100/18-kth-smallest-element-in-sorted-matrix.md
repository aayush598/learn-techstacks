# 18. Kth Smallest Element in a Sorted Matrix

**Difficulty:** Medium | **Pattern:** Binary Search on Value + Staircase Counting | **One-line idea:** Guess a value and count how many matrix entries are `<=` it, then move the guess until the count reaches `k`.

## 1. Problem (simple words)

You are given an `n x n` matrix where **every row is sorted** in ascending order and
**every column is sorted** in ascending order.
Find the **k-th smallest element** in the whole matrix (counting duplicates separately).

Input: a matrix `matrix` and an integer `k` (1-indexed).
Output: one integer, the k-th smallest value.

Constraints: `1 <= n <= 300`, `-10^9 <= matrix[i][j] <= 10^9`,
and `1 <= k <= n * n`.

## 2. Sample Input / Output

Example 1:
```
Input: matrix = [[1, 5, 9], [10, 11, 13], [12, 13, 15]], k = 8
Output: 13
Explanation: Sorted order is 1,5,9,10,11,12,13,13,15. The 8th is 13.
```

Example 2:
```
Input: matrix = [[-5]], k = 1
Output: -5
Explanation: There is only one element.
```

Example 3:
```
Input: matrix = [[1, 2], [3, 4]], k = 2
Output: 2
Explanation: Sorted order is 1,2,3,4; the 2nd is 2.
```

## 3. Brute Force Idea

Copy all `n^2` values into a list, sort it, and return index `k - 1`.
Time is `O(n^2 log n)` and space is `O(n^2)`.
This is fine for small `n` but does not use the sorted rows and columns.

A heap solution is better: push the first element of each row and pop `k` times.
Time is `O(k log n)`, space is `O(n)`.

## 4. Optimal Approach (step by step)

Name: **Binary search on the value + staircase counting**.

The answer is between `matrix[0][0]` (smallest) and `matrix[n-1][n-1]` (largest).
For a guessed value `mid`, count how many entries are `<= mid`.
If the count is at least `k`, then the answer is `<= mid`; otherwise it is larger.

Counting in `O(n)` uses the sorted rows and columns:
- Start at the **bottom-left** corner: `row = n - 1`, `col = 0`.
- If `matrix[row][col] <= mid`, then every entry in column `col` from row `0` to
  `row` is also `<= mid` (columns are sorted). Add `row + 1` to the count and move
  `col += 1`.
- Otherwise move `row -= 1`.
- Stop when the pointer leaves the matrix.

Binary search:
- `lo = matrix[0][0]`, `hi = matrix[n-1][n-1]`.
- While `lo < hi`, take `mid = (lo + hi) // 2`.
- If `count(mid) >= k`, set `hi = mid`; else set `lo = mid + 1`.
- Return `lo`.

Why it works: `count(mid)` is non-decreasing in `mid`, so binary search finds the
smallest value whose count reaches `k`, which is exactly the k-th smallest value.

Dry run on sample 1, `k = 8`:

| mid | count <= mid | >= 8? | Range |
|-----|--------------|-------|-------|
| 8 | 3 | No | lo=9 |
| 12 | 6 | No | lo=13 |
| 13 | 8 | Yes | hi=13 |

Answer `13`.

Pseudo-code:
```
count = 0, r = n-1, c = 0
while r >= 0 and c < n:
    if matrix[r][c] <= mid:
        count += r + 1
        c += 1
    else:
        r -= 1
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int countLeq(const vector<vector<int>>& matrix, int mid) {
    int n = static_cast<int>(matrix.size());
    int count = 0;
    int row = n - 1;
    int col = 0;
    while (row >= 0 && col < n) {
        if (matrix[row][col] <= mid) {
            count += row + 1;
            ++col;
        } else {
            --row;
        }
    }
    return count;
}

int kthSmallest(const vector<vector<int>>& matrix, int k) {
    int n = static_cast<int>(matrix.size());
    int lo = matrix[0][0];
    int hi = matrix[n - 1][n - 1];

    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (countLeq(matrix, mid) >= k) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }

    return lo;
}

int main() {
    cout << kthSmallest({{1, 5, 9}, {10, 11, 13}, {12, 13, 15}}, 8) << "\n"; // 13
    cout << kthSmallest({{-5}}, 1) << "\n";                                  // -5
    cout << kthSmallest({{1, 2}, {3, 4}}, 2) << "\n";                        // 2
    return 0;
}
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n log(max - min)) | O(1) | Each count is `O(n)`; the value range binary search takes about `log(range)` steps. |

## 7. Edge Cases & Common Mistakes

- Duplicates must be counted, so count `<= mid`, not `< mid`.
- Negative values work fine because binary search is on the value, not the index.
- `k = 1` should return the top-left value; `k = n*n` should return the bottom-right.
- The staircase must start at bottom-left; starting at top-right also works if mirrored.
- The count loop needs both `row >= 0` and `col < n` conditions.
- Returning `mid` directly can be wrong; return `lo` after the loop.
- Do not assume rows are globally sorted; only rows and columns individually are sorted.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Kth Smallest Element in a Sorted Matrix (heap)** - pop `k` times from a min-heap of row heads - `O(k log n)` and simpler to reason about.
- **Median in a Row-wise Sorted Matrix** - find the middle value - same staircase count with a different target.
- **Kth Smallest Pair Distance** - binary search the distance and count pairs - another "binary search on answer" problem.
- **Kth Smallest Prime Fraction** - binary search a fraction or use a heap - count fractions below a value.
- **Kth Largest Element in an Array** - use quickselect or a heap - no sorted matrix needed.
- **Merge K Sorted Lists** - heap of list heads - repeatedly take the smallest.
- **Search a 2D Matrix II** - rows and columns sorted - the same staircase walk finds a target in `O(n)`.
- **Reverse the problem:** find the k-th largest element - convert to the `(n*n - k + 1)`-th smallest.
- **Constraint change:** only rows sorted, columns not - binary search each row and sum counts.
- **Kth Smallest in a Multiplication Table** - value range binary search with a counting formula.

## 9. Quick Revision Notes

- Binary search the value, not an index.
- Range: `matrix[0][0]` to `matrix[n-1][n-1]`.
- Count `<= mid` in `O(n)` using a bottom-left staircase.
- If count `>= k`, the answer is at most `mid`.
- Return `lo` when `lo == hi`.
- Duplicates are counted naturally by `<=`.

## 10. Interview Tips

- Explain the staircase count with a small diagram; it is the key insight.
- Say why value binary search works: the count function is monotonic.
- Compare with the heap approach and state when each is better.
- Test negative values, a single element, and duplicates.
