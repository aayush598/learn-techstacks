# 31. Target Sum (count ways)

**Difficulty:** Medium | **Pattern:** 0/1 Subset-Sum Knapsack (counting) | **One-line idea:** turn plus/minus signs into choosing a positive subset P; P must sum to (total + target) / 2, then count subsets with that sum.

## 1. Problem (simple words)

You are given an array of integers `nums` and an integer `target`. For each number, choose either a plus sign or a minus sign in front of it. Count how many different sign assignments make the final expression equal to `target`.

- Input: integer array nums and integer target.
- Output: number of valid sign assignments.
- Constraints: n up to about 20 for brute force, n up to about 1000 for DP; values and total sum are moderate.

Different sign choices are counted separately even if they produce the same numbers. If two equal values are at different positions, choosing plus for the first versus the second gives two different assignments.

## 2. Sample Input / Output

Example 1:

```text
Input: nums = [1, 1, 1, 1, 1], target = 3
Output: 5
Explanation: Choose four plus signs and one minus sign. There are 5 positions for the minus sign.
```

Example 2:

```text
Input: nums = [1, 2, 3], target = 0
Output: 2
Explanation: +1 +2 -3 = 0 and -1 -2 +3 = 0. Two assignments.
```

Example 3:

```text
Input: nums = [1, 2, 3], target = 6
Output: 1
Explanation: Only +1 +2 +3 = 6 works.
```

Example 4 (zeros):

```text
Input: nums = [0, 0, 0, 0, 0], target = 0
Output: 32
Explanation: Each zero can be plus or minus, so 2^5 = 32 assignments.
```

## 3. Brute Force Idea

Try both signs for every number using recursion. There are 2^n sign assignments, and each is checked in O(n), so the time is O(n * 2^n). This is fine only for n up to about 20. For larger n, use the subset-sum transformation and DP.

## 4. Optimal Approach (step by step)

Pattern: reduce to 0/1 subset-sum counting.

Let `P` be the set of numbers with a plus sign, and `N` the set with a minus sign.

We need:

```text
sum(P) - sum(N) = target
sum(P) + sum(N) = total
```

Add the two equations:

```text
2 * sum(P) = total + target
sum(P) = (total + target) / 2
```

So the problem becomes: count subsets of `nums` whose sum equals `needed = (total + target) / 2`.

Conditions for a valid reduction:

- If `abs(target) > total`, it is impossible because even all plus signs cannot reach it.
- If `(total + target)` is odd, the division is not an integer, so return 0.
- `needed` must be between 0 and total.

Counting DP:

Let `dp[s]` = number of ways to choose a subset summing to s.

- `dp[0] = 1`: the empty subset is one way to make 0.
- For each number `num`, scan sums from `needed` down to `num`.
- `dp[s] += dp[s - num]`.
- The backward scan keeps each number usable at most once (0/1 knapsack).
- Answer is `dp[needed]`.

Why zeros matter: a zero can be included or not, doubling the number of subsets with the same sum. The DP handles this automatically because `dp[s] += dp[s]` when `num = 0`, but the loop must include s = 0. With `for (int s = needed; s >= num; --s)` and `num = 0`, the loop reaches 0 and doubles `dp[0]`. This correctly counts plus and minus choices for each zero.

Dry run on nums = [1, 1, 1, 1, 1], target = 3:

- total = 5, needed = (5 + 3) / 2 = 4.
- Count subsets of sum 4 from five ones: choose 4 of the 5 positions, so C(5,4) = 5.
- Answer 5.

Pseudo-code:

```text
total = sum(nums)
if abs(target) > total: return 0
if (total + target) % 2 != 0: return 0
needed = (total + target) / 2
dp[0] = 1
for num in nums:
  for s from needed down to num:
    dp[s] += dp[s - num]
return dp[needed]
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int findTargetSumWays(const vector<int>& nums, int target) {
    int total = 0;
    for (int x : nums) total += x;
    if (abs(target) > total) return 0;
    if ((total + target) % 2 != 0) return 0;

    int needed = (total + target) / 2;
    vector<int> dp(needed + 1, 0);
    dp[0] = 1;

    for (int num : nums) {
        for (int s = needed; s >= num; --s) {
            dp[s] += dp[s - num];
        }
    }

    return dp[needed];
}

int main() {
    cout << findTargetSumWays({1, 1, 1, 1, 1}, 3) << "\n";
    cout << findTargetSumWays({1, 2, 3}, 0) << "\n";
    cout << findTargetSumWays({1, 2, 3}, 6) << "\n";
    cout << findTargetSumWays({0, 0, 0, 0, 0}, 0) << "\n";
    cout << findTargetSumWays({1}, 2) << "\n";
    return 0;
}
```

Output:

```text
5
2
1
32
0
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n * needed) | O(needed) | Each item scans sums up to needed once. needed is at most (total + target)/2. |

## 7. Edge Cases & Common Mistakes

- `abs(target) > total`: return 0 immediately.
- `total + target` odd: return 0, because the target subset sum would be fractional.
- Negative target: the formula still works because `total + target` can be non-negative if the target is reachable. The `abs` check catches impossible cases.
- Zeros: they double the count. Make sure the loop includes s = 0 for num = 0; otherwise the zero choices are lost.
- Scan backward for 0/1 items. A forward scan would count reusing the same number.
- Do not confuse equal values at different positions. The DP counts positions, which is correct.
- If the problem asks for boolean feasibility instead of count, use OR instead of addition.
- The answer can be large. In C++, use `long long` for counts if needed.
- Do not return 0 too early for target 0 with an empty array; total 0 and needed 0 gives `dp[0] = 1`, which is one assignment (the empty expression).

## 8. Pattern Family / Variations

- **Target Sum (boolean version)** - only ask whether any assignment works - use a boolean knapsack, or the same DP with OR.
- **Partition Equal Subset Sum** - target 0 after assigning no signs? Actually check whether a subset sums to total/2 - the same subset-sum template with a boolean array.
- **Minimum Subset Sum Difference** - minimize `total - 2*s` over reachable s - scan the reachable sums near half.
- **Count subsets with a given sum** - the direct counting template - remove the sign transformation.
- **Count partitions into two subsets with difference d** - choose a positive subset summing to `(total + d)/2` - same formula with d instead of target.
- **Plus/minus with a limit on the number of plus signs** - add a count dimension - state `(sum, plus_count)`.
- **Reverse the problem: construct one valid assignment** - find a subset summing to needed, then assign plus to it and minus to the rest - reconstruct the subset from the DP.
- **Unbounded version (each number can be used many times)** - scan sums forward instead of backward - this counts combinations with repetition.
- **Target Sum with negative numbers allowed** - shift all values by an offset or use a hash map keyed by sum, because array indices cannot be negative.

## 9. Quick Revision Notes

- Plus set P, minus set N: `sum(P) - sum(N) = target`, `sum(P) + sum(N) = total`.
- `needed = (total + target) / 2`.
- Return 0 if `abs(target) > total` or the numerator is odd.
- `dp[s]` = number of subsets summing to s; `dp[0] = 1`.
- Scan sums backward for 0/1 counting; `dp[s] += dp[s-num]`.
- Zeros double the count and must be handled by including s = 0.

## 10. Interview Tips

- Derive the subset-sum transformation on the board. This is the main trick.
- Mention the two early exits before coding.
- Explain the backward scan and how zeros behave.
- Time budget: about 12 minutes. Test target 0, target larger than total, and an array of zeros.
