# 18. Kth Smallest Element in a Sorted Matrix

**Difficulty:** Medium | **Pattern:** Binary Search on Value + Staircase Counting | **One-line idea:** Guess a value, count how many matrix numbers are <= that value, and move the guess until count reaches k.

## 1. Problem (simple words)

We have an `n x n` matrix. Every row is sorted from small to big. Every column is also sorted from small to big. We want the `k`-th smallest number in the whole matrix.

**Real-life example:** Imagine books sorted by height in each row of a shelf and also sorted in each column. You want the 8th shortest book overall without taking all books out and sorting everything again.

**What we need to return:** The value of the k-th smallest element.

**Input/constraints in plain words:**
- `matrix` is `n x n`.
- Each row is sorted.
- Each column is sorted.
- `k` is between 1 and `n*n`.
- Values can be negative.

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

Put all `n*n` numbers into one list, sort the list, and pick index `k-1`. This is easy, but it does not use the sorted row/column property. Another way is a min-heap (a structure that always gives smallest item first), which is good when `k` is small.

## 4. Optimal Approach (step by step)

### The simple idea

The answer is between smallest value (`top-left`) and largest value (`bottom-right`). Guess a middle value `mid`. Count how many numbers in matrix are <= `mid`. If count is at least `k`, answer is `mid` or smaller. If count is less than `k`, answer is bigger. Counting is fast because rows and columns are sorted.

### Real-life analogy

You guess a height limit and ask: "How many books are this height or shorter?" If too many, your guess is high. If too few, your guess is low. You keep guessing in the middle.

### Step-by-step procedure

1. **Set value range.** `lo = matrix[0][0]`, `hi = matrix[n-1][n-1]`.
2. **Guess mid.** `mid = (lo+hi)/2`.
3. **Count numbers <= mid.** Start at bottom-left corner. If current value <= mid, all values above it in same column are also <= mid, so add `row+1` and move right. If current value > mid, move up.
4. **Binary search decision.** If count >= k, set `hi = mid`. Else set `lo = mid + 1`.
5. **Stop when lo==hi.** Return `lo`.

### Small example: see data change

Example 1, `k=8`

| Step | lo | hi | mid | Count of numbers <= mid | Decision | New range |
|------|----|----|-----|--------------------------|----------|-----------|
| 1 | 1 | 15 | 8 | 3 | too few | lo=9 |
| 2 | 9 | 15 | 12 | 6 | too few | lo=13 |
| 3 | 13 | 15 | 14 | 8 | enough | hi=14 |
| 4 | 13 | 14 | 13 | 8 | enough | hi=13 |
| 5 | 13 | 13 | - | - | stop | answer=13 |

### Pseudo-code

```text
lo = matrix[0][0]
hi = matrix[n-1][n-1]

while lo < hi:
    mid = (lo + hi) / 2
    if countLessEqual(mid) >= k:
        hi = mid
    else:
        lo = mid + 1

return lo

function countLessEqual(mid):
    row = n-1, col = 0, count = 0
    while row >= 0 and col < n:
        if matrix[row][col] <= mid:
            count += row + 1
            col++
        else:
            row--
    return count
```

### Why this is easy to remember

- Binary search on value, not index.
- Bottom-left staircase walk counts fast.
- `count >= k` means go left/down in value range.
- `count < k` means go right/up in value range.
- Answer is first value with enough count.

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

| Time | Space | Why |
|------|-------|-----|
| O(n * log(max-min)) | O(1) | Each count walks at most `2n` steps. Binary search on value range takes `log(max-min)` steps. |

## 7. Edge Cases & Common Mistakes

- Duplicates must be counted; use `<= mid`.
- Values can be negative.
- `k==1` is top-left, `k==n*n` is bottom-right.
- Start counting from bottom-left or top-right correctly.
- Return `lo`, not `mid`.
- Do not assume whole matrix is globally sorted except row/column rules.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Kth Smallest Element in a Sorted Matrix (heap)** - min-heap, good for small k.
- **Median in a Row-wise Sorted Matrix** - similar value binary search with row counts.
- **Kth Smallest Pair Distance** - binary search value + count pairs.
- **Kth Smallest Prime Fraction** - value/heap search.
- **Kth Largest Element in an Array** - quickselect or heap.
- **Merge K Sorted Lists** - heap of heads.
- **Search a 2D Matrix II** - same staircase walk for target search.
- **Reverse the problem:** k-th largest becomes `(n*n-k+1)`-th smallest.
- **Constraint change:** only rows sorted means count row by row with binary search.
- **Kth Smallest in a Multiplication Table** - value binary search + counting.

## 9. Quick Revision Notes

- Guess value, count how many <= value.
- Use bottom-left staircase for fast count.
- `count >= k` means answer not bigger than mid.
- `count < k` means answer bigger.
- Works with duplicates and negatives.
- Time depends on value range.

## 10. Interview Tips

- Explain why value binary search is valid: count never goes down when mid increases.
- Draw the staircase movement.
- Compare with heap approach.
- Test duplicates and negative numbers.
