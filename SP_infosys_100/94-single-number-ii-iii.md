# 94. Single Number II / III

## 1. Problem (simple words)

This note covers two similar problems where most numbers repeat, and a few appear only once.

- **Single Number II:** Every number appears exactly 3 times, except one number that appears once. Find that number.
- **Single Number III:** Every number appears exactly 2 times, except two numbers that appear once. Find those two numbers.

- **Real-life example:** Imagine checking attendance slips. Most names appear in piles of 2 or 3 copies, but one or two names appear only once. You need to find the rare names.
- **What we need to return:** One number for II, or two numbers for III.
- **Input/constraints in plain words:**
  - Input is an integer array.
  - Values can be negative.
  - We want a fast solution with very little extra memory (no big hash map for the optimal answer).

## 2. Sample Input / Output

Single Number II:

```
Input:  nums = [2, 2, 3, 2]
Output: 3
Explanation: 2 appears three times and 3 appears once.
```

```
Input:  nums = [0, 1, 0, 1, 0, 1, 99]
Output: 99
Explanation: 0 and 1 appear three times, 99 appears once.
```

Single Number III:

```
Input:  nums = [1, 2, 1, 3, 2, 5]
Output: [3, 5]
Explanation: 1 and 2 appear twice; 3 and 5 appear once.
```

```
Input:  nums = [0, 1]
Output: [0, 1]
Explanation: Both numbers are unique.
```

## 3. Brute Force Idea

Use a dictionary/hash map to count how many times each number appears. Then return the number(s) with count 1. This is easy and correct, but it uses extra memory for the map. The bit method solves it with constant extra memory.

## 4. Optimal Approach (step by step)

### The simple idea

We look at numbers in binary form (the 0/1 bit form inside the computer). 

- For **Single Number II**, bits from numbers appearing 3 times come in groups of 3. The leftover bit belongs to the unique number.
- For **Single Number III**, XOR (a bit operation where same bits cancel: 1^1=0, 0^0=0, 1^0=1) cancels pairs. The remaining XOR tells us where the two unique numbers differ, so we can split them into two groups.

### Real-life analogy

- **II:** Imagine counting votes for each switch position. If three people flip the same switch pattern three times, it balances out. The odd one out leaves a trace.
- **III:** Imagine two different rare coins mixed in pairs of identical coins. If you sort coins by one visible difference, the two rare coins will land in different piles.

### Step-by-step procedure

#### Single Number II (appears once, others 3 times)

1. **Check each bit position** from 0 to 31.
2. **Count set bits.** For that position, count how many numbers have a 1 there.
3. **Take remainder by 3.** Numbers appearing 3 times contribute multiples of 3. If `count % 3 == 1`, the unique number has a 1 in this bit.
4. **Build the answer.** Set those bits in the answer. Handle negative numbers by using 32-bit unsigned conversion.

#### Single Number III (two appear once, others 2 times)

1. **XOR all numbers.** Pairs cancel out, so result is `a ^ b`, where `a` and `b` are the two unique numbers.
2. **Find a differing bit.** Since `a != b`, some bit is different. Take the lowest set bit: `diff = xorAll & -xorAll`.
3. **Split into two groups.** One group has numbers where this bit is 1, other where it is 0. The two unique numbers go to different groups.
4. **XOR each group.** Pairs inside each group cancel, leaving one unique number per group.

### Small example: see data change

**Single Number II:** `nums = [2,2,3,2]`

| Bit position | Values with bit set | Count | Count % 3 | What happened |
|--------------|---------------------|-------|-----------|---------------|
| 0 | 3 | 1 | 1 | Unique number has bit 0 set |
| 1 | 2,2,2 | 3 | 0 | Comes from repeated 2s, cancels |
| others | none | 0 | 0 | No effect |

Answer has only bit 0 set = `1` in decimal? Wait, bit 0 gives value 1, but 3 is `11` in binary (bits 0 and 1). Bit 0 count is 1 (from 3), bit 1 count is 3 (from 2,2,2). So answer = bit 0 set = 1? Let's check carefully: 3 is binary 11, so bit 0 and bit 1 are set. 2 is binary 10, bit 1 set. Counts: bit0 = 1 (only 3), bit1 = 4? 2 has bit1, 2 has bit1, 3 has bit1, 2 has bit1 = 4. 4%3=1. So bits 0 and 1 set => 3. Correct.

**Single Number III:** `nums = [1,2,1,3,2,5]`

| Step | Operation | Result | What happened |
|------|-----------|--------|---------------|
| 1 | XOR all | `1^2^1^3^2^5 = 6` (110) | Pairs cancel, left with 3^5 |
| 2 | Lowest set bit of 6 | `2` (010) | Bit 1 is where 3 and 5 differ |
| 3 | Split by bit 1 | Group A: 2,3,2; Group B: 1,1,5 | Unique numbers separated |
| 4 | XOR each group | A gives 3, B gives 5 | Pairs cancel inside groups |

### Pseudo-code

```text
Single Number II:
answer = 0
for bit from 0 to 31:
    count = how many numbers have this bit set
    if count % 3 == 1:
        set this bit in answer
return answer as signed 32-bit number

Single Number III:
xorAll = XOR of all numbers
diff = lowest set bit of xorAll
a = 0, b = 0
for each number:
    if number has diff bit set:
        a = a XOR number
    else:
        b = b XOR number
return [a, b]
```

### Why this is easy to remember

- **II:** Count each bit, take `% 3`. The leftover is the unique number.
- **III:** XOR all to get `a^b`, find a different bit, split into two groups.
- **XOR cancels pairs:** same number twice becomes 0.
- **Lowest set bit:** `x & -x` gives one useful difference bit.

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

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time (II) | O(32 * n) = O(n) | For each of 32 bit positions, we scan the array once. |
| Space (II) | O(1) | Only a few counters and the answer variable. |
| Time (III) | O(n) | A few passes over the array: XOR all, then split and XOR. |
| Space (III) | O(1) | Only a few variables. |

## 7. Edge Cases & Common Mistakes

- **Negative numbers in II:** Use 32-bit unsigned handling so the sign bit works correctly.
- **III order:** The two numbers can be returned in any order.
- **`diff` for INT_MIN:** Use 64-bit for `xorAll & -xorAll` to avoid overflow issues.
- **Wrong bit operation:** In III, split by a set bit from `a^b`, not any random bit.
- **Confusing II and III:** II uses bit counting with `% 3`; III uses XOR splitting.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Single Number I** - every number appears twice except one - XOR all numbers; pairs cancel.
- **Single Number III** - two unique, others twice - XOR all, split by differing bit.
- **Every value appears m times except one** - general repeat count - count each bit and take `% m`.
- **Others appear four times** - same as II but use `% 4`.
- **Two unique, others appear three times** - combine bit counting and grouping ideas.
- **Missing Number** - numbers from 0 to n with one missing - XOR indices and values.
- **Find the duplicate number** - one value repeats - XOR or cycle detection depending on constraints.
- **Two missing numbers** - like III, split by differing bit after XOR.
- **Maximum XOR pair** - different bit problem - use a bit trie (prefix tree for bits).

## 9. Quick Revision Notes

- II: count bits per position, answer bit is set when `count % 3 == 1`.
- III: XOR all gives `a ^ b`.
- III: `diff = xorAll & -xorAll` picks a bit where `a` and `b` differ.
- III: split numbers by `diff`, XOR each group.
- XOR rule: same numbers cancel, different bits survive.

## 10. Interview Tips

- Say clearly which version you are solving: II or III.
- For II, explain "groups of 3 cancel in each bit".
- For III, explain why `a^b` is not zero and why one differing bit is enough.
- Test with a negative number for II and `[0,1]` for III.
