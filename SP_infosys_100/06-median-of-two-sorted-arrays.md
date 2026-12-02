# 06. Median of Two Sorted Arrays

**Difficulty:** Hard | **Pattern:** Binary Search on Partition | **One-line idea:** Split both arrays so the left half holds exactly half the elements and every left value is <= every right value.

## 1. Problem (simple words)

You have two lists of numbers, and both lists are already sorted from small to big. Imagine putting all numbers together in sorted order. The median is the middle value. If there are two middle values, the median is their average.

**Real-life example:** Imagine two already sorted stacks of test papers by score. You want the middle score overall without making one big merged stack.

**What we need to return:** The median value as a number (it can be a decimal like 2.5).

**Input/constraints in plain words:**
- `nums1` and `nums2` are sorted arrays.
- One array can be empty, but not both.
- Total size can be large.
- The fast solution runs in O(log(min(n, m))) time, which means it quickly cuts the search space in half.

## 2. Sample Input / Output

Example 1
```
Input:  nums1 = [1,3], nums2 = [2]
Output: 2.0
Explanation: Combined = [1,2,3], middle value is 2.
```

Example 2
```
Input:  nums1 = [1,2], nums2 = [3,4]
Output: 2.5
Explanation: Combined = [1,2,3,4], median = (2+3)/2 = 2.5.
```

Example 3
```
Input:  nums1 = [], nums2 = [1]
Output: 1.0
Explanation: The median of a single element is that element.
```

## 3. Brute Force Idea

Merge both sorted arrays into one sorted array, then pick the middle. This is correct and easy, but it takes O(n+m) time and extra space. The optimal version avoids building the full merged array.

## 4. Optimal Approach (step by step)

### The simple idea

Instead of merging, we choose a cut in both arrays. The cut makes a left half and right half of the combined data. If the left half has the right number of elements and every value on the left is <= every value on the right, we found the correct middle.

### Real-life analogy

Imagine splitting two sorted piles of cards into a left pile and right pile so that all left cards are smaller or equal to all right cards, and the left pile has exactly half the total cards. The middle card(s) are at the border of that split.

### Step-by-step procedure

1. Make sure `nums1` is the smaller array. We search on the smaller array to keep things safe and fast.
2. Let `n = len(nums1)`, `m = len(nums2)`, and `half = (n + m + 1) / 2`.
3. Try a cut `i` in `nums1` (from 0 to n). Then `j = half - i` is the cut in `nums2`.
4. Take four border values:
   - `left1 = nums1[i-1]` or very small if `i == 0`
   - `right1 = nums1[i]` or very large if `i == n`
   - `left2 = nums2[j-1]` or very small if `j == 0`
   - `right2 = nums2[j]` or very large if `j == m`
5. If `left1 <= right2` and `left2 <= right1`, the split is correct.
   - If total is odd, median is `max(left1, left2)`.
   - If total is even, median is `(max(left1, left2) + min(right1, right2)) / 2`.
6. If `left1 > right2`, we took too many elements from `nums1`, so move cut left (`hi = i - 1`).
7. If `left2 > right1`, we took too few from `nums1`, so move cut right (`lo = i + 1`).

### Small example: see data change

Sample: `nums1 = [1,2]`, `nums2 = [3,4]`, total 4, half 2

| Try | i (cut in nums1) | j (cut in nums2) | left1,right1,left2,right2 | Check | What happened |
|-----|------------------|------------------|---------------------------|-------|----------------|
| 1 | 1 | 1 | 1,2,3,4 | left2 > right1 (3 > 2) | Too few from nums1. Move right. |
| 2 | 2 | 0 | 2,+INF,-INF,3 | both OK | Median = (max(2,-INF)+min(+INF,3))/2 = 2.5 |

### Pseudo-code

```text
if nums1 longer than nums2: swap

lo = 0, hi = len(nums1)
half = (len(nums1)+len(nums2)+1) / 2

while lo <= hi:
    i = cut in nums1
    j = half - i

    left1 = nums1[i-1] or -INF
    right1 = nums1[i] or +INF
    left2 = nums2[j-1] or -INF
    right2 = nums2[j] or +INF

    if left1 <= right2 and left2 <= right1:
        if total odd: return max(left1, left2)
        return (max(left1,left2) + min(right1,right2)) / 2
    else if left1 > right2:
        hi = i - 1
    else:
        lo = i + 1
```

### Why this is easy to remember

- Do not merge; find the correct cut.
- Left half must have exactly `half` elements.
- Check only the border values around the cut.
- If left1 is too big, move cut left. If left2 is too big, move cut right.
- Odd total takes max-left; even total averages max-left and min-right.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

double findMedianSortedArrays(vector<int> nums1, vector<int> nums2) {
    if (nums1.size() > nums2.size()) {
        swap(nums1, nums2);
    }

    int n = static_cast<int>(nums1.size());
    int m = static_cast<int>(nums2.size());
    int half = (n + m + 1) / 2;
    int lo = 0;
    int hi = n;

    while (lo <= hi) {
        int i = (lo + hi) / 2;
        int j = half - i;

        int left1 = (i > 0) ? nums1[i - 1] : INT_MIN;
        int right1 = (i < n) ? nums1[i] : INT_MAX;
        int left2 = (j > 0) ? nums2[j - 1] : INT_MIN;
        int right2 = (j < m) ? nums2[j] : INT_MAX;

        if (left1 <= right2 && left2 <= right1) {
            if ((n + m) % 2 == 1) {
                return static_cast<double>(max(left1, left2));
            }
            return (max(left1, left2) + min(right1, right2)) / 2.0;
        } else if (left1 > right2) {
            hi = i - 1;
        } else {
            lo = i + 1;
        }
    }

    throw runtime_error("Input arrays are not sorted");
}

int main() {
    cout << fixed << setprecision(1);
    cout << findMedianSortedArrays({1, 3}, {2}) << "\n";    // 2.0
    cout << findMedianSortedArrays({1, 2}, {3, 4}) << "\n"; // 2.5
    cout << findMedianSortedArrays({}, {1}) << "\n";        // 1.0
    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | O(log(min(n, m))) | We binary search (cut the choices in half each time) on the smaller array. |
| Space | O(1) | We only store a few border values and indexes. |

## 7. Edge Cases & Common Mistakes

- One array is empty: the median comes from the other array.
- Total length odd vs even: use the correct formula.
- Always search on the smaller array to keep `j` valid.
- Use very small/very large values for cuts at the edges.
- Return a decimal for even total; integer division gives the wrong answer.
- The input arrays must already be sorted.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Median of a Stream** - numbers arrive over time - use two heaps (structures that quickly give smallest/largest).
- **Kth Element of Two Sorted Arrays** - same partition idea but return the kth value.
- **Find K-th Smallest in Sorted Matrix** - binary search on value - different technique.
- **Median of Two Sorted Arrays with Different Sizes** - same code; pick smaller to search.
- **Reverse the problem: build arrays with a given median** - place about half values below it - count-based construction.
- **Merge Two Sorted Arrays** - linear two-pointer merge - simpler but O(n+m).
- **Intersection of Two Sorted Arrays** - two pointers moving by comparison.
- **Kth Smallest Sum of Two Sorted Arrays** - heap or binary search on value.
- **Median from Data Stream with deletions** - needs balanced trees or lazy heaps.

## 9. Quick Revision Notes

- Binary search on the smaller array.
- `half = (n + m + 1) / 2`.
- Good cut: `left1 <= right2` and `left2 <= right1`.
- Odd: `max(left1,left2)`. Even: average of max-left and min-right.
- Use edge sentinels for clean code.

## 10. Interview Tips

- Draw the cut and label left1, right1, left2, right2.
- Explain why merging is easy but not optimal.
- State clearly why you search the smaller array.
- Practice the odd/even formula; it is a common bug.
