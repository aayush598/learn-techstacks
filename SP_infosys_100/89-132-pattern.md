# 89. 132 Pattern

**Difficulty:** Medium | **Pattern:** Monotonic Stack from Right | **One-line idea:** Scan from the right and remember the best middle value already seen.

## 1. Problem (simple words)

Given an array `nums`, find three indices `i < j < k` such that `nums[i] < nums[k] < nums[j]`. The values must follow the shape small, large, medium, hence the name 132.

- Input: an array of integers. Output: `true` if such a triple exists, otherwise `false`.
- Constraint: `n` up to `10^5`. Three nested loops are O(n^3) and too slow.

For `[3, 1, 4, 2]`, choose `i=1` (value 1), `j=2` (value 4), `k=3` (value 2). Since `1 < 2 < 4`, the answer is true.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [3, 1, 4, 2]
Output: true
Explanation: indices (1, 2, 3) give values 1, 4, 2 and 1 < 2 < 4.
```

Example 2
```
Input:  nums = [1, 2, 3, 4]
Output: false
Explanation: Values only increase, so no value can sit between two others in the 132 order.
```

Example 3
```
Input:  nums = [3, 5, 0, 3, 4]
Output: true
Explanation: indices (0, 1, 4) give 3, 5, 4 and 3 < 4 < 5.
```

Example 4
```
Input:  nums = [1, 0, 1, -4, -3]
Output: false
Explanation: No decreasing pair is followed by a value that fits in the middle.
```

## 3. Brute Force Idea

Try every `j`, then look for a smaller value to its left and a value between that and `nums[j]` to its right. This is O(n^3) in the simple version, or O(n^2) with a clever inner scan. Both are too slow for `10^5`.

## 4. Optimal Approach (step by step)

Pattern: **monotonic decreasing stack, scanned right to left**.

While scanning from the right, the stack holds candidate values for `nums[j]`. The stack is decreasing from bottom to top, so its top is the smallest candidate. We also keep `third`, the largest valid `nums[k]` discovered so far.

Steps:

- Set `third` to minus infinity. Keep an empty stack.
- Walk `value = nums[i]` from the last index down to 0:
  - If `value < third`: a valid `nums[j]` was already found to the left of the popped `k`, and the current `value` can be `nums[i]`. Return `true`.
  - While the stack is not empty and `stack.back() < value`: the popped value is smaller than `value`, so it can be `nums[k]` while `value` becomes a new `nums[j]` on its left. Set `third` to the popped value.
  - Push `value` as a new candidate for `nums[j]`.
- If the scan ends, return `false`.

Why it works: a value is popped only when a bigger value appears on its left, which can be `j`. So the popped value is a valid `k`. When a later (further left) value is smaller than `third`, it can be `i`. Popping from a decreasing stack produces increasing `third` values, so we always keep the largest valid `k`.

Dry run on `[3, 1, 4, 2]`:

| Step | value | Stack before | Action | third | Found? |
|------|-------|--------------|--------|-------|--------|
| i=3 | 2 | [] | push 2 | -inf | no |
| i=2 | 4 | [2] | pop 2, push 4 | 2 | no |
| i=1 | 1 | [4] | 1 < 2 | 2 | yes |

The triple is `i=1` (value 1), `j=2` (value 4), `k=3` (value 2).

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

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n) | Each value is pushed and popped at most once. |
| Space | O(n) | Stack can hold all values in the worst case. |

## 7. Edge Cases & Common Mistakes

- Fewer than 3 elements: always `false`.
- Equal values do not form a strict pattern; the `<` comparisons handle this.
- Negative values are fine; using `LLONG_MIN` as the initial `third` is safe.
- The comparison must be `third < value < stack.back()`, not `value < third`.
- Pop while the top is **smaller** than the current value; this is a decreasing stack.
- Update `third` on every pop, so the largest possible `k` is kept.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **132 Pattern with non-strict inequality** - allow `a[i] <= a[k] <= a[j]` - change the comparisons to `<=`.
- **123 Pattern (increasing triplet)** - need `a[i] < a[j] < a[k]` - keep two smallest values seen from the left.
- **Count all 132 triplets** - return the number, not a boolean - use a Fenwick tree to count values between two bounds.
- **Find the indices of one 132 triple** - return positions instead of `true` - store `(index, value)` pairs in the stack.
- **Reverse the pattern: 213** - need `a[j] < a[i] < a[k]` - scan from left with a stack of larger candidates.
- **Circular 132 pattern** - the triple may wrap around the end - double the array and limit the span to `n`.
- **Constraint change: n up to 10^6** - memory matters - store indices instead of values where possible.
- **Next Greater Element** - same decreasing stack idea, one side only - pop smaller values and report the first greater one.
- **Find unsorted subarray to sort** - find the smallest and largest values that break order - one pass with a stack.

## 9. Quick Revision Notes

- Scan right to left with a decreasing stack of `j` candidates.
- Popped values become `third`, the best `k` so far.
- Success test: `third < current < stack.back()`.
- Initialize `third = -inf`.
- One push and one pop per element gives O(n).

## 10. Interview Tips

- Say the three roles out loud: `i` is current, `j` is stack top, `k` is `third`.
- Draw the stack on `[3,1,4,2]` before writing the condition.
- Emphasise that we keep the largest valid `k`, not the first one.
- Check `[1,2,3,4]` and `[3,5,0,3,4]` after coding.
