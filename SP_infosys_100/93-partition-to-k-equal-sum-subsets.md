# 93. Partition to K Equal Sum Subsets

**Difficulty:** Medium | **Pattern:** Backtracking + Bucket Pruning | **One-line idea:** If the total is divisible by k, fill k buckets of equal target sum by placing each number into one bucket and undoing bad placements.

## 1. Problem (simple words)

You get an array of positive integers and an integer `k`. Can you split all numbers into exactly `k` groups so that every group has the same sum? Each number must be used exactly once; you may not cut a number.

- Input: integer array `nums` and integer `k`.
- Output: `true` if such a partition exists, otherwise `false`.
- Constraint: `n` up to 16, `k` up to `n`. Values are positive.
- Necessary condition: `sum(nums)` must be divisible by `k`. Let `target = sum / k`.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [4, 3, 2, 3, 5, 2, 1], k = 4
Output: true
Explanation: (5), (1,4), (2,3), (2,3) are four groups, each summing to 5.
```

Example 2
```
Input:  nums = [1, 2, 3, 4], k = 3
Output: false
Explanation: Total is 10, which is not divisible by 3.
```

Example 3
```
Input:  nums = [1, 1, 1, 1], k = 2
Output: true
Explanation: (1,1) and (1,1) both sum to 2.
```

Example 4
```
Input:  nums = [2, 2, 2, 2, 3, 4, 5], k = 4
Output: false
Explanation: Total is 20, so target is 5, but the remaining numbers cannot form four groups of 5.
```

## 3. Brute Force Idea

Try every assignment of each number to one of the `k` buckets. That is `k^n` possibilities. For `n = 16` and `k = 4` this is over 4 billion. We must prune: stop when a bucket exceeds the target and avoid repeating equivalent buckets.

## 4. Optimal Approach (step by step)

Pattern: **backtracking with k buckets and symmetry pruning**.

Steps:

- Compute `total = sum(nums)`. If `k <= 0`, `k > n`, or `total % k != 0`, return `false`.
- Set `target = total / k`. If any number is greater than `target`, return `false`.
- Sort `nums` in descending order. Large numbers are harder to place, so placing them first finds conflicts earlier.
- Keep an array `buckets` of length `k`, all starting at 0.
- Define `dfs(i)` to place `nums[i]` and all later numbers.
  - If `i == n`, every number is placed, so return `true`.
  - For each bucket `b`:
    - Skip the bucket if adding `nums[i]` would exceed `target`.
    - Skip the bucket if its current sum was already tried in this loop. Two empty or equal buckets are interchangeable.
    - Add the number to bucket `b` and recurse.
    - If recursion succeeds, return `true`.
    - Undo the addition.
    - If the bucket was empty before adding and the attempt failed, break. Putting this number into any other empty bucket would be the same situation.
  - Return `false`.

Why it works: the target sum is forced by the total. The symmetry rule removes duplicate states where buckets are merely renamed. The "failed in an empty bucket, stop" rule is safe because all empty buckets are equivalent.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    vector<int> nums;
    vector<int> buckets;
    int target = 0;

    bool dfs(int index) {
        if (index == (int)nums.size()) return true;

        int value = nums[index];
        unordered_set<int> tried;
        for (int b = 0; b < (int)buckets.size(); ++b) {
            if (buckets[b] + value > target) continue;
            if (tried.count(buckets[b])) continue;
            tried.insert(buckets[b]);

            buckets[b] += value;
            if (dfs(index + 1)) return true;
            buckets[b] -= value;

            if (buckets[b] == 0) break;
        }
        return false;
    }

public:
    bool canPartitionKSubsets(vector<int> nums_, int k) {
        nums = std::move(nums_);
        int total = accumulate(nums.begin(), nums.end(), 0);
        if (k <= 0 || k > (int)nums.size() || total % k != 0) return false;

        target = total / k;
        sort(nums.begin(), nums.end(), greater<int>());
        if (nums[0] > target) return false;

        buckets.assign(k, 0);
        return dfs(0);
    }
};

int main() {
    Solution sol;
    cout << boolalpha;
    cout << sol.canPartitionKSubsets({4, 3, 2, 3, 5, 2, 1}, 4) << "\n"; // true
    cout << sol.canPartitionKSubsets({1, 2, 3, 4}, 3) << "\n";           // false
    cout << sol.canPartitionKSubsets({1, 1, 1, 1}, 2) << "\n";           // true
    cout << sol.canPartitionKSubsets({2, 2, 2, 2, 3, 4, 5}, 4) << "\n";  // false
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(k^n) worst case | Each number can go into one of `k` buckets; pruning cuts most cases. |
| Space | O(n + k) | Recursion depth is `n`; buckets array has `k` entries. |

## 7. Edge Cases & Common Mistakes

- `total % k != 0`: impossible, return `false`.
- A number larger than `target`: impossible, return `false`.
- `k == 1`: always true if the input is non-empty, because the only group is the whole array.
- `k > n`: cannot form non-empty equal groups, return `false`.
- Sort descending for faster pruning.
- Use the `tried` set per recursion level so equal buckets are not tested twice.
- The `break` after a failed empty bucket is an important optimisation; explain why it is safe.
- Positive numbers are assumed; zeros would make empty-bucket reasoning trickier but still work.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Partition Equal Subset Sum** - `k = 2` and only need one subset - reduce to subset-sum DP in O(n * total).
- **Split Array Largest Sum** - split into `k` contiguous parts and minimise the largest sum - binary search the answer plus greedy counting.
- **Fair distribution of work to k workers** - minimise the maximum bucket sum, not reach an exact target - binary search or DFS with pruning.
- **Partition to K Equal Sum Subsets with repeated numbers** - duplicates are common - sort, skip identical values at the same level, and use bucket symmetry.
- **Count the number of valid partitions** - do not stop at the first success - remove the early `return true` and accumulate counts.
- **3-Partition problem** - exactly three equal-sum groups - the same bucket DFS with `k = 3`; it is NP-hard in general.
- **Reverse the problem: given k and target, build an array that can be partitioned** - construct numbers whose total is `k * target` - generate groups first and shuffle them.
- **Assign cookies / tasks with capacity limits** - each bucket has a different capacity - remove the equal-target assumption and check each capacity.
- **Minimum number of buckets** - find the smallest `k` that works - binary search `k` and call this decision function.

## 9. Quick Revision Notes

- Early checks: divisibility, `k <= n`, max value <= target.
- Sort descending, then place numbers one by one.
- Track current sums of `k` buckets, never exceed target.
- Skip equal bucket sums at the same level.
- If placing into an empty bucket fails, break out of the loop.

## 10. Interview Tips

- State the necessary conditions before any recursion; they eliminate many impossible cases.
- Explain bucket symmetry with "two empty buckets are the same choice".
- Draw the sorted example and show buckets reaching the target exactly.
- Mention that the problem is NP-hard, so exponential time with pruning is expected.
