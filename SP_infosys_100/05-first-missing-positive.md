# 05. First Missing Positive

**Difficulty:** Hard | **Pattern:** In-place Hashing (Cyclic Sort) | **One-line idea:** Put each number `x` at index `x-1`, then the first index whose value is wrong gives the answer.

## 1. Problem (simple words)

You are given a list of numbers. Some may be negative, zero, or repeated. We want the smallest positive number (1, 2, 3, ...) that is missing from the list.

**Real-life example:** Imagine parking spots numbered 1, 2, 3, and so on. Each car should go to the spot with its number. The first empty or wrong spot tells you the missing number.

**What we need to return:** The first missing positive integer.

**Input/constraints in plain words:**
- `nums` can contain any integers: negative, zero, positive, or duplicates.
- We only care about positive missing numbers: 1, 2, 3, ...
- The list can have up to 100,000 numbers.
- The best solution should be fast and should not use another big array or set.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [1,2,0]
Output: 3
Explanation: 1 and 2 exist; the first missing positive is 3.
```

Example 2
```
Input:  nums = [3,4,-1,1]
Output: 2
Explanation: 1 exists, but 2 is missing.
```

Example 3
```
Input:  nums = [7,8,9,11,12]
Output: 1
Explanation: 1 is not present, so it is the answer.
```

## 3. Brute Force Idea

Check 1, then 2, then 3, and so on. For each number, scan the whole list to see if it exists. This is easy, but slow. Using a set (a structure for fast "is it there?" checks) is faster, but it uses extra memory.

## 4. Optimal Approach (step by step)

### The simple idea

The answer can only be from `1` to `n+1`, where `n` is the list length. So for every useful number `x` (from 1 to n), we try to put it at index `x-1`. After placing numbers in their "home" positions, the first place with the wrong number tells us which positive number is missing.

### Real-life analogy

Imagine seats numbered 1 to n. Each person with ticket number `x` should sit in seat `x`. After everyone sits in the right seat when possible, the first wrong seat shows the missing ticket number.

### Step-by-step procedure

1. Look at each index `i`.
2. While `nums[i]` is a useful number between `1` and `n`, and it is not already in its correct place, swap it with the number at its target index `nums[i] - 1`.
3. The `while` is important because after swapping, a new number comes to index `i` and may also need to be placed.
4. Ignore numbers that are negative, zero, bigger than `n`, or already in the correct place.
5. After all placements, scan the array from left to right. The first index `i` where `nums[i] != i + 1` means `i + 1` is missing.
6. If every position is correct, the answer is `n + 1`.

### Small example: see data change

Sample: `nums = [3,4,-1,1]`

| Step | i | Current value | What happened | Array after step |
|------|---|---------------|----------------|------------------|
| 1 | 0 | 3 | 3 belongs at index 2. Swap. | `[-1,4,3,1]` |
| 2 | 0 | -1 | -1 is not useful. Stop. | `[-1,4,3,1]` |
| 3 | 1 | 4 | 4 belongs at index 3. Swap. | `[-1,1,3,4]` |
| 4 | 1 | 1 | 1 belongs at index 0. Swap. | `[1,-1,3,4]` |
| 5 | 1 | -1 | -1 is not useful. Stop. | `[1,-1,3,4]` |
| 6 | scan | index 1 has -1 | Should be 2, so 2 is missing. | Answer = 2 |

### Pseudo-code

```text
for i from 0 to n-1:
    while nums[i] is between 1 and n
          and nums[nums[i]-1] != nums[i]:
        swap nums[i] with nums[nums[i]-1]

for i from 0 to n-1:
    if nums[i] != i + 1:
        return i + 1

return n + 1
```

### Why this is easy to remember

- The answer is always in `1` to `n+1`.
- Number `x` belongs at index `x-1`.
- Use `while` because a swap can bring another misplaced number.
- Ignore useless numbers: <= 0 or > n.
- The first wrong seat gives the missing number.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int firstMissingPositive(vector<int> nums) {
    int n = static_cast<int>(nums.size());
    for (int i = 0; i < n; ++i) {
        while (nums[i] >= 1 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
            int target = nums[i] - 1;
            swap(nums[i], nums[target]);
        }
    }

    for (int i = 0; i < n; ++i) {
        if (nums[i] != i + 1) return i + 1;
    }
    return n + 1;
}

int main() {
    cout << firstMissingPositive({1, 2, 0}) << "\n";         // 3
    cout << firstMissingPositive({3, 4, -1, 1}) << "\n";     // 2
    cout << firstMissingPositive({7, 8, 9, 11, 12}) << "\n"; // 1
    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | O(n) | Each swap puts one number into its correct home, so total swaps are limited. |
| Space | O(1) | We rearrange the same array and use only a few variables. |

## 7. Edge Cases & Common Mistakes

- Empty array: answer is 1.
- All numbers negative or zero: answer is 1.
- Duplicates: the condition `nums[target] != nums[i]` prevents endless swapping.
- Numbers bigger than `n` do not matter because the answer is within `1..n+1`.
- If the array is `[1,2,3,...,n]`, answer is `n+1`.
- Use `while`, not `if`, after swapping.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Missing Number (0..n)** - use XOR or sum formula - one value missing, no negatives.
- **Find All Numbers Disappeared in an Array** - collect every index with wrong value - same placement idea.
- **Find the Duplicate Number** - value points to next index - use cycle detection (finding a loop).
- **First Missing Non-Negative** - same idea but range starts at 0 - shift the index mapping.
- **Smallest Missing Integer Greater Than Sequential Prefix Sum** - different scan - not the same pattern.
- **Reverse the problem: given first missing positive, build a valid array** - ensure all smaller positives exist - construct `1..k-1` plus filler.
- **Set Mismatch** - one duplicate and one missing - use index marking.
- **Couples Holding Hands** - cyclic placement of pairs - greedy swaps.
- **Longest Consecutive Sequence** - hash set lookups instead of index placement.

## 9. Quick Revision Notes

- Missing positive is in `1..n+1`.
- Put `x` at `x-1`.
- Use `while` to handle chains of swaps.
- Skip useless values and duplicates.
- The final scan finds the first wrong position.

## 10. Interview Tips

- Start with the key observation: answer is limited to `1..n+1`.
- Explain why using a set is easy but uses extra memory.
- Show the duplicate-swap protection.
- Walk through sample 2; it covers swaps and ignored values.
