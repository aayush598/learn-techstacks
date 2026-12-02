# 87. Sum of Subarray Minimums

**Difficulty:** Medium | **Pattern:** Monotonic Stack + Contribution Technique | **One-line idea:** For each element, count subarrays where it is the minimum, then add `value * count`.

## 1. Problem (simple words)

You get an array of integers. Look at every continuous subarray. For each subarray, take its minimum value. Add all those minimums together. Return the total.

- Input: an array `arr` of `n` integers.
- Output: one integer, the sum of the minimum of every subarray.
- Constraints: `n` up to `10^5`, values can repeat. An O(n^2) loop over all subarrays is too slow.

Example: `arr = [3, 1, 2]` has 6 subarrays: `[3], [3,1], [3,1,2], [1], [1,2], [2]`. Their minimums are `3, 1, 1, 1, 1, 2`, so the answer is 9.

## 2. Sample Input / Output

Example 1
```
Input:  arr = [3, 1, 2]
Output: 9
Explanation: The six subarray minimums are 3, 1, 1, 1, 1, 2 and they add to 9.
```

Example 2
```
Input:  arr = [1, 2, 3, 4]
Output: 20
Explanation: Length 1 gives 1+2+3+4=10, length 2 gives 1+2+3=6, length 3 gives 1+2=3, and length 4 gives 1, total 20.
```

Example 3
```
Input:  arr = [1, 1, 1]
Output: 6
Explanation: Three single-element subarrays give 1 each and two longer subarrays give 1 each.
```

## 3. Brute Force Idea

Run two loops: choose a start `i`, then extend the end `j`, and keep the running minimum. Add that minimum to the answer. This is O(n^2) time and O(1) extra space. For `n = 10^5` it performs about 5 billion steps, so it will fail.

## 4. Optimal Approach (step by step)

Pattern: **monotonic stack + contribution**.

Instead of visiting subarrays, visit elements. Ask: "In how many subarrays is `arr[i]` the chosen minimum?" Multiply that count by `arr[i]` and add it.

To make each element win exactly once, use a fixed rule for ties:

- For `arr[i]`, find `prev[i]`: the nearest index on the left with value `<= arr[i]`.
- Find `next[i]`: the nearest index on the right with value `< arr[i]`.
- Then `arr[i]` is the chosen minimum for every subarray that starts in `(prev[i], i]` and ends in `[i, next[i])`.
- Count = `(i - prev[i]) * (next[i] - i)`.
- Contribution = `arr[i] * count`.

One side uses `<=` and the other uses `<`. This breaks ties so two equal values never both claim the same subarray.

How to find the two arrays in O(n):

- Left to right: keep a stack of indices with increasing values. While `arr[stack[-1]] > arr[i]`, pop. The new top is `prev[i]`.
- Right to left: while `arr[stack[-1]] >= arr[i]`, pop. The new top is `next[i]`.

Dry run on `[3, 1, 2]`:

| i | arr[i] | prev[i] | next[i] | count | contribution |
|---|--------|---------|---------|-------|--------------|
| 0 | 3 | -1 | 1 | (0+1)*(1-0)=1 | 3 |
| 1 | 1 | -1 | 3 | (1+1)*(3-1)=4 | 4 |
| 2 | 2 | 1 | 3 | (2-1)*(3-2)=1 | 2 |

Total = 3 + 4 + 2 = 9.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    long long sumSubarrayMins(const vector<int>& arr) {
        int n = (int)arr.size();
        if (n == 0) return 0;

        vector<int> prev(n, -1), next(n, n);
        vector<int> st;

        for (int i = 0; i < n; ++i) {
            while (!st.empty() && arr[st.back()] > arr[i]) st.pop_back();
            prev[i] = st.empty() ? -1 : st.back();
            st.push_back(i);
        }

        st.clear();
        for (int i = n - 1; i >= 0; --i) {
            while (!st.empty() && arr[st.back()] >= arr[i]) st.pop_back();
            next[i] = st.empty() ? n : st.back();
            st.push_back(i);
        }

        long long total = 0;
        for (int i = 0; i < n; ++i) {
            long long count = (long long)(i - prev[i]) * (next[i] - i);
            total += (long long)arr[i] * count;
        }
        return total;
    }
};

int main() {
    Solution sol;
    cout << sol.sumSubarrayMins({3, 1, 2}) << "\n";    // 9
    cout << sol.sumSubarrayMins({1, 2, 3, 4}) << "\n"; // 20
    cout << sol.sumSubarrayMins({1, 1, 1}) << "\n";    // 6
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n) | Each index is pushed and popped at most once in each pass. |
| Space | O(n) | Two arrays and one stack hold indices. |

## 7. Edge Cases & Common Mistakes

- Empty array: return 0.
- One element: answer is that element.
- Equal values: keep `>` on one side and `>=` on the other; using the same sign twice double-counts.
- Negative values: the formula still works; do not skip them.
- Very large answers: use `long long` in C++.
- Use `n` as the sentinel for `next`, and `-1` for `previous`, so counts are correct at the borders.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Sum of Subarray Maximums** - replace minimum with maximum - use `prev >=` and `next >`, then multiply by the value the same way.
- **Sum of Subarray Ranges** - add max of each subarray minus min of each subarray - run both contribution passes and subtract.
- **Sum of Subarray Minimums modulo 10^9+7** - same idea with huge values - take the modulo when adding each contribution.
- **Next Smaller Element** - only the right side is needed - pop while top `>= current` and output the top index.
- **Largest Rectangle in Histogram** - width times height instead of count times value - the same previous/next smaller borders are used.
- **Count subarrays whose minimum equals k** - only count subarrays containing a `k` - use `k` as the border value in the contribution formula.
- **Reverse the problem: build an array with a given sum of minimums** - constraint changed from compute to construct - greedily place small values to control subarray minimums.
- **Circular Sum of Subarray Minimums** - subarrays may wrap around the end - double the array and limit length to `n`.
- **Sum of minimums of all windows of size k** - length is fixed, not free - use a deque to hold the growing minimum.

## 9. Quick Revision Notes

- Contribution = `value * (i - prev) * (next - i)`.
- Left pass pops `>`; right pass pops `>=` to break ties once.
- Borders: `prev = -1`, `next = n`.
- Stack stores indices, not values.
- Two linear passes, then one summing pass: O(n) overall.

## 10. Interview Tips

- Start by saying you will count contributions per element, not enumerate subarrays.
- Explain the tie rule out loud; it is the part interviewers check most.
- Draw the table of `prev`, `next`, and count for `[3,1,2]` before coding.
- Finish by checking the duplicate case `[1,1,1]` to prove the tie rule.
