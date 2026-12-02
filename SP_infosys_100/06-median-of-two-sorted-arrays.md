# 06. Median of Two Sorted Arrays

**Difficulty:** Hard | **Pattern:** Binary Search on Partition | **One-line idea:** Split both arrays so the left half holds exactly half the elements and every left value is <= every right value.

## 1. Problem (simple words)

You are given two sorted arrays `nums1` and `nums2`. Find the median of the combined sorted array.

- Input: two sorted arrays (one may be empty).
- Output: the median as a float. If the total length is even, average the two middle values.
- Constraint: total length up to `10^5`. Required time is O(log(min(n, m))).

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
Explanation: The median of a single element is the element.
```

## 3. Brute Force Idea

Merge the two arrays and then pick the middle element(s). Merging costs O(n+m) time and O(n+m) space. It is correct but does not meet the O(log) requirement.

## 4. Optimal Approach (step by step)

Pattern: **Binary search on the partition point** of the smaller array.

Idea: Let the left half have `(n+m+1)//2` elements. Choose `i` elements from `nums1` and `j = half - i` from `nums2`. A valid split satisfies:
- `nums1[i-1] <= nums2[j]`
- `nums2[j-1] <= nums1[i]`

We binary search `i` in `0..n`.

Steps:
- Ensure `nums1` is the smaller array (swap if needed).
- `lo = 0`, `hi = n`, `half = (n + m + 1) // 2`.
- `i = (lo + hi) // 2`, `j = half - i`.
- Use sentinels: -infinity for out-of-range left, +infinity for out-of-range right.
- If `nums1[i-1] > nums2[j]`, move `hi = i - 1`.
- Else if `nums2[j-1] > nums1[i]`, move `lo = i + 1`.
- Else split is valid. For odd total, median is `max(left1, left2)`. For even, average of max-left and min-right.

Dry run on sample 2: n=2, m=2, half=2. i=1, j=1. left1=1, left2=3, right1=2, right2=4. Check: 1<=4 yes, 3<=2 no -> lo=2. i=2, j=0. left1=2, left2=-inf, right1=inf, right2=3. 2<=3 yes, -inf<=inf yes. Median = (max(2,-inf)+min(inf,3))/2 = (2+3)/2 = 2.5.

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

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(log(min(n, m))) | Binary search on the smaller array. |
| Space | O(1) | Only pointers and a few variables. |

## 7. Edge Cases & Common Mistakes

- One array empty: binary search still works with sentinels.
- Total length odd vs even changes the final formula.
- Always binary search the smaller array to keep `j` valid.
- Out-of-range indices must use sentinels, not direct access.
- Return a float; integer division would be wrong for even length.
- Ensure the arrays are actually sorted.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Median of a Stream** - numbers arrive over time - use two heaps (max-heap left, min-heap right).
- **Kth Element of Two Sorted Arrays** - same partition idea but return the kth value.
- **Find K-th Smallest in Sorted Matrix** - binary search on value - different technique.
- **Median of Two Sorted Arrays with Different Sizes** - same code; pick smaller to search.
- **Reverse the problem: build arrays with a given median** - place about half values below it - count-based construction.
- **Merge Two Sorted Arrays** - linear two-pointer merge - simpler but O(n+m).
- **Intersection of Two Sorted Arrays** - two pointers moving by comparison.
- **Kth Smallest Sum of Two Sorted Arrays** - heap or binary search on value.
- **Median from Data Stream with deletions** - needs balanced trees or lazy heaps.

## 9. Quick Revision Notes

- Always binary search the smaller array.
- `half = (n + m + 1) // 2`.
- Valid split: `left1 <= right2` and `left2 <= right1`.
- Odd: `max(left1, left2)`. Even: average of max-left and min-right.
- Sentinels handle boundaries cleanly.

## 10. Interview Tips

- Draw the two partitions and label left/right parts.
- Explain why the left half size is fixed at `(n+m+1)//2`.
- Handle the empty-array case explicitly in explanation.
- This is a classic; interviewers expect O(log(min(n,m))).
