# 08. Reverse Pairs

**Difficulty:** Hard | **Pattern:** Merge Sort (Divide and Conquer) | **One-line idea:** While merging two sorted halves, count pairs where a left value is more than twice a right value.

## 1. Problem (simple words)

You are given an array `nums`. Count the number of pairs `(i, j)` such that:
- `i < j`, and
- `nums[i] > 2 * nums[j]`.

Return the total count. These pairs are called "reverse pairs".

- Input: integer array `nums`.
- Output: an integer count.
- Constraint: `n` up to `5 * 10^4`; values can be negative and large. The count can exceed a 32-bit integer.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [1,3,2,3,1]
Output: 2
Explanation: The pairs are (3 at index 1, 1 at index 4) and (3 at index 3, 1 at index 4).
```

Example 2
```
Input:  nums = [2,4,3,5,1]
Output: 3
Explanation: Pairs are (2,1), (4,1) and (3,1) since 4>2, 6>2 and 5>2.
```

Example 3
```
Input:  nums = [1,2,3,4]
Output: 0
Explanation: No element is more than twice any later element.
```

## 3. Brute Force Idea

Use two nested loops and check every pair `(i, j)` with `i < j`. This is O(n^2) time and O(1) space. With `n = 5 * 10^4`, that is too slow.

## 4. Optimal Approach (step by step)

Pattern: **Merge sort with cross-pair counting**.

Idea: split the array into two halves, count inside each half recursively, then count cross pairs where the left index is in the left half and the right index is in the right half. Both halves are sorted, so counting is fast with two pointers.

Cross counting:
- For each `i` in the sorted left half, advance `j` while `left[i] > 2 * right[j]`.
- Since `left` is sorted ascending, the boundary `j` never moves backward. Add `j` to the answer.
- Then merge normally.

Why it works: sorting does not change the relative order inside halves for the purpose of pair counting at each level, and every pair is counted exactly once at the level where its two elements split.

Dry run on sample 1 `[1,3,2,3,1]`:
- Split `[1,3]` and `[2,3,1]`; recurse.
- Eventually the cross checks catch (3,1) from the second half and (3,1) from the first half, total 2.

Pseudo-code:
```
sort(arr):
  split into L, R
  count = sort(L) + sort(R)
  j = 0
  for x in L:
      while j < len(R) and x > 2*R[j]: j += 1
      count += j
  merge L and R
  return count
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

long long mergeSortCount(vector<int>& arr, int left, int right) {
    if (right - left <= 1) return 0;

    int mid = left + (right - left) / 2;
    long long count = mergeSortCount(arr, left, mid) + mergeSortCount(arr, mid, right);

    int j = mid;
    for (int i = left; i < mid; ++i) {
        while (j < right && static_cast<long long>(arr[i]) > 2LL * arr[j]) {
            ++j;
        }
        count += j - mid;
    }

    vector<int> merged;
    merged.reserve(right - left);
    int i = left;
    int k = mid;
    while (i < mid && k < right) {
        if (arr[i] <= arr[k]) {
            merged.push_back(arr[i++]);
        } else {
            merged.push_back(arr[k++]);
        }
    }
    while (i < mid) merged.push_back(arr[i++]);
    while (k < right) merged.push_back(arr[k++]);
    for (int idx = 0; idx < static_cast<int>(merged.size()); ++idx) {
        arr[left + idx] = merged[idx];
    }

    return count;
}

int reversePairs(vector<int> nums) {
    return static_cast<int>(mergeSortCount(nums, 0, static_cast<int>(nums.size())));
}

int main() {
    cout << reversePairs({1, 3, 2, 3, 1}) << "\n"; // 2
    cout << reversePairs({2, 4, 3, 5, 1}) << "\n"; // 3
    cout << reversePairs({1, 2, 3, 4}) << "\n";    // 0
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n log n) | Merge sort levels, linear counting at each level. |
| Space | O(n) | Temporary lists during merging. |

## 7. Edge Cases & Common Mistakes

- Empty or one element: answer is 0.
- Negative numbers: `2 * right[j]` may be very negative; the comparison still works.
- Use `>` (strict), not `>=`, because pairs need `nums[i] > 2*nums[j]`.
- Count cross pairs before merging, while halves are still sorted separately.
- Reset `j` for each merge level (it is local to the call).
- Use 64-bit arithmetic for `2 * nums[j]` to avoid overflow.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Count Inversions** - count `nums[i] > nums[j]` - same merge sort with a simpler condition.
- **Count of Smaller Numbers After Self** - per-index counts - merge sort with index tracking or BIT.
- **Count of Range Sum** - count subarray sums in a range - prefix sums plus BIT/merge sort.
- **K-th Smallest Pair Distance** - binary search on distance plus two-pointer counting.
- **Maximum Number of Pairs with Difference <= K** - sorting plus two pointers.
- **Reverse the problem: given pair count, reconstruct an array** - build an increasing array to control inversions.
- **Count Pairs with Sum Less Than K** - sort and two pointers - different relation.
- **Number of Pairs Satisfying Inequality** - variations of the `2*x` condition - adjust the comparison.
- **Sort an Array** - the merge sort base used here - O(n log n) stable sort.

## 9. Quick Revision Notes

- Merge sort divides, counts cross pairs, then merges.
- Cross count: for each left value, move a right pointer while `value > 2*right[j]`.
- Add `j` (number of valid right values) to the total.
- Count before merging (while each half is sorted).
- Strict inequality `>` is essential.
- O(n log n) time, O(n) space.

## 10. Interview Tips

- Explain why sorting each half makes counting efficient.
- Emphasize that every pair is counted exactly once at its split level.
- Mention the brute force O(n^2) and why it fails.
- Be careful with the difference between inversion count and reverse pair count (`2*` factor).
