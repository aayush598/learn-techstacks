# 02. Sliding Window Maximum

**Difficulty:** Hard | **Pattern:** Monotonic Deque | **One-line idea:** Keep a deque of indices whose values decrease, so the front is always the window maximum.

## 1. Problem (simple words)

You are given an array `nums` and a window size `k`. The window slides one step to the right each time. For every window, return the largest value.

- Input: integer array `nums`, integer `k` with `1 <= k <= n`.
- Output: an array of the maximum of each window.
- Constraint: `n` up to `10^5`, so O(n log n) or O(n) is needed.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]
Explanation: Windows are [1,3,-1], [3,-1,-3], [-1,-3,5], [-3,5,3], [5,3,6], [3,6,7].
```

Example 2
```
Input:  nums = [9,8,7,6], k = 2
Output: [9,8,7]
Explanation: Each window of two keeps the left (larger) value.
```

## 3. Brute Force Idea

For each starting index, scan all `k` elements and take the maximum. There are about `n` windows, so time is O(n*k). This is too slow when both `n` and `k` are large.

## 4. Optimal Approach (step by step)

Pattern: **Monotonic Deque** (a double-ended queue). We store indices. Values at those indices are always in decreasing order from front to back.

Why it works: if a newer value is bigger than an older value, the older value can never be a maximum again while the newer one is in the window. So we remove it.

Steps:
- For each index `i`:
  - Remove from the back while the back value is `<= nums[i]` (new value dominates).
  - Add `i` to the back.
  - Remove from the front if its index is out of the window (`<= i - k`).
  - If `i >= k - 1`, the front index holds the window maximum; append it.

Dry run on sample 1:
- i=0 add 0 -> deque [0]
- i=1 value 3 pops 0 -> [1]
- i=2 value -1 -> [1,2], window max = nums[1]=3
- Later value 5 pops smaller values and becomes the front, giving 5, and so on. Final output `[3,3,5,5,6,7]`.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> maxSlidingWindow(const vector<int>& nums, int k) {
    deque<int> dq;
    vector<int> result;
    for (int i = 0; i < static_cast<int>(nums.size()); ++i) {
        while (!dq.empty() && nums[dq.back()] <= nums[i]) {
            dq.pop_back();
        }
        dq.push_back(i);
        if (dq.front() <= i - k) {
            dq.pop_front();
        }
        if (i >= k - 1) {
            result.push_back(nums[dq.front()]);
        }
    }
    return result;
}

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        if (i) cout << ", ";
        cout << v[i];
    }
    cout << "]\n";
}

int main() {
    printVec(maxSlidingWindow({1, 3, -1, -3, 5, 3, 6, 7}, 3)); // [3, 3, 5, 5, 6, 7]
    printVec(maxSlidingWindow({9, 8, 7, 6}, 2));               // [9, 8, 7]
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n) | Each index enters and leaves the deque once. |
| Space | O(k) | Deque holds at most k indices. |

## 7. Edge Cases & Common Mistakes

- `k = 1`: output equals the input array.
- `k = n`: output has a single element, the global maximum.
- Duplicates: use `<=` when popping so equal values do not pile up.
- Remove out-of-window indices using `dq.front() <= i - k`, not `i - k + 1`.
- Do not store values only; you need indices to know when to evict.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Sliding Window Minimum** - same deque but keep values increasing - flip the comparison.
- **Sliding Window Median** - need two heaps or a sorted structure - harder than max.
- **Longest Subarray with Sum <= K** - sliding window with running sum - move left when sum is too big.
- **Minimum Window Substring** - variable-size window with counts - use two pointers and counters.
- **Subarrays with K Different Integers** - exactly K via atMost(K) - atMost(K) - atMost(K-1).
- **First Negative in Every Window** - store only negative indices in a deque - output the front or 0.
- **Reverse the problem: given window maxes, rebuild constraints** - infer possible value ranges - think about monotonic bounds.
- **Constrarained Subsequence Sum** - DP plus deque for max in a range - keep best values in a window.
- **Jump Game with max reach in window** - deque over reach values - similar sliding max.

## 9. Quick Revision Notes

- Deque stores indices, values are decreasing.
- Pop back while `nums[back] <= current`.
- Evict front when `front_index <= i - k`.
- Start adding answers at `i >= k - 1`.
- O(n) total because each index is pushed and popped once.

## 10. Interview Tips

- Draw the deque after each step on a small example.
- State why an old smaller value can never win again.
- Mention the O(n*k) brute force first, then the deque improvement.
- Keep the eviction check before appending the answer.
