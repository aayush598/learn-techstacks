# 20. Median in a Row-wise Sorted Matrix

**Difficulty:** Hard | **Pattern:** Binary Search on Value + Binary Search per Row | **One-line idea:** Guess a value, count how many numbers in all rows are <= that value, and find the middle one.

## 1. Problem (simple words)

We have a matrix where each row is sorted from small to big. The columns are not fully sorted like problem 18. We want the median, which means the middle value when all numbers are seen in sorted order.

**Real-life example:** You have several sorted lists of test scores from different classes. You want the middle score overall without merging all lists into one big list.

**What we need to return:** The median value.

**Input/constraints in plain words:**
- Matrix has `R` rows and `C` columns.
- Each row is sorted.
- Total number of elements is usually odd, so one middle value exists.
- Values can be negative.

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

Take all `R*C` values, put them in one array, sort it, and return middle element. This is simple and works for small matrices, but it does extra work and uses extra memory.

## 4. Optimal Approach (step by step)

### The simple idea

The median is the value at position `need = (R*C)/2 + 1` in sorted order. Guess a value `mid`. Count how many numbers in the whole matrix are <= `mid`. Since each row is sorted, we can count in each row quickly using `upper_bound` (find first position greater than `mid`). If total count is at least `need`, median is `mid` or smaller. Otherwise bigger.

### Real-life analogy

You guess a score and ask every class: "How many students scored <= this?" Add them up. If enough students, your guess is high enough. If not, guess higher.

### Step-by-step procedure

1. **Find needed position.** `need = (R*C)/2 + 1`.
2. **Set value range.** `lo` is smallest of first elements in rows, `hi` is largest of last elements in rows.
3. **Guess mid.** 
4. **Count <= mid in every row.** For each row, `upper_bound` gives how many elements are <= mid. Add all row counts.
5. **Binary search decision.** If count >= need, `hi = mid`. Else `lo = mid + 1`.
6. **Return `lo`.**

### Small example: see data change

Example 1, `need=5`

| Step | lo | hi | mid | Row counts <= mid | Total count | Decision | New range |
|------|----|----|-----|-------------------|-------------|----------|-----------|
| 1 | 1 | 9 | 5 | [3,1,1] | 5 | enough | hi=5 |
| 2 | 1 | 5 | 3 | [2,1,1] | 4 | too few | lo=4 |
| 3 | 4 | 5 | 4 | [2,1,1] | 4 | too few | lo=5 |
| 4 | 5 | 5 | - | - | - | stop | answer=5 |

### Pseudo-code

```text
need = (R*C)/2 + 1
lo = min of row first elements
hi = max of row last elements

while lo < hi:
    mid = (lo + hi) / 2
    count = 0
    for each row:
        count += number of elements <= mid in row

    if count >= need:
        hi = mid
    else:
        lo = mid + 1

return lo
```

### Why this is easy to remember

- Median means middle position.
- Binary search on value range.
- Each row is sorted, so use upper_bound.
- Count enough means go lower.
- Count too small means go higher.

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

| Time | Space | Why |
|------|-------|-----|
| O(R * log C * log(max-min)) | O(1) | For each guessed value, we do `upper_bound` in every row (`log C`). Value binary search adds `log(max-min)`. |

## 7. Edge Cases & Common Mistakes

- Matrix total size is usually odd; if even, define which middle to return.
- `lo` should come from row first elements, `hi` from row last elements.
- Use `upper_bound` for `<= mid`.
- Do not confuse with problem 18 where columns are also sorted.
- Negative numbers are possible.
- Return `lo` when search ends.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Kth Smallest Element in a Sorted Matrix** - rows and columns sorted - staircase count is faster.
- **Median in a Row-wise Sorted Matrix** - this problem.
- **Median of Two Sorted Arrays** - binary search partition.
- **Kth Smallest Pair Distance** - value binary search + counting.
- **Find Kth Smallest Sum of a Matrix with Sorted Rows** - heap/value search.
- **Median of a Data Stream** - two heaps.
- **Kth Largest Element in an Array** - quickselect/heap.
- **Reverse the problem:** k-th largest uses converted position.
- **Constraint change:** if columns also sorted, use staircase method.
- **Constraint change:** even count means average or lower/upper middle depending on problem.

## 9. Quick Revision Notes

- `need = (R*C)/2 + 1`.
- Binary search on value range.
- Count per row using `upper_bound`.
- `count >= need` => go lower.
- `count < need` => go higher.
- Works when only rows are sorted.

## 10. Interview Tips

- Say clearly: rows sorted, columns not necessarily sorted.
- Explain why `upper_bound` counts elements <= mid.
- Mention the odd total size assumption.
- Test one row and negative values.
