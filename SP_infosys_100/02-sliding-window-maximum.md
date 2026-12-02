# 02. Sliding Window Maximum

**Difficulty:** Hard | **Pattern:** Monotonic Deque | **One-line idea:** Keep a deque of indices whose values decrease, so the front is always the window maximum.

## 1. Problem (simple words)

You are looking at a list of numbers through a fixed-size window. The window shows `k` numbers at a time. First it shows the first `k` numbers, then it moves one step right, and so on. For every window position, we want the biggest number inside that window.

**Real-life example:** Imagine checking temperatures for 3 days at a time on a calendar. Each time you slide to the next 3 days, you write down the hottest day in that group.

**What we need to return:** A list of maximum values, one for each window position.

**Input/constraints in plain words:**
- `nums` is the list of numbers.
- `k` is the window size.
- `k` is at least 1 and not bigger than the list length.
- The list can be long (up to 100,000 numbers), so checking every window from scratch is too slow.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]
Explanation: Windows are [1,3,-1], [3,-1,-3], [-1,-3,5], [-3,5,3], [5,3,6], [3,6,7]. Their maximums are 3,3,5,5,6,7.
```

Example 2
```
Input:  nums = [9,8,7,6], k = 2
Output: [9,8,7]
Explanation: Each window of two picks the bigger value.
```

## 3. Brute Force Idea

For each window, look at all `k` numbers inside it and pick the biggest. This is easy to understand, but it repeats work. When the list and window are large, it can take too much time.

## 4. Optimal Approach (step by step)

### The simple idea

We keep a special list of positions called a deque (a list where you can remove from the front and back). This deque keeps useful candidates in order from big to small value. The front of the deque is always the maximum of the current window.

### Real-life analogy

Think of a line where only useful tallest candidates stay. If a new person is taller than people at the back, those shorter people can leave because they will never be the tallest while the taller person is still in the window.

### Step-by-step procedure

1. Create an empty deque to store indexes (positions in the array), not values.
2. For each index `i` and value `nums[i]`, remove indexes from the back while their values are smaller than or equal to `nums[i]`. Those old smaller values can never be the answer now.
3. Add `i` to the back of the deque.
4. If the front index is outside the window (`front <= i - k`), remove it from the front.
5. If the window has reached size `k` (`i >= k - 1`), the value at the front index is the maximum. Add it to the answer.
6. Repeat until the end, then return the answer list.

### Small example: see data change

Sample: `nums = [1,3,-1,-3,5,3,6,7], k = 3`

| Step | i, value | Deque indexes (values) | Window ready? | What happened |
|------|----------|------------------------|---------------|----------------|
| 1 | 0, 1 | [0] ([1]) | No | Add 1. |
| 2 | 1, 3 | [1] ([3]) | No | 3 removes 1 from back. |
| 3 | 2, -1 | [1,2] ([3,-1]) | Yes | Add -1. Max is 3. |
| 4 | 3, -3 | [1,2,3] ([3,-1,-3]) | Yes | Add -3. Max is 3. |
| 5 | 4, 5 | [4] ([5]) | Yes | 5 removes smaller back values; old front is out. Max is 5. |
| 6 | 5, 3 | [4,5] ([5,3]) | Yes | Add 3. Max is 5. |
| 7 | 6, 6 | [6] ([6]) | Yes | 6 removes smaller back values. Max is 6. |
| 8 | 7, 7 | [7] ([7]) | Yes | 7 removes smaller back values. Max is 7. |

Result: `[3,3,5,5,6,7]`

### Pseudo-code

```text
deque = empty
answer = empty

for i from 0 to n-1:
    while deque not empty and nums[back of deque] <= nums[i]:
        remove back
    add i to back

    if front of deque <= i - k:
        remove front

    if i >= k - 1:
        answer.add(nums[front of deque])

return answer
```

### Why this is easy to remember

- Keep useful candidates only: big new values kick out smaller old values.
- The front is always the current window maximum.
- Remove front when it falls out of the window.
- Store indexes so you can check window boundaries.
- Every index goes in and out once, so it is fast.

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

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | O(n) | Each index is added once and removed once. |
| Space | O(k) | The deque holds at most `k` indexes at a time. |

## 7. Edge Cases & Common Mistakes

- `k = 1`: every number is its own window maximum.
- `k = n`: only one window, so answer is the biggest number in the whole list.
- Equal values: use `<=` when removing from back so old equal values do not stay unnecessarily.
- Remove out-of-window indexes with `front <= i - k`.
- Store indexes, not just values, so you know when an item left the window.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Sliding Window Minimum** - same deque but keep values increasing - flip the comparison.
- **Sliding Window Median** - need two heaps (a heap is a structure that quickly gives smallest or largest) or a sorted structure.
- **Longest Subarray with Sum <= K** - sliding window with a running sum - move left when sum is too big.
- **Minimum Window Substring** - variable-size window with counts - use two pointers and counters.
- **Subarrays with K Different Integers** - exactly K via atMost(K) - atMost(K-1).
- **First Negative in Every Window** - store only negative indexes in a deque - output front or 0.
- **Constrained Subsequence Sum** - dynamic programming (building answer step by step) plus deque for max in a range.
- **Jump Game with max reach in window** - deque over reach values - similar sliding max idea.
- **Reverse the problem: given window maxes, rebuild constraints** - infer possible value ranges - think about monotonic (always going up or down) bounds.

## 9. Quick Revision Notes

- Deque keeps indexes, with values in decreasing order.
- Remove smaller/equal values from back.
- Remove front when it leaves the window.
- Start recording answers when `i >= k - 1`.
- O(n) time because no index is processed again and again.

## 10. Interview Tips

- Explain why an old smaller value can never become the answer after a bigger newer value enters.
- Say "deque of indexes" clearly.
- Mention the slow O(n*k) method, then the O(n) improvement.
- Check the out-of-window condition carefully.
