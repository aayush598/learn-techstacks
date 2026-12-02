# 87. Sum of Subarray Minimums

**Difficulty:** Medium | **Pattern:** Monotonic Stack + Contribution Technique | **One-line idea:** For each number, count how many subarrays pick it as the minimum, then add its share.

## 1. Problem (simple words)

We are given an array of numbers. A subarray is a continuous piece of the array. For every subarray, take its smallest number. Add all those smallest numbers together.

**Real-life example:** Imagine many groups of people standing in a line. In each group, the shortest person decides the group's "minimum height". We want the total of all those minimum heights from every possible group.

**What we need to return:** One number: the sum of minimums of all subarrays.

**Input/constraints in plain words:**
- Input is an array `arr`.
- `arr` can have up to `10^5` elements.
- Values can repeat.
- Checking every subarray one by one is too slow.

## 2. Sample Input / Output

Example 1
```
Input:  arr = [3, 1, 2]
Output: 9
Explanation: Subarrays are [3],[1],[2],[3,1],[1,2],[3,1,2] with minimums 3,1,2,1,1,1. Total = 9.
```

Example 2
```
Input:  arr = [11, 81, 94, 43, 3]
Output: 444
Explanation: Adding the minimum of every continuous subarray gives 444.
```

## 3. Brute Force Idea

Pick every start index and every end index, keep the minimum while extending, and add it. This checks all subarrays, so time is O(n^2). For `n = 10^5`, that is too much.

## 4. Optimal Approach (step by step)

### The simple idea
Instead of looking at subarrays, look at each number and ask: "In how many subarrays am I the minimum?" If a number appears as minimum in `count` subarrays, its contribution is `number * count`. A monotonic stack (a stack that keeps values in increasing or decreasing order) helps find this count fast.

### Real-life analogy
Imagine you are the shortest person in some photo groups. To count your groups, see how far you can stretch left and right before a shorter-or-equal person blocks you. Your total groups are left choices times right choices.

### Step-by-step procedure
1. **Find previous smaller-or-equal on left (`prev`).** For `arr[i]`, `prev[i]` is nearest left index with value `<= arr[i]`. If none, use `-1`.
2. **Find next smaller on right (`next`).** `next[i]` is nearest right index with value `< arr[i]`. If none, use `n`.
3. **Use one strict and one non-strict rule.** This avoids counting the same subarray twice when values are equal.
4. **Count subarrays where `arr[i]` is minimum.** Left choices = `i - prev[i]`. Right choices = `next[i] - i`. Count = left * right.
5. **Add contribution.** `ans += arr[i] * count`.
6. **Use 64-bit numbers for sum/count.** Counts can become large.

### Small example: see data change

Example: `arr = [3, 1, 2]`

| Step | i | arr[i] | prev index | next index | Left choices | Right choices | Count | Contribution |
|------|---|--------|------------|------------|--------------|---------------|-------|--------------|
| 1 | 0 | 3 | -1 | 1 | 1 | 1 | 1 | 3 |
| 2 | 1 | 1 | -1 | 3 | 2 | 2 | 4 | 4 |
| 3 | 2 | 2 | 1 | 3 | 1 | 1 | 1 | 2 |

Total = `3 + 4 + 2 = 9`.

### Pseudo-code

```text
for each i from left to right:
    pop stack while stack top > arr[i]
    prev[i] = stack top or -1
    push i

clear stack
for each i from right to left:
    pop stack while stack top >= arr[i]
    next[i] = stack top or n
    push i

ans = 0
for each i:
    count = (i - prev[i]) * (next[i] - i)
    ans += arr[i] * count
return ans
```

### Why this is easy to remember

- **Each number gets its own share.** Contribution = value * count.
- **Left boundary and right boundary.** Two walls decide how far minimum stays.
- **One side uses `<=`, other uses `<`.** This handles duplicates safely.
- **Stack gives nearest smaller quickly.** No repeated scanning.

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

| Measure | Value | Plain-language reason |
|---------|-------|-----------------------|
| Time | O(n) | Each index is pushed and popped from stack only a few times. |
| Space | O(n) | We keep `prev`, `next`, and a stack. |

## 7. Edge Cases & Common Mistakes

- **Duplicates:** use `>` on one side and `>=` on other, otherwise you double-count.
- **Empty array:** return 0.
- **Large answer:** use 64-bit for count and apply modulo if problem asks.
- **Wrong boundary:** use `-1` for left and `n` for right when none exists.
- **Stack stores indexes, not values.** Indexes help compute distance.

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

- Contribution formula: `arr[i] * (i-prev[i]) * (next[i]-i)`.
- Use monotonic stack to find previous/next boundaries.
- Handle duplicates with one strict, one non-strict comparison.
- Use 64-bit for counts.

## 10. Interview Tips

- Say "count contribution per element" instead of "check all subarrays".
- Explain duplicate rule clearly; interviewers often ask this.
- Draw the left/right boundary for one element.
- Mention O(n) because each element enters/leaves stack once.
