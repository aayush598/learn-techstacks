# 05. First Missing Positive

**Difficulty:** Hard | **Pattern:** In-place Hashing (Cyclic Sort) | **One-line idea:** Put each number `x` at index `x-1`, then the first index whose value is wrong gives the answer.

## 1. Problem (simple words)

You are given an integer array `nums`. Find the smallest positive integer (1, 2, 3, ...) that is not present in the array.

- Input: integer array `nums`, may contain negatives, zeros, duplicates.
- Output: the first missing positive integer.
- Constraint: `n` up to `10^5`; the answer is always between 1 and `n+1`.
- Extra challenge: do it in O(n) time and O(1) extra space.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [1,2,0]
Output: 3
Explanation: 1 and 2 exist; the first positive missing is 3.
```

Example 2
```
Input:  nums = [3,4,-1,1]
Output: 2
Explanation: 1 exists, 2 is missing.
```

Example 3
```
Input:  nums = [7,8,9,11,12]
Output: 1
Explanation: 1 is not present, so it is the answer.
```

## 3. Brute Force Idea

Start from `1` and for each candidate scan the whole array to check presence. In the worst case this is O(n^2). Using a set gives O(n) time but O(n) extra space, which does not meet the space challenge.

## 4. Optimal Approach (step by step)

Pattern: **In-place hashing with cyclic placement**.

Key observation: the answer is between `1` and `n+1`. So a value `x` is only useful if `1 <= x <= n`. Such a value belongs at index `x-1`.

Steps:
- Loop `i` from 0 to n-1.
- While `nums[i]` is in range `1..n` and the target slot `nums[nums[i]-1]` does not already hold it, swap.
- After placement, scan from index 0. The first index `i` where `nums[i] != i+1` means `i+1` is missing.
- If all slots are correct, the answer is `n+1`.

Dry run on sample 2 `[3,4,-1,1]`:
- i=0 value 3 -> swap with index 2 -> `[-1,4,3,1]`; -1 not in range, stop.
- i=1 value 4 -> swap with index 3 -> `[-1,1,3,4]`; now value 1 at index 1 goes to index 0 -> `[1,-1,3,4]`.
- Scan: index 0 has 1, index 1 has -1 (should be 2). Answer 2.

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

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n) | Each swap places a value at its correct index, so at most n swaps. |
| Space | O(1) | The array is modified in place. |

## 7. Edge Cases & Common Mistakes

- Empty array: answer is 1.
- All negative or zero: answer is 1.
- Duplicates: the condition `nums[nums[i]-1] != nums[i]` prevents infinite swapping.
- Values greater than n are ignored because they cannot be the answer.
- Remember the answer can be `n+1` when the array is `[1..n]`.
- The inner `while` (not `if`) is needed to keep placing after a swap.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Missing Number (0..n)** - use XOR or sum formula - one value missing, no negatives.
- **Find All Numbers Disappeared in an Array** - collect every index with wrong value - same cyclic placement.
- **Find the Duplicate Number** - value points to next index - use cycle detection (Floyd).
- **First Missing Non-Negative** - same idea but range starts at 0 - shift the index mapping.
- **Smallest Missing Integer Greater Than Sequential Prefix Sum** - different scan - out of this family.
- **Reverse the problem: given first missing positive, build a valid array** - ensure all smaller positives exist - construct `1..k-1` plus filler.
- **Set Mismatch** - one duplicate and one missing - use index marking.
- **Couples Holding Hands** - cyclic placement of pairs - greedy swaps.
- **Longest Consecutive Sequence** - hash set lookups instead of index placement.

## 9. Quick Revision Notes

- Answer is always in `1..n+1`.
- Value `x` belongs at index `x-1`.
- Use `while`, not `if`, for placement.
- Skip values outside `1..n` and values already in place.
- Second scan finds the first mismatch.

## 10. Interview Tips

- State the "answer range is 1..n+1" insight first.
- Explain why total swaps are O(n): each swap fixes one position.
- Do not use sorting; that would be O(n log n).
- Be careful with the duplicate check to avoid endless loops.
