# 89. 132 Pattern

**Difficulty:** Medium | **Pattern:** Monotonic Stack from Right | **One-line idea:** Scan from right to left, keep the best "middle" value, and find a smaller value on its left.

## 1. Problem (simple words)

We need three numbers in the array, in order, that look like pattern `1-3-2`: small, big, middle. The indexes must be `i < j < k`, and values must be `nums[i] < nums[k] < nums[j]`.

**Real-life example:** Imagine three people standing in a line by height order in positions: a short person, then a tall person, then a medium person. We want to know if this shape appears.

**What we need to return:** `true` if such a pattern exists, otherwise `false`.

**Input/constraints in plain words:**
- Input is an integer array `nums`.
- Array can have up to `10^5` elements.
- Three nested loops are too slow.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [1, 2, 3, 4]
Output: false
Explanation: The array keeps going up, so there is no middle value after a big value.
```

Example 2
```
Input:  nums = [3, 1, 4, 2]
Output: true
Explanation: Pick values 1, 4, 2 at indices 1, 2, 3. This is small, big, middle.
```

## 3. Brute Force Idea

Try every possible triplet `(i, j, k)` and check the condition. That is O(n^3), very slow. Even O(n^2) is often not enough for `10^5`. We need a one-pass style trick.

## 4. Optimal Approach (step by step)

### The simple idea
Scan from right to left. Keep a stack for possible "3" (big value) candidates. When we pop from stack, popped value can become "2" (middle value). We keep the biggest valid "2" as `third`. If current value is smaller than `third`, we found "1".

### Real-life analogy
Imagine looking back from the end of a line. You remember a good middle-height person (`third`). When you see someone even shorter on the left, you have found the full 1-3-2 shape.

### Step-by-step procedure
1. **Set `third = -infinity`.** This means no middle candidate yet.
2. **Scan array from right to left.** Current value is candidate for `1`.
3. **Check success.** If `current < third`, return `true` because we already have a valid `3` and `2`.
4. **Update `third` by popping stack.** While stack top is less than current, pop it into `third`. Current becomes a bigger `3` candidate.
5. **Push current into stack.** It may act as `3` for elements on its left.
6. **If loop ends, return false.**

### Small example: see data change

Example: `nums = [3, 1, 4, 2]`, scan right to left

| Step | i | value | Stack before | Action | `third` after | What happened |
|------|---|-------|--------------|--------|---------------|---------------|
| 1 | 3 | 2 | [] | push 2 | -∞ | 2 can be a future "2"/candidate |
| 2 | 2 | 4 | [2] | pop 2 to `third`, push 4 | 2 | 4 is bigger "3", 2 becomes "2" |
| 3 | 1 | 1 | [4] | 1 < 2 is true | 2 | Found pattern: 1 < 2 < 4 |
| 4 | - | - | - | return true | - | Answer found |

### Pseudo-code

```text
third = very small number
stack = empty

for i from right to left:
    x = nums[i]
    if x < third:
        return true

    while stack not empty and stack.top < x:
        third = stack.pop()   # this becomes "2"

    stack.push(x)             # this is a "3" candidate

return false
```

### Why this is easy to remember

- **Right to left scan.** We want a `3` then `2` on the right.
- **Stack holds `3` candidates.** Bigger current value creates a `2`.
- **`third` is the best `2`.** Biggest valid middle value is most useful.
- **Current < third means success.** Found the `1`.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    bool find132pattern(const vector<int>& nums) {
        long long third = LLONG_MIN;
        vector<int> st;
        for (int i = (int)nums.size() - 1; i >= 0; --i) {
            long long value = nums[i];
            if (value < third) return true;
            while (!st.empty() && st.back() < value) {
                third = st.back();
                st.pop_back();
            }
            st.push_back((int)value);
        }
        return false;
    }
};

int main() {
    Solution sol;
    cout << boolalpha;
    cout << sol.find132pattern({3, 1, 4, 2}) << "\n";      // true
    cout << sol.find132pattern({1, 2, 3, 4}) << "\n";      // false
    cout << sol.find132pattern({3, 5, 0, 3, 4}) << "\n";   // true
    cout << sol.find132pattern({1, 0, 1, -4, -3}) << "\n"; // false
    return 0;
}
```

## 6. Complexity

| Measure | Value | Plain-language reason |
|---------|-------|-----------------------|
| Time | O(n) | Each element is pushed and popped from stack at most once. |
| Space | O(n) | Stack can hold elements in worst case. |

## 7. Edge Cases & Common Mistakes

- **Less than 3 numbers:** cannot form pattern, return false.
- **Using wrong comparison:** pattern needs strict `nums[i] < nums[k] < nums[j]`.
- **Confusing `third`:** `third` is the "2" value, not index.
- **Scanning left to right:** this stack trick is easiest right to left.
- **Integer size:** use 64-bit for `third` initial value if needed.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Next Greater Element** - find next larger to right - monotonic stack.
- **Next Smaller Element** - find next smaller - monotonic stack with opposite comparison.
- **Daily Temperatures** - next warmer day - stack of indices.
- **Largest Rectangle in Histogram** - previous/next smaller - monotonic stack boundaries.
- **Trapping Rain Water** - boundaries hold water - stack/two pointers.
- **132 Pattern count** - count all such triplets - harder, often Fenwick/tree techniques.
- **Increasing Triplet Subsequence** - 1-2-3 pattern - greedy two minimums.
- **Stock span / price span** - previous greater - monotonic stack.
- **Remove K Digits** - keep smallest number - monotonic increasing stack.

## 9. Quick Revision Notes

- Pattern is `1 < 3? no, values: nums[i] < nums[k] < nums[j]`.
- Scan right to left with a stack.
- Popped value becomes `third` (the "2").
- If current < third, answer is true.

## 10. Interview Tips

- Name the roles: `1`, `3`, `2` clearly.
- Explain why right-to-left makes `third` valid.
- Walk through sample `[3,1,4,2]` on paper.
- Mention O(n^3) brute force first, then optimize.
