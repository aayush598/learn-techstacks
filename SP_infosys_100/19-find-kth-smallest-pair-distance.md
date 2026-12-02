# 19. Find K-th Smallest Pair Distance

**Difficulty:** Hard | **Pattern:** Binary Search on the Answer + Two-Pointer Counting | **One-line idea:** Guess a distance, count how many pairs are within it, and binary search for the smallest distance that has at least `k` pairs.

## 1. Problem (simple words)

You are given an integer array `nums`.
For every pair of indices `i < j`, define the distance as `|nums[i] - nums[j]|`.
Consider all pair distances, sort them, and return the **k-th smallest** distance (1-indexed).

Input: `nums` and an integer `k`.
Output: one integer, the k-th smallest pair distance.

Constraints: `2 <= n <= 10^4`, `0 <= nums[i] <= 10^6`, and `1 <= k <= n*(n-1)/2`.

## 2. Sample Input / Output

Example 1:
```
Input: nums = [1, 3, 1], k = 1
Output: 0
Explanation: Pair distances are 0, 2, 2. The 1st smallest is 0.
```

Example 2:
```
Input: nums = [1, 1, 1], k = 2
Output: 0
Explanation: All three pairs have distance 0.
```

Example 3:
```
Input: nums = [1, 6, 1], k = 3
Output: 5
Explanation: Pair distances are 0, 5, 5. The 3rd smallest is 5.
```

## 3. Brute Force Idea

Generate all `n*(n-1)/2` pair distances, store them, sort, and pick index `k - 1`.
Time is `O(n^2 log n)` and space is `O(n^2)`.
For `n = 10^4` this is too slow and uses too much memory.

## 4. Optimal Approach (step by step)

Name: **Binary search on the answer + two pointers** (the shared pattern with
Split Array Largest Sum, Aggressive Cows, Painter's Partition, Allocate Books,
and Minimize Max Distance to Gas Station).

The k-th smallest distance lies between `0` and `max(nums) - min(nums)`.
For a guessed distance `d`, count how many pairs have distance `<= d`.
If that count is at least `k`, then the answer is `<= d`; otherwise it is larger.
This gives a monotonic check suitable for binary search.

Counting pairs with distance `<= d`:
1. Sort `nums`. Sorting does not change any pair distance.
2. Use two pointers `left` and `right`.
3. For each `right`, move `left` forward while `nums[right] - nums[left] > d`.
4. Then all indices from `left` to `right - 1` form valid pairs with `right`,
   so add `right - left` to the count.

Because the array is sorted, the difference grows with the index, so `left` only
moves forward. Each check is `O(n)`.

Binary search:
- `lo = 0`, `hi = nums.back() - nums.front()` after sorting.
- While `lo < hi`, `mid = (lo + hi) // 2`.
- If `count(mid) >= k`, set `hi = mid`; else `lo = mid + 1`.
- Return `lo`.

Dry run on sample 3, `nums = [1,1,6]`, `k = 3`:

| mid | pairs with distance <= mid | >= 3? | Range |
|-----|----------------------------|-------|-------|
| 2 | 1 (the pair 1,1) | No | lo=3 |
| 4 | 1 | No | lo=5 |
| 5 | 3 | Yes | hi=5 |

Answer `5`.

Pseudo-code:
```
sort(nums)
lo, hi = 0, nums[-1] - nums[0]
while lo < hi:
    mid = (lo + hi) // 2
    if count_pairs(mid) >= k: hi = mid
    else: lo = mid + 1
return lo
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

long long countPairs(const vector<int>& nums, int limit) {
    long long count = 0;
    int left = 0;
    for (int right = 0; right < static_cast<int>(nums.size()); ++right) {
        while (nums[right] - nums[left] > limit) {
            ++left;
        }
        count += right - left;
    }
    return count;
}

int kthSmallestPairDistance(vector<int> nums, int k) {
    sort(nums.begin(), nums.end());
    int lo = 0;
    int hi = nums.back() - nums.front();

    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (countPairs(nums, mid) >= k) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }

    return lo;
}

int main() {
    cout << kthSmallestPairDistance({1, 3, 1}, 1) << "\n"; // 0
    cout << kthSmallestPairDistance({1, 1, 1}, 2) << "\n"; // 0
    cout << kthSmallestPairDistance({1, 6, 1}, 3) << "\n"; // 5
    return 0;
}
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n log n + n log D) | O(1) extra | Sort once; each count is `O(n)` and the value range `D` needs `log D` steps. |

## 7. Edge Cases & Common Mistakes

- `k = 1`: often `0` when duplicates exist; the code handles it naturally.
- All elements equal: `hi = 0`, so the loop returns `0` without running.
- Duplicate pairs count separately; use index-based counting.
- Sort first; otherwise two pointers do not work.
- Move `left` with `while`, not `if`, because several elements may be too far.
- The count can be up to `n*(n-1)/2`; use a 64-bit integer in C++.
- `hi` must be `max - min` after sorting, not `max(nums)`.
- Do not return `mid`; return `lo` when the search ends.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Aggressive Cows** - maximise the minimum distance - same binary search, check places cows.
- **Split Array Largest Sum** - minimise the maximum part sum - same template, sum-based check.
- **Painter's Partition / Allocate Books** - minimise the maximum workload - the same template.
- **Minimize Max Distance to Gas Station** - binary search a floating-point gap - count stations needed.
- **Kth Smallest Element in a Sorted Matrix** - binary search a value and count entries - same "count below a threshold" idea.
- **Count Pairs with Distance <= D** - the counting subproblem on its own - sort plus two pointers.
- **Maximum Distance Between a Pair of Values** - different objective - two pointers on two arrays.
- **Reverse the problem:** find the k-th largest pair distance - convert to the `(total - k + 1)`-th smallest.
- **Constraint change:** distances on a line with weights - the counting step becomes harder and may need a Fenwick tree.
- **Kth Smallest Subarray Sum** - binary search the sum and count subarrays - a harder cousin with prefix sums.

## 9. Quick Revision Notes

- Sort the array first.
- Binary search `d` from `0` to `max - min`.
- Count pairs with difference `<= d` using two pointers in `O(n)`.
- Valid if `count >= k`; then move `hi = mid`.
- Return `lo` at the end.
- Duplicates are counted by index pairs.

## 10. Interview Tips

- Explain the monotonic check: if `d` has `k` pairs, any larger distance also does.
- Show the two-pointer count on a sorted example.
- Mention the `O(n log n + n log D)` complexity and why it beats `O(n^2)`.
- Test all-equal values and k equal to 1 or the maximum number of pairs.
