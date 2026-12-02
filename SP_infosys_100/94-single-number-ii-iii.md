# 94. Single Number II / III

**Difficulty:** Medium | **Pattern:** Bit Manipulation | **One-line idea:** Count each bit modulo the repeat count, or XOR everything and split the two unique numbers by their lowest differing bit.

## 1. Problem (simple words)

Single Number II: every number appears exactly three times except one number, which appears once. Find that single number.

Single Number III: every number appears exactly twice except two different numbers, which each appear once. Return those two numbers in any order.

- Input: an integer array.
- Output: the one unique number for II, or the pair of unique numbers for III.
- Constraint: `n` up to `3 * 10^4` or more, values fit in 32-bit signed integers.
- Aim for O(n) time and O(1) extra space. Do not use a hash map for the optimal solution.

## 2. Sample Input / Output

Single Number II examples:

```
Input:  nums = [2, 2, 3, 2]
Output: 3
Explanation: 2 appears three times and 3 appears once.
```

```
Input:  nums = [0, 1, 0, 1, 0, 1, 99]
Output: 99
Explanation: 0 and 1 each appear three times, 99 appears once.
```

Single Number III examples:

```
Input:  nums = [1, 2, 1, 3, 2, 5]
Output: [3, 5]
Explanation: 1 and 2 appear twice; 3 and 5 appear once.
```

```
Input:  nums = [0, 1]
Output: [0, 1]
Explanation: Both numbers are unique and different.
```

## 3. Brute Force Idea

Use a dictionary to count frequencies, then scan for the number with count 1 (II) or the two numbers with count 1 (III). This is O(n) time but O(n) extra space. A nested count for each number is O(n^2). Both are correct but not the intended bit solution.

## 4. Optimal Approach (step by step)

### Single Number II: count bits modulo 3

Pattern: **bitwise counting**.

- For each bit position from 0 to 31, count how many numbers have that bit set.
- If a bit appears a multiple of 3 times, those occurrences cancel for the tripled numbers. If the single number has that bit set, the count leaves remainder 1.
- Set that bit in the answer when `count % 3 == 1`.
- After all bits, convert the 32-bit result back to a signed integer by interpreting bit 31 as the sign bit.

Why it works: adding the same bit three times gives 3, which is 0 modulo 3. The unique number contributes 1 modulo 3 exactly on its set bits.

Dry run on `[2, 2, 3, 2]`:

| Bit | Binary contribution | Count | Count % 3 |
|-----|---------------------|-------|-----------|
| 0 | 3 has bit 0 | 1 | 1 |
| 1 | 2,2,2 have bit 1 | 3 | 0 |

Answer bit 0 is set, so the answer is 3.

### Single Number III: XOR and lowest set bit

Pattern: **XOR grouping**.

- XOR all numbers. Pairs cancel because `x ^ x = 0`. The result `xor_all` is `a ^ b`, where `a` and `b` are the two unique numbers.
- Since `a != b`, `xor_all` is non-zero. Find its lowest set bit with `diff = xor_all & -xor_all` (use 64-bit for safety with INT_MIN).
- This bit is 1 in exactly one of `a` and `b`.
- Split all numbers into two groups: those with `diff` set and those without it.
- XOR each group separately. Each group contains one unique number and pairs that cancel, so the two XOR results are `a` and `b`.

Dry run on `[1, 2, 1, 3, 2, 5]`:

- XOR all: `1^2^1^3^2^5 = 3^5 = 6` (binary 110).
- Lowest set bit: `6 & -6 = 2` (binary 010).
- Group with bit 1 set: `2, 3, 2`; XOR gives 3.
- Group with bit 1 clear: `1, 1, 5`; XOR gives 5.
- Answer `[3, 5]`.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int singleNumberII(const vector<int>& nums) {
        unsigned int answer = 0;
        for (int bit = 0; bit < 32; ++bit) {
            int count = 0;
            for (int value : nums) {
                unsigned int u = static_cast<unsigned int>(value);
                if ((u >> bit) & 1U) ++count;
            }
            if (count % 3 == 1) answer |= (1U << bit);
        }
        return static_cast<int>(answer);
    }

    vector<int> singleNumberIII(const vector<int>& nums) {
        long long xorAll = 0;
        for (int value : nums) xorAll ^= value;

        long long diff = xorAll & -xorAll; // lowest set bit
        int first = 0, second = 0;
        for (int value : nums) {
            if ((static_cast<long long>(value) & diff) != 0) first ^= value;
            else second ^= value;
        }
        return {first, second};
    }
};

int main() {
    Solution sol;

    cout << "Single Number II:\n";
    cout << sol.singleNumberII({2, 2, 3, 2}) << "\n";           // 3
    cout << sol.singleNumberII({0, 1, 0, 1, 0, 1, 99}) << "\n"; // 99
    cout << sol.singleNumberII({-1, -1, -1, -2}) << "\n";        // -2

    cout << "Single Number III:\n";
    vector<int> ans1 = sol.singleNumberIII({1, 2, 1, 3, 2, 5});
    cout << ans1[0] << " " << ans1[1] << "\n"; // 3 5 (order may vary)
    vector<int> ans2 = sol.singleNumberIII({0, 1});
    cout << ans2[0] << " " << ans2[1] << "\n"; // 0 1 (order may vary)

    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time (II) | O(32n) = O(n) | 32 fixed bit positions, each scans the array. |
| Space (II) | O(1) | Only a few integer variables. |
| Time (III) | O(n) | Three linear passes: XOR, grouping, XOR again. |
| Space (III) | O(1) | Only the XOR accumulators and a bit mask. |

## 7. Edge Cases & Common Mistakes

- Single Number II with negative values: use 32 bits and convert the sign bit at the end.
- Do not use `answer += mask`; two set bits would add instead of combine. Use bitwise OR.
- The modulo is 3, not 2, for Single Number II.
- In Single Number III, `a` and `b` can come out in either order; both orders are accepted.
- `diff` must be `xor_all & -xor_all`, the lowest set bit, not just any set bit.
- Use 64-bit for `diff` to safely handle `INT_MIN`.
- If the array is empty, the problems are undefined; mention this assumption.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Single Number I** - every number appears twice except one - XOR all numbers; pairs cancel.
- **Single Number III** - two numbers appear once, the rest twice - split by the lowest set bit.
- **Single Number with every value appearing m times except one** - general repeat count - count each bit modulo `m`.
- **Number appearing once while all others appear four times** - same as II with modulo 4 - adjust the bit counter.
- **Two numbers appear once, others appear three times** - combine bit counting and grouping - count bits modulo 3, then separate candidates.
- **Missing Number** - numbers from 0 to n with one missing - XOR the indices and the array values.
- **Find the duplicate number** - one value repeats, others appear once - XOR or Floyd's cycle detection.
- **Find two missing numbers** - like III, XOR then split by a differing bit - then solve a smaller missing-number problem in each group.
- **Reverse the problem: given the answer, construct an array** - build numbers so that only the target has the required frequency - append the target once and pairs of arbitrary values.
- **Maximum XOR pair** - bitwise trie instead of counting - insert numbers and greedily choose opposite bits.

## 9. Quick Revision Notes

- II: for each bit, count set bits; set the answer bit if `count % 3 == 1`.
- II: use 32 bits and fix the sign for negatives.
- III: XOR all gives `a ^ b`; `a ^ b != 0` because the two numbers differ.
- III: `diff = xor_all & -xor_all` isolates the lowest differing bit.
- III: XOR each group separately to get the two answers.

## 10. Interview Tips

- For II, explain the modulo-3 idea with one bit before writing loops.
- For III, explain why XOR removes all pairs and why the lowest set bit separates the two answers.
- Mention that III can be solved with a hash map, but the bit version uses O(1) space.
- Test a negative number for II and a two-element array for III.
