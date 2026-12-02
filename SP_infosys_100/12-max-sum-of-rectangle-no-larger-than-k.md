# 12. Max Sum of Rectangle No Larger Than K

**Difficulty:** Hard | **Pattern:** 2D Prefix Sum + Binary Search on Prefixes | **One-line idea:** Fix two columns, turn the rectangle into a 1D array, and find the best subarray sum not greater than K.

## 1. Problem (simple words)

You are given an `m x n` matrix of integers and an integer `k`.
Find a **rectangle** (any submatrix) whose sum is **as large as possible but not more than k**.
Return that maximum sum.

Input: a matrix `matrix` and an integer `k`.
Output: one integer, the best rectangle sum `<= k`.

Constraints: `1 <= m, n <= 100`, values can be negative, and `k` can be negative too.

## 2. Sample Input / Output

Example 1:
```
Input: matrix = [[1, 0, 1], [0, -2, 3]], k = 2
Output: 2
Explanation: The rectangle [[0, 1], [-2, 3]] sums to 2, which is the best not above 2.
```

Example 2:
```
Input: matrix = [[2, 2, -1]], k = 3
Output: 3
Explanation: The whole row sums to 2 + 2 - 1 = 3, which equals k and is the best.
```

Example 3:
```
Input: matrix = [[1, -1], [-1, 1]], k = 0
Output: 0
Explanation: The rectangle [1, -1] sums to 0, which equals k.
```

## 3. Brute Force Idea

Pick a top row, a bottom row, a left column, and a right column.
Sum that rectangle with a prefix-sum table and update the answer.
There are `O(m^2 * n^2)` rectangles, which is far too slow for `100 x 100`.

## 4. Optimal Approach (step by step)

Name: **Fix columns + 1D prefix sums + binary search**.

Key trick: if the left and right columns are fixed, each row becomes a single number
(the sum of that row between those columns). Then the problem becomes:
find the maximum subarray sum `<= k` in this 1D array.

For a 1D array:
- Keep a sorted structure of prefix sums seen so far (start with `{0}`).
- Let `cur` be the running prefix sum.
- We need `cur - prev <= k`, that is `prev >= cur - k`.
- Use `lower_bound` to find the smallest `prev` that is `>= cur - k`.
- If it exists, `cur - prev` is a valid candidate.
- Insert `cur` into the sorted structure.

Repeat this for every pair of columns and take the best candidate.

Dry run on sample 1, `k = 2`:

| Fixed cols | Row sums | Best candidate |
|------------|----------|----------------|
| 0..0 | [1, 0] | 1 |
| 0..1 | [1, -2] | 1 |
| 0..2 | [2, 1] | 2 |
| 1..2 | [1, 1] | 2 |

Best overall is `2`.

Pseudo-code:
```
for left in range(cols):
    row_sum = [0]*rows
    for right in range(left, cols):
        for r in rows: row_sum[r] += matrix[r][right]
        best = max(best, best_subarray_leq_k(row_sum, k))
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int maxSumSubarrayNoMoreThanK(const vector<int>& arr, int k) {
    set<int> prefixes;
    prefixes.insert(0);
    int cur = 0;
    int best = INT_MIN;

    for (int x : arr) {
        cur += x;
        auto it = prefixes.lower_bound(cur - k);
        if (it != prefixes.end()) {
            best = max(best, cur - *it);
        }
        prefixes.insert(cur);
    }
    return best;
}

int maxSumRectangle(const vector<vector<int>>& matrix, int k) {
    if (matrix.empty() || matrix[0].empty()) return 0;
    int rows = static_cast<int>(matrix.size());
    int cols = static_cast<int>(matrix[0].size());
    int best = INT_MIN;

    for (int left = 0; left < cols; ++left) {
        vector<int> rowSum(rows, 0);
        for (int right = left; right < cols; ++right) {
            for (int r = 0; r < rows; ++r) {
                rowSum[r] += matrix[r][right];
            }
            best = max(best, maxSumSubarrayNoMoreThanK(rowSum, k));
        }
    }

    return best;
}

int main() {
    cout << maxSumRectangle({{1, 0, 1}, {0, -2, 3}}, 2) << "\n"; // 2
    cout << maxSumRectangle({{2, 2, -1}}, 3) << "\n";            // 3
    cout << maxSumRectangle({{1, -1}, {-1, 1}}, 0) << "\n";      // 0
    return 0;
}
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(cols^2 * rows * log rows) | O(rows) | For each column pair we scan rows and do a binary search plus insert. |

If `cols > rows`, transpose the matrix first so the squared loop runs on the smaller side.

## 7. Edge Cases & Common Mistakes

- All elements bigger than `k`: the best answer can be negative; do not force `0`.
- `k` negative: still valid; `lower_bound` handles it.
- Empty matrix: return `0` or handle separately as the problem requires.
- Transposing helps performance but must be done carefully.
- The prefix structure must start with `0` so a rectangle starting at the first column works.
- Use `lower_bound`, not `upper_bound`, because equal prefix sums are allowed.
- In C++, `set` insert/find is `O(log n)`, which is efficient enough here.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Maximum Subarray** - 1D, no upper bound - Kadane's algorithm in `O(n)`.
- **Maximum Sum of Subarray <= K (1D)** - the inner subproblem of this question - sorted prefix sums plus binary search.
- **Subarray Sum Equals K (count)** - count exact sums - hash map of prefix frequencies.
- **Number of Submatrices That Sum to Target** - count rectangles with an exact sum - fix columns and use a hash map on row prefixes.
- **Maximum Sum Rectangle (no K limit)** - drop the upper bound - fix columns and run Kadane.
- **Submatrix Sum Queries** - many range queries - build a 2D prefix-sum table.
- **Count Submatrices with All Ones** - different objective - histogram plus monotonic stack.
- **Reverse the problem:** find the smallest sum `>= k` - use `lower_bound` in the other direction.
- **Constraint change:** if all values are non-negative, sliding windows become possible.
- **Minimum area rectangle with sum >= k** - track area instead of maximum sum.

## 9. Quick Revision Notes

- Reduce 2D to 1D by fixing left and right columns.
- 1D goal: max `cur - prev <= k`, so find `prev >= cur - k`.
- Use a sorted prefix structure plus `lower_bound`.
- Always include `0` in the prefix structure.
- Answer can be negative, so start with `INT_MIN`.
- Transpose when `columns > rows` for speed.

## 10. Interview Tips

- Explain the column-fixing trick first; it is the heart of the solution.
- Write the 1D helper carefully, then wrap it in the column loops.
- Mention the complexity and the transpose optimization.
- Test with negative `k` and with all values larger than `k`.
