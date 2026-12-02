# 04. Subarrays with K Different Integers

**Difficulty:** Hard | **Pattern:** Sliding Window (at most K) | **One-line idea:** Count subarrays with at most K distinct values, then subtract the count for at most K-1.

## 1. Problem (simple words)

You are given a list of numbers and a number `k`. A subarray is a continuous piece of the list. We want to count how many continuous pieces contain exactly `k` different numbers.

**Real-life example:** Imagine a row of fruit baskets. You want to count how many continuous stretches contain exactly 2 different fruit types.

**What we need to return:** The number of subarrays with exactly `k` different integers.

**Input/constraints in plain words:**
- `nums` is the list of integers.
- `k` is the required number of different values.
- A subarray must be continuous (no skipping elements).
- The list can have up to 20,000 numbers, so we need a fast counting method.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [1,2,1,2,3], k = 2
Output: 7
Explanation: The 7 subarrays with exactly 2 different numbers are [1,2], [2,1], [1,2], [2,3], [1,2,1], [2,1,2], [1,2,1,2].
```

Example 2
```
Input:  nums = [1,2,1,3,4], k = 3
Output: 3
Explanation: The valid subarrays are [1,2,1,3], [2,1,3], [1,3,4].
```

## 3. Brute Force Idea

Try every start and end of a subarray, keep track of how many different numbers are inside, and count when it is exactly `k`. This checks many subarrays and becomes slow for larger lists.

## 4. Optimal Approach (step by step)

### The simple idea

Counting "exactly K different numbers" directly with a moving window is tricky. It is easier to count "at most K different numbers". Then:

`exactly K = atMost(K) - atMost(K-1)`

This works because removing all subarrays with at most K-1 leaves only those with exactly K.

### Real-life analogy

If you know how many bags have at most 2 fruit types, and how many have at most 1 fruit type, the difference tells you how many bags have exactly 2 fruit types.

### Step-by-step procedure

1. Write a helper `atMost(limit)` that counts subarrays with at most `limit` different numbers.
2. In `atMost`, use `left = 0`, an empty count map (a map stores how many times each number appears), and `total = 0`.
3. Move `right` forward. Add `nums[right]` to the count map.
4. While the map has more than `limit` different numbers, remove `nums[left]` from the map and move `left` forward. If a number's count becomes 0, remove it from the map.
5. After shrinking, every subarray ending at `right` and starting anywhere from `left` to `right` is valid. There are `right - left + 1` such subarrays. Add this to `total`.
6. Return `atMost(k) - atMost(k - 1)`.

### Small example: see data change

Sample: `nums = [1,2,1,2,3], k = 2`, compute `atMost(2)`

| Step | right, value | Window after shrinking | Different numbers | Added (right-left+1) | Total |
|------|--------------|------------------------|-------------------|----------------------|-------|
| 1 | 0, 1 | [1] | {1} | 1 | 1 |
| 2 | 1, 2 | [1,2] | {1,2} | 2 | 3 |
| 3 | 2, 1 | [1,2,1] | {1,2} | 3 | 6 |
| 4 | 3, 2 | [1,2,1,2] | {1,2} | 4 | 10 |
| 5 | 4, 3 | [1,2,3] | {1,2,3} too many, shrink to [2,3] | 2 | 12 |

`atMost(2)=12`, `atMost(1)=5`, so exactly 2 = `12 - 5 = 7`.

### Pseudo-code

```text
function atMost(nums, limit):
    if limit <= 0: return 0
    count map = empty
    left = 0, total = 0

    for right from 0 to n-1:
        add nums[right] to count map

        while number of different keys > limit:
            decrease count of nums[left]
            if count becomes 0: remove key
            left = left + 1

        total = total + (right - left + 1)

    return total

answer = atMost(nums, k) - atMost(nums, k-1)
```

### Why this is easy to remember

- Exactly K = at most K minus at most K-1.
- For each right end, count all valid starts in one shot: `right - left + 1`.
- Shrink from left only when you have too many different numbers.
- Remove a number from the map when its count becomes 0.
- Both pointers move forward, so it is fast.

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

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | O(n) | We do two passes, and in each pass `left` and `right` only move forward. |
| Space | O(k) | The count map holds at most about `k + 1` different numbers. |

## 7. Edge Cases & Common Mistakes

- `k = 0`: `atMost(0)` should return 0.
- If `k` is bigger than total different numbers in the array, answer is 0.
- Delete a number from the map when its count becomes 0, or the "different numbers" count will be wrong.
- The formula is `atMost(k) - atMost(k-1)`.
- Subarrays must be continuous pieces.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Subarrays with At Most K Distinct** - direct `atMost(k)` - no subtraction needed.
- **Subarrays with Exactly K Odd Numbers** - replace distinct count with odd count - prefix parity counts.
- **Longest Substring with At Most K Distinct** - track max window length instead of total count.
- **Fruit Into Baskets** - at most 2 distinct, maximize length - same window idea.
- **Minimum Window Substring** - need all characters, minimize length - different direction.
- **Subarrays with Sum Exactly K** - prefix sums with a hash map (a structure for fast lookup).
- **Count Subarrays with Bounded Maximum** - window with a max constraint - similar counting of endings.
- **Reverse the problem: at least K distinct** - total subarrays minus atMost(K-1) - opposite counting.
- **Kth Smallest Subarray Sum** - binary search on sum with sliding window counting.

## 9. Quick Revision Notes

- Exactly K = atMost(K) - atMost(K-1).
- Add `right - left + 1` for every right end.
- Shrink left when different count is too big.
- Remove zero-count keys from the map.
- Two forward-moving pointers make it fast.

## 10. Interview Tips

- Say the atMost trick first; it is the key idea.
- Explain why `right - left + 1` counts all subarrays ending at `right`.
- Be careful with `k-1` when `k` is 1.
- Mention that this is a counting trick, not a direct "exactly K" window.
