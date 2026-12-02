# 12. Max Sum of Rectangle No Larger Than K

**Difficulty:** Hard | **Pattern:** 2D Prefix Sum + Binary Search on Prefixes | **One-line idea:** Fix two columns, turn rows into one number each, then find the best group sum not bigger than K.

## 1. Problem (simple words)

We have a grid of numbers. We want to pick any rectangle inside it. The sum of numbers in that rectangle should be as big as possible, but it must not be more than `k`.

**Real-life example:** You have a budget `k` for buying items arranged in a grid display. You want the most value possible without going over your budget.

**What we need to return:** The best rectangle sum that is `<= k`.

**Input/constraints in plain words:**
- `matrix` is a 2D grid with `m` rows and `n` columns.
- `k` is the limit.
- Grid size is small enough for column-pair tricks (`m,n <= 100` in common versions).
- Numbers can be negative.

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

Try every possible rectangle by choosing top, bottom, left, and right. Calculate its sum and keep the best one that is not more than `k`. This checks too many rectangles and becomes slow.

## 4. Optimal Approach (step by step)

### The simple idea

If we fix left and right column, each row becomes one number: the sum of that row between those columns. Now the 2D problem becomes a 1D problem: find the best continuous sum not more than `k`. For the 1D problem, we use running sums and a sorted set (a container that keeps numbers in order) to quickly find a good previous running sum.

### Real-life analogy

Imagine squeezing many columns into one vertical strip total for each row. Then you only look up and down that strip to find the best part under budget.

### Step-by-step procedure

1. **Fix left column.** Start from column 0, then 1, and so on.
2. **Expand right column.** For each new right column, add values of that column into `rowSum` for every row. Now `rowSum[r]` is total of row `r` between left and right.
3. **Solve 1D problem.** For this `rowSum` array, find maximum subarray sum `<= k`.
4. **1D trick:** Keep `cur` as running sum. We want previous prefix `prev` such that `cur - prev <= k`, which means `prev >= cur-k`. Use `lower_bound` (find first number not smaller than target) in a sorted set.
5. **Update answer.** If found, `cur-prev` is a candidate. Insert `cur` into set.
6. **Repeat for all column pairs.** Keep the best answer.

### Small example: see data change

Matrix `[[1,0,1],[0,-2,3]]`, `k=2`

| Left..Right | rowSum by rows | Best 1D sum <= 2 | Why |
|--------------|----------------|------------------|-----|
| 0..0 | [1,0] | 1 | best is 1 |
| 0..1 | [1,-2] | 1 | 1 is still best |
| 0..2 | [2,1] | 2 | whole strip gives 2 |
| 1..1 | [0,-2] | 0 | 0 is under limit |
| 1..2 | [1,1] | 2 | bottom row strip gives 2 |
| 2..2 | [1,3] | 1 | 1 is best under 2 |

Final answer is `2`.

### Pseudo-code

```text
best = very small
for left from 0 to cols-1:
    rowSum = array of zeros for each row
    for right from left to cols-1:
        for each row r:
            rowSum[r] += matrix[r][right]
        best = max(best, bestSubarrayNoMoreThanK(rowSum, k))
return best

function bestSubarrayNoMoreThanK(arr, k):
    set = {0}
    cur = 0
    ans = very small
    for x in arr:
        cur += x
        find smallest value in set >= cur-k
        if found: ans = max(ans, cur-found)
        insert cur into set
    return ans
```

### Why this is easy to remember

- Fix columns to reduce 2D to 1D.
- In 1D, running sum minus old running sum gives group sum.
- Need old sum close from below: `prev >= cur-k`.
- Sorted set helps find that old sum quickly.
- Start set with `0` for groups starting at first row.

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

| Time | Space | Why |
|------|-------|-----|
| O(cols^2 * rows * log rows) | O(rows) | We try all column pairs, scan rows, and for each row do a sorted-set search/insert. The row sum array and set use row-sized space. |

## 7. Edge Cases & Common Mistakes

- All numbers can be bigger than `k`, so answer may be negative.
- `k` can be negative.
- Always insert `0` in the prefix set.
- Use `lower_bound(cur-k)`, not `upper_bound`.
- Do not forget to update `rowSum` when right column moves.
- Empty matrix should be handled.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Maximum Subarray** - 1D, no `k` limit - Kadane's algorithm.
- **Maximum Sum of Subarray <= K (1D)** - the inner problem used here.
- **Subarray Sum Equals K (count)** - exact sum count with hash map.
- **Number of Submatrices That Sum to Target** - count rectangles with exact sum.
- **Maximum Sum Rectangle (no K limit)** - fix columns + Kadane.
- **Submatrix Sum Queries** - many queries, use 2D prefix sums.
- **Count Submatrices with All Ones** - different goal, histogram/stack.
- **Reverse the problem:** smallest sum `>= k` changes the bound direction.
- **Constraint change:** if all values non-negative, sliding window may work.
- **Minimum area rectangle with sum >= k** - track area instead of sum.

## 9. Quick Revision Notes

- Fix left and right columns.
- Convert rows between them into one 1D array.
- In 1D, find `prev >= cur-k`.
- Use sorted set and `lower_bound`.
- Keep best answer as `INT_MIN`.
- Include `0` before starting.

## 10. Interview Tips

- Explain the 2D-to-1D reduction clearly.
- Write the 1D helper as a separate function in your mind/code.
- Mention why sorted set is needed because numbers can be negative.
- Test negative `k` and all values above `k`.
