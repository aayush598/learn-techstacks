# 30. Partition Equal Subset Sum / Min Subset Sum Difference

**Difficulty:** Medium | **Pattern:** 0/1 Subset-Sum Knapsack | **One-line idea:** a boolean knapsack over possible subset sums; for equal partition, check whether sum/2 is reachable.

## 1. Problem (simple words)

### Main problem: Partition Equal Subset Sum

Given an array of positive integers `nums`, decide if it can be split into two subsets whose sums are equal.

Each element goes into exactly one of the two subsets.

- Input: integer array nums.
- Output: true if an equal partition exists, else false.
- Constraints: n up to about 200, values up to about 100, so total sum up to about 20000.

If the total sum is odd, equal halves are impossible immediately.

### Second problem: Minimum Subset Sum Difference

Split the array into two subsets so that the absolute difference of their sums is as small as possible. Return that minimum difference. A complete solution for this is in Section 8.

## 2. Sample Input / Output

Example 1 (equal partition):

```text
Input: nums = [1, 5, 11, 5]
Output: true
Explanation: Total is 22. Subset [11] and subset [1, 5, 5] both sum to 11.
```

Example 2 (equal partition):

```text
Input: nums = [1, 2, 3, 5]
Output: false
Explanation: Total is 11, which is odd, so equal halves are impossible.
```

Example 3 (equal partition):

```text
Input: nums = [2, 2, 3, 5]
Output: false
Explanation: Total is 12 and half is 6, but no subset sums to 6.
```

Example 4 (minimum difference):

```text
Input: nums = [1, 6, 11, 5]
Output: 1
Explanation: Total is 23. The best subset sums to 11, so the difference is 23 - 2*11 = 1.
```

## 3. Brute Force Idea

For the equal partition, try every subset and check whether its sum is half of the total. There are 2^n subsets, which is too slow for n = 200. For the minimum difference, the same problem appears: try every subset and track the best difference. Again O(2^n).

## 4. Optimal Approach (step by step)

Pattern: 0/1 subset-sum knapsack. The "weight" of each item is its value, and the "capacity" is the target sum.

### Equal partition

1. Compute `total = sum(nums)`. If `total` is odd, return false.
2. Set `target = total / 2`. We need a subset that sums exactly to target.
3. Create a boolean array `dp` of size `target + 1`. `dp[s]` is true if sum s can be made.
4. `dp[0] = true`, because the empty subset makes sum 0.
5. For each number `num`:
   - Traverse sums from `target` down to `num`.
   - If `dp[s - num]` is true, then `dp[s]` becomes true.
   - Traversing downward is required so each number is used at most once.
6. Return `dp[target]`.

Why it works: this is the classic 0/1 knapsack. Each item can be taken or skipped. The backward scan prevents using the same item twice in one update.

Dry run on nums = [1, 5, 11, 5], target = 11:

| After item | Reachable sums (up to 11) |
|------------|---------------------------|
| start | 0 |
| 1 | 0, 1 |
| 5 | 0, 1, 5, 6 |
| 11 | 0, 1, 5, 6, 11 |
| 5 | 0, 1, 5, 6, 10, 11 |

`dp[11]` is true, so the answer is true.

### Minimum subset sum difference

Let `total = sum(nums)` and `half = total / 2`. Run the same subset-sum DP up to `half`. Find the largest reachable sum `s <= half`. The other subset has sum `total - s`, so the difference is `total - 2*s`. Smaller difference means `s` as close to half as possible.

Pseudo-code:

```text
total = sum(nums)
if total is odd: return false
target = total / 2
dp[0] = true
for num in nums:
  for s from target down to num:
    dp[s] = dp[s] or dp[s - num]
return dp[target]
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

bool canPartition(const vector<int>& nums) {
    int total = 0;
    for (int x : nums) total += x;
    if (total % 2 != 0) return false;

    int target = total / 2;
    vector<char> dp(target + 1, false);
    dp[0] = true;

    for (int num : nums) {
        for (int s = target; s >= num; --s) {
            if (dp[s - num]) dp[s] = true;
        }
    }

    return dp[target];
}

int main() {
    cout << boolalpha;
    cout << canPartition({1, 5, 11, 5}) << "\n";
    cout << canPartition({1, 2, 3, 5}) << "\n";
    cout << canPartition({2, 2, 3, 5}) << "\n";
    cout << canPartition({}) << "\n";
    return 0;
}
```

Output:

```text
true
false
false
true
```

The empty array is considered splittable into two empty subsets, so the answer is true. If your judge defines it differently, handle the empty case at the start.

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n * target) | O(target) | Each item scans the sums up to target once. target is at most total/2. |

For the minimum difference, the time is also O(n * total/2) and the space is O(total/2).

## 7. Edge Cases & Common Mistakes

- Odd total: immediately false for equal partition.
- Empty array: total 0, target 0, `dp[0]` is true. Decide the expected answer per problem statement.
- Zeros in the array: they do not change reachable sums, but they still count as elements. The DP is unaffected.
- Negative numbers: the standard subset-sum DP assumes non-negative values. If negatives are allowed, shift values or use a different formulation.
- Always scan sums backward in 0/1 knapsack. A forward scan allows reusing the same item multiple times, which is a different problem.
- Loop bound `s >= num` stops at `num` inclusive. Do not go below `num`.
- For minimum difference, scan from half downward and take the first reachable s.
- The difference formula is `total - 2*s`, not `total - s`.
- In C++, `total` can be large in other variants; use an appropriate integer type.

## 8. Pattern Family / Variations

- **Minimum Subset Sum Difference** - minimize `total - 2*s` over reachable `s <= total/2` - reuse the same DP and scan downward from half for the first reachable sum. Complete code:

```cpp
#include <bits/stdc++.h>
using namespace std;

int minSubsetDiff(const vector<int>& nums) {
    int total = 0;
    for (int x : nums) total += x;
    int half = total / 2;
    vector<char> dp(half + 1, false);
    dp[0] = true;

    for (int num : nums) {
        for (int s = half; s >= num; --s) {
            if (dp[s - num]) dp[s] = true;
        }
    }

    int best = 0;
    for (int s = half; s >= 0; --s) {
        if (dp[s]) { best = s; break; }
    }
    return total - 2 * best;
}

int main() {
    cout << minSubsetDiff({1, 6, 11, 5}) << "\n";
    cout << minSubsetDiff({1, 2, 3, 4}) << "\n";
    cout << minSubsetDiff({3, 1, 4, 2, 2}) << "\n";
    return 0;
}
```

- **Subset Sum equals target** - the direct template, return `dp[target]` - same code without the even check.
- **Target Sum (count ways)** - assign plus or minus to reach a target - transform to subset sum and count with additions instead of booleans.
- **Partition to K Equal Sum Subsets** - split into k equal parts - backtracking with sorting and pruning, or bitmask DP for small n.
- **Last Stone Weight II** - smash stones and minimize the remaining weight - exactly the minimum subset difference.
- **Count subsets with a given sum** - replace boolean OR with `dp[s] += dp[s-num]` - remember the base `dp[0] = 1`.
- **Minimum number of coins / items to reach a sum** - use min instead of OR - 0/1 if each item is used once, unbounded if repeats are allowed.
- **Reverse the problem: find an array with a given partition answer** - construct numbers whose reachable sums include the target - usually a constructive exercise; balance the two sides.
- **Partition with a limit on subset size** - add a dimension for count - state `(sum, count)`.
- **Multi-dimensional knapsack** - each item has two weights - add another capacity dimension.

## 9. Quick Revision Notes

- Equal partition: total must be even, target = total/2.
- `dp[s]` = can we make sum s using some processed items.
- `dp[0] = true`; scan sums backward for 0/1 items.
- Answer equal partition: `dp[target]`.
- Minimum difference: largest reachable `s <= total/2`, answer `total - 2*s`.
- Time O(n * target), space O(target).

## 10. Interview Tips

- Say the reduction first: equal partition is subset sum with target total/2.
- Explain why the backward scan prevents reuse. This is a favorite follow-up.
- Mention the odd-sum early exit before any DP.
- Time budget: about 10 minutes for equal partition, 3 more minutes for minimum difference. Test empty, odd total, and zeros.
