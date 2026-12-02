# 04. Subarrays with K Different Integers

**Difficulty:** Hard | **Pattern:** Sliding Window (at most K) | **One-line idea:** Count subarrays with at most K distinct values, then subtract the count for at most K-1.

## 1. Problem (simple words)

You are given an integer array `nums` and an integer `k`. Count how many subarrays (contiguous parts) contain exactly `k` different integers.

- Input: `nums` and `k`.
- Output: the number of subarrays with exactly `k` distinct values.
- Constraint: `n` up to `2 * 10^4`, values up to `n`, so O(n) per pass is fine.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [1,2,1,2,3], k = 2
Output: 7
Explanation: Subarrays with exactly 2 distinct: [1,2], [2,1], [1,2], [2,1,2], [1,2,1], [1,2,1,2], [2,3].
```

Example 2
```
Input:  nums = [1,2,1,3,4], k = 3
Output: 3
Explanation: The valid subarrays are [1,2,1,3], [2,1,3], [1,3,4].
```

## 3. Brute Force Idea

Try every start and end, keep a set of values, and count when the set size is exactly `k`. This is O(n^2) time and O(n) space. Too slow for large input.

## 4. Optimal Approach (step by step)

Pattern: **Sliding Window counting "at most K"**.

Key trick: `exactly K = atMost(K) - atMost(K-1)`.

Why it works: every subarray has some number of distinct values. Those with at most K include those with at most K-1. The difference is exactly those with K distinct values.

How to compute `atMost(limit)`:
- Use two pointers `left` and `right` and a count map.
- Expand right, adding `nums[right]`.
- While the number of distinct values exceeds `limit`, remove `nums[left]` and move left.
- For each right, all subarrays ending at right and starting anywhere from `left` to `right` are valid. That is `right - left + 1` subarrays. Add it.

Dry run on sample 1 with k=2:
- `atMost(2)` = 12, `atMost(1)` = 5, difference = 7. This matches the answer.

Pseudo-code:
```
def atMost(limit):
    left = 0; count = {}; total = 0
    for right in range(n):
        count[nums[right]] += 1
        while len(count) > limit:
            count[nums[left]] -= 1
            if count[nums[left]] == 0: del count[nums[left]]
            left += 1
        total += right - left + 1
    return total
return atMost(k) - atMost(k - 1)
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int atMost(const vector<int>& nums, int limit) {
    if (limit <= 0) return 0;
    unordered_map<int, int> count;
    int left = 0;
    int total = 0;

    for (int right = 0; right < static_cast<int>(nums.size()); ++right) {
        ++count[nums[right]];
        while (static_cast<int>(count.size()) > limit) {
            int leftValue = nums[left];
            --count[leftValue];
            if (count[leftValue] == 0) {
                count.erase(leftValue);
            }
            ++left;
        }
        total += right - left + 1;
    }
    return total;
}

int subarraysWithKDistinct(const vector<int>& nums, int k) {
    return atMost(nums, k) - atMost(nums, k - 1);
}

int main() {
    cout << subarraysWithKDistinct({1, 2, 1, 2, 3}, 2) << "\n"; // 7
    cout << subarraysWithKDistinct({1, 2, 1, 3, 4}, 3) << "\n"; // 3
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n) | Two passes, each pointer moves forward once per pass. |
| Space | O(k) | Count map holds at most k+1 distinct values. |

## 7. Edge Cases & Common Mistakes

- `k = 0`: no subarray can have exactly 0 distinct values if all values count; return 0 via `atMost(-1)`.
- `k` larger than the number of distinct values: answer is 0.
- Do not forget to delete a key when its count becomes zero, or `len(count)` is wrong.
- The formula is `atMost(k) - atMost(k-1)`, not `atMost(k+1) - atMost(k)`.
- Subarrays are contiguous; do not count subsets.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Subarrays with At Most K Distinct** - direct `atMost(k)` - no subtraction needed.
- **Subarrays with Exactly K Odd Numbers** - replace distinct count with odd count - prefix parity counts.
- **Longest Substring with At Most K Distinct** - track max window length instead of total count.
- **Fruit Into Baskets** - at most 2 distinct, maximize length - same window.
- **Minimum Window Substring** - need all characters, minimize length - different direction.
- **Subarrays with Sum Exactly K** - prefix sums with a hash map - subtract counts.
- **Count Subarrays with Bounded Maximum** - window with a max constraint - similar counting of endings.
- **Reverse the problem: at least K distinct** - total subarrays minus atMost(K-1) - complement.
- **Kth Smallest Subarray Sum** - binary search on sum with sliding window counting.

## 9. Quick Revision Notes

- Exactly K = at most K minus at most K-1.
- For each right, add `right - left + 1` valid subarrays.
- Shrink left while the distinct count is too high.
- Delete zero-count keys from the dictionary.
- Two pointers move only forward, so O(n).

## 10. Interview Tips

- State the atMost trick early; it is the whole solution.
- Explain the counting formula `right - left + 1` with one example.
- Watch the `k-1` case when `k` is 0 or 1.
- Mention both time and space in terms of k.
