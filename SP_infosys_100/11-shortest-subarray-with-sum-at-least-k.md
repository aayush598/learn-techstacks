# 11. Shortest Subarray with Sum at Least K

**Difficulty:** Hard | **Pattern:** Prefix Sum + Monotonic Deque | **One-line idea:** Keep prefix sums in increasing order in a deque and shrink from the front whenever the sum reaches K.

## 1. Problem (simple words)

You are given an array `nums` of integers and an integer `k`.
Find the length of the **shortest non-empty subarray** whose sum is **at least** `k`.
If no such subarray exists, return `-1`.

Input: `nums = [..]`, `k = integer`.
Output: one integer, the minimum length.

Constraints: `1 <= n <= 10^5`, and `nums[i]` can be **negative**, which is what makes this problem hard.

## 2. Sample Input / Output

Example 1:
```
Input: nums = [1], k = 1
Output: 1
Explanation: The single element 1 already has sum >= 1.
```

Example 2:
```
Input: nums = [1, 2], k = 4
Output: -1
Explanation: The total sum is 3, which is less than 4, so no subarray works.
```

Example 3:
```
Input: nums = [2, -1, 2], k = 3
Output: 3
Explanation: The whole array sums to 3. No shorter subarray reaches 3.
```

## 3. Brute Force Idea

Try every start `i` and extend end `j`, keeping a running sum.
Whenever the sum is `>= k`, update the best length.
There are `O(n^2)` subarrays, so time is `O(n^2)` and space is `O(1)`.
This is too slow when `n` is `10^5`.

## 4. Optimal Approach (step by step)

Name: **Prefix Sum + Monotonic Deque** (also called a monotonic queue).

Build prefix sums `P` where `P[0] = 0` and `P[i]` is the sum of the first `i` elements.
Then `sum(i..j) = P[j+1] - P[i]`. We want the smallest `j+1 - i` with
`P[j+1] - P[i] >= k`, which means `P[i] <= P[j+1] - k`.

Idea: keep a deque of indices whose prefix sums are **increasing**.
For each new index `i`:

- While the front index `f` satisfies `P[i] - P[f] >= k`, we found a valid window.
  Update the answer with `i - f`, then pop `f` from the front.
  We pop it because keeping a longer window from the same start can never be better.
- Then, while the back has `P[back] >= P[i]`, pop the back.
  A later index with a smaller prefix sum is always more useful.

Why it works: for a fixed right end, we want the **largest** valid left index to get
the shortest window. The deque front always gives the best (largest index) candidate
with the smallest prefix sum that can still be valid.

Dry run on sample 3, `nums = [2, -1, 2]`, `k = 3`:

| Step | i | P[i] | Deque after work | Answer |
|------|---|------|------------------|--------|
| start | 0 | 0 | [0] | inf |
| add | 1 | 2 | [0, 1] | inf |
| add | 2 | 1 | [0, 2] (popped 1) | inf |
| add | 3 | 3 | [0, 2, 3] then check front 0: 3-0>=3 -> len 3 | 3 |

Final answer `3`.

Pseudo-code:
```
for i in range(n+1):
    while deque and P[i] - P[deque[0]] >= k:
        ans = min(ans, i - deque.popleft())
    while deque and P[deque[-1]] >= P[i]:
        deque.pop()
    deque.append(i)
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int shortestSubarray(const vector<int>& nums, long long k) {
    int n = static_cast<int>(nums.size());
    vector<long long> prefix(n + 1, 0);
    for (int i = 0; i < n; ++i) {
        prefix[i + 1] = prefix[i] + nums[i];
    }

    deque<int> dq;
    int best = n + 1;

    for (int i = 0; i <= n; ++i) {
        while (!dq.empty() && prefix[i] - prefix[dq.front()] >= k) {
            best = min(best, i - dq.front());
            dq.pop_front();
        }
        while (!dq.empty() && prefix[dq.back()] >= prefix[i]) {
            dq.pop_back();
        }
        dq.push_back(i);
    }

    return best <= n ? best : -1;
}

int main() {
    cout << shortestSubarray({1}, 1) << "\n";          // 1
    cout << shortestSubarray({1, 2}, 4) << "\n";       // -1
    cout << shortestSubarray({2, -1, 2}, 3) << "\n";   // 3
    return 0;
}
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n) | O(n) | Prefix array plus deque; each index enters and leaves the deque once. |

## 7. Edge Cases & Common Mistakes

- No valid subarray: return `-1`, not `0` or `n + 1`.
- Negative numbers break normal sliding windows, so a plain two-pointer window is wrong.
- Single element equal to `k` should return `1`.
- When `k <= 0`, the empty prefix is not allowed; the shortest valid non-empty window still matters.
- Off-by-one in prefix indexing: `sum(i..j)` uses `P[j+1] - P[i]`.
- Do not pop from the front for a start that was already optimal; each index is used once.
- Large sums can overflow 32-bit integers; use `long long` for prefix sums.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Minimum Size Subarray Sum (all positive)** - same goal but all numbers positive - use a simple sliding window with two pointers in `O(n)`.
- **Subarray Sum Equals K (count)** - count subarrays with sum exactly `k` - use a hash map of prefix-sum frequencies.
- **Count Subarrays with Sum >= K** - count instead of shortest - use a Fenwick tree or merge-sort on prefix sums.
- **Longest Subarray with Sum <= K (non-negative)** - reverse the goal - grow the window while sum stays `<= K`.
- **Shortest Subarray with Sum at Most K** - change the inequality - adapt the deque comparison direction carefully.
- **Maximum Sum Subarray of Size K** - fixed length - sliding window of constant size.
- **Subarray Sums Divisible by K** - condition changes - store prefix sums modulo `k` in a hash map.
- **Reverse the problem:** all numbers positive - then the monotonic deque is unnecessary and a two-pointer window is enough.
- **Constraint change:** if `k` is huge, the answer is often `-1`; early pruning helps but does not change worst case.
- **Minimum Window Substring** - a sliding-window cousin with character counts instead of numeric sums.

## 9. Quick Revision Notes

- Prefix sum formula: `sum(i..j) = P[j+1] - P[i]`.
- Want `P[left] <= P[right] - k`; use a deque of increasing prefix sums.
- Pop front when the condition is met; pop back when it is not increasing.
- Update answer with `right - left` before popping the front.
- Return `-1` if no window was found.
- Negatives mean no simple sliding window; the deque handles them.

## 10. Interview Tips

- First say clearly why a normal sliding window fails because of negative numbers.
- Explain the two deque operations separately: pop front for answer, pop back for monotonicity.
- Show the prefix-sum formula on a small example so the interviewer sees the logic.
- Aim for about 20 minutes: 5 to explain, 10 to code, 5 to test edge cases.
