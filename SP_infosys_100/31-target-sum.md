# 31. Target Sum (count ways)

**Difficulty:** Medium | **Pattern:** 0/1 Subset-Sum Knapsack (counting) | **One-line idea:** Turn plus/minus signs into choosing a positive group whose sum is `(total + target) / 2`, then count how many such groups exist.

## 1. Problem (simple words)

You are given a list of numbers and a `target`. For each number, you must put either a `+` or a `-` in front of it. After that, add everything up. Count how many different sign choices give the `target`.

**Real-life example:** Imagine you have gift cards with fixed amounts. For each card, you either add it to your balance or pay it back. You want to know how many different choices make your final balance exactly `target`.

**What we need to return:** The number of valid sign assignments.

**Input/constraints in plain words:**
- `nums` is a list of numbers.
- `target` is the final value we want.
- Each number must get exactly one sign: `+` or `-`.
- Different positions count separately, even if values are equal.
- If the total sum is not too big, we can use a counting table (a table that remembers how many ways to make each sum).

## 2. Sample Input / Output

Example 1:

```text
Input: nums = [1, 1, 1, 1, 1], target = 3
Output: 5
Explanation: Put minus on one of the five positions and plus on others.
4 * (+1) + 1 * (-1) = 3. There are 5 choices.
```

Example 2:

```text
Input: nums = [1, 2, 3], target = 0
Output: 2
Explanation: +1 +2 -3 = 0 and -1 -2 +3 = 0.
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
Explanation: Each 0 can be +0 or -0. That gives 2 choices per zero, so 2^5 = 32.
```

## 3. Brute Force Idea

Try every possible sign choice for every number. Each number has 2 choices, so total possibilities grow very fast: `2 * 2 * ... * 2`. This becomes too slow for bigger lists because we repeat the same work many times.

## 4. Optimal Approach (step by step)

### The simple idea

Split numbers into two groups: numbers with `+` and numbers with `-`. With a small math trick, the problem becomes: "How many groups of numbers add up to a special number?" Then we use a counting table where `dp[s]` means "number of ways to make sum `s`".

### Real-life analogy

Think of putting some gift cards into a "plus basket". Everything not in that basket goes to the "minus basket". If you know the total of all cards and the final balance you want, the plus basket must have one exact total.

### Step-by-step procedure

1. **Find the total sum.** Add all numbers in `nums` and call it `total`.
   - Why: we need it for the formula.
2. **Check impossible cases.**
   - If `abs(target) > total`, return `0`. You cannot reach a target bigger than all numbers added.
   - If `(total + target)` is odd, return `0`. The needed plus-group sum would not be a whole number.
3. **Compute the needed sum.** `needed = (total + target) / 2`.
   - Why: plus group minus minus group is `target`, and both together are `total`, so plus group must be `needed`.
4. **Create the counting table.** Make `dp[0...needed]` filled with `0`, and set `dp[0] = 1`.
   - Why: there is exactly 1 way to make sum 0 - choose nothing.
5. **Process each number.** For each `num`, go from `s = needed` down to `num` and do `dp[s] += dp[s - num]`.
   - Why backward? So each number is used only once. Going forward would reuse the same number many times.
6. **Return the answer.** `dp[needed]` is the number of ways.

### Small example: see data change

Example: `nums = [1, 1, 1, 1, 1]`, `target = 3`.

`total = 5`, `(5+3)` is even, `needed = (5+3)/2 = 4`.

| Step | Current number | `dp` for sums 0..4 (ways) | What happened |
|------|----------------|---------------------------|---------------|
| Start | - | `[1, 0, 0, 0, 0]` | Only sum 0 is possible before using numbers. |
| 1 | 1 | `[1, 1, 0, 0, 0]` | We can make sum 1 by using this 1. |
| 2 | 1 | `[1, 2, 1, 0, 0]` | Sum 2 now has 1 way; sum 1 now has 2 ways. |
| 3 | 1 | `[1, 3, 3, 1, 0]` | More combinations become possible. |
| 4 | 1 | `[1, 4, 6, 4, 1]` | Ways keep growing. |
| 5 | 1 | `[1, 5, 10, 10, 5]` | `dp[4] = 5`, so 5 ways to pick 4 ones for the plus group. |

Answer is `dp[4] = 5`.

### Pseudo-code

```text
total = sum of all nums
if abs(target) > total: return 0
if (total + target) is odd: return 0

needed = (total + target) / 2
dp = array of size needed+1 filled with 0
dp[0] = 1

for each num in nums:
    for s from needed down to num:
        dp[s] = dp[s] + dp[s - num]

return dp[needed]
```

### Why this is easy to remember

- **Plus/minus becomes plus-basket.** Find how big the plus basket must be.
- **Two quick exits:** target too big, or odd `(total + target)`.
- **`dp[0] = 1`.** Empty choice is one valid way.
- **Backward loop = use each number once.**
- **Answer is `dp[needed]`.**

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

| Time | Space | Reason in plain words |
|------|-------|------------------------|
| O(n * needed) | O(needed) | For each number, we scan sums up to `needed`. We keep only one counting table. |

## 7. Edge Cases & Common Mistakes

- `abs(target) > total`: answer is `0`.
- `(total + target)` is odd: answer is `0`.
- Zeros: a zero can be `+0` or `-0`, so it can double ways.
- Do not loop sums forward; that would use the same number again.
- Equal values at different positions are different choices; this method counts them correctly.
- Negative target is fine; the same formula works after the size check.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Target Sum (yes/no version)** - only ask if possible - use true/false table instead of counts.
- **Partition Equal Subset Sum** - can we split into two equal-sum groups? - same as needed = `total/2`.
- **Minimum Subset Sum Difference** - make two groups as close as possible - find reachable sums near half.
- **Count subsets with a given sum** - direct counting, no sign trick needed.
- **Count partitions with difference d** - use `needed = (total + d)/2`.
- **Plus/minus with limited plus signs** - add another state for how many plus signs used.
- **Construct one valid assignment** - find one subset with needed sum, then mark it as plus and rest minus.
- **Unbounded version (reuse numbers)** - scan sums forward instead of backward.
- **Numbers can be negative** - use a map/dictionary by sum, because array index cannot be negative.

## 9. Quick Revision Notes

- Convert signs to a plus-group sum: `needed = (total + target) / 2`.
- Check impossible: too large target or odd sum.
- `dp[0]=1`, then for each number update sums backward.
- `dp[s] += dp[s-num]`.
- Backward means "use once"; forward means "reuse many times".

## 10. Interview Tips

- Start by saying: "I will convert sign assignment into subset-sum counting."
- Write the two equations simply: plus group minus minus group is target, and both are total.
- Mention the odd-check and size-check before coding.
- Test with zeros and with an impossible target.
