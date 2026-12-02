# 30. Partition Equal Subset Sum / Min Subset Sum Difference

**Difficulty:** Medium | **Pattern:** 0/1 Subset-Sum Knapsack (pick or skip) | **One-line idea:** Check which sums are possible using each number once; for equal partition, see if half total is possible.

## 1. Problem (simple words)

### Main problem: Partition Equal Subset Sum

You have a list of positive numbers. Can you split them into two groups so both groups have the same total sum? Each number must go into exactly one group.

**Real-life example:** You have bags of candies with different counts. You want to give two friends equal total candies without opening any bag.

**What we need to return:** `true` if equal split is possible, else `false`.

**Input/constraints in plain words:**
- `nums` is an array of positive integers.
- Array size can be up to about 200.
- Values can be up to about 100.
- Total sum can be up to about 20000.

### Second problem: Minimum Subset Sum Difference

Split the array into two groups so their sums are as close as possible. Return the smallest difference. (Code is in Section 8.)

## 2. Sample Input / Output

Example 1 (equal partition):

```text
Input: nums = [1, 5, 11, 5]
Output: true
Explanation: Total 22, half 11. Groups [11] and [1,5,5].
```

Example 2 (equal partition):

```text
Input: nums = [1, 2, 3, 5]
Output: false
Explanation: Total 11 is odd, cannot split equally.
```

Example 3 (equal partition):

```text
Input: nums = [2, 2, 3, 5]
Output: false
Explanation: Total 12, half 6, but no subset makes 6.
```

Example 4 (minimum difference):

```text
Input: nums = [1, 6, 11, 5]
Output: 1
Explanation: Best split gives sums 11 and 12, difference 1.
```

## 3. Brute Force Idea

Try every subset and check its sum. There are 2^n subsets, which is too many. For 200 numbers, brute force is impossible. We need to remember which sums are possible.

## 4. Optimal Approach (step by step)

### The simple idea

This is a 0/1 knapsack style problem (pick or skip each item once). Make a boolean array `dp` where `dp[s]` means "can we make sum `s`?" For equal partition, target is `total/2`.

### Real-life analogy

Think of a weighing scale. You have fixed weights (numbers). You want to know if you can make exactly half of total weight on one side. You try adding each weight, but each weight can be used only once.

### Step-by-step procedure

1. **Find total sum.** If total is odd, return false.
2. **Set target.** `target = total / 2`.
3. **Make dp array.** `dp[0] = true`, others false.
4. **Process each number.** For number `num`, go from `target` down to `num`.
5. **Update possible sums.** If `dp[s-num]` is true, set `dp[s] = true`. Going backward makes sure we use `num` only once.
6. **Return `dp[target]`.**

### Small example: see data change

Example 1: `nums=[1,5,11,5]`, `total=22`, `target=11`.

| Step | Number processed | Possible sums (up to 11) | What happened |
|------|------------------|--------------------------|---------------|
| 1 | start | {0} | Empty group makes sum 0 |
| 2 | 1 | {0,1} | Can make 1 |
| 3 | 5 | {0,1,5,6} | Add 5 to old sums |
| 4 | 11 | {0,1,5,6,11} | Target 11 becomes possible |
| 5 | 5 | {0,1,5,6,10,11} | More sums possible, 11 still possible |

### Pseudo-code

```text
total = sum(nums)
if total is odd: return false
target = total / 2

dp[0] = true
for num in nums:
  for s from target down to num:
    if dp[s-num] is true:
      dp[s] = true

return dp[target]
```

### Why this is easy to remember

- **Odd total = impossible.**
- **Half is the target.**
- **dp[s] means sum possible.**
- **Loop backward for 0/1 choice.** Each number used once.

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

The empty array is treated as splittable into two empty groups. If your problem says otherwise, handle it separately.

## 6. Complexity

| Time | Space | Why in plain words |
|------|-------|--------------------|
| O(n * target) | O(target) | For each number, we scan possible sums once. We keep one 1D array. |

## 7. Edge Cases & Common Mistakes

- **Odd total:** immediately false.
- **Empty array:** usually true; confirm problem statement.
- **Backward loop is required:** forward loop reuses same number many times.
- **Loop bound:** go down to `num`, not below.
- **Negative numbers:** this simple DP assumes non-negative numbers.
- **Minimum difference formula:** `total - 2*s`, not `total - s`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Minimum Subset Sum Difference** - find closest sum to half. Complete code:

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

- **Subset Sum equals target** - same DP, return whether target is reachable.
- **Target Sum (plus/minus signs)** - convert to subset sum counting.
- **Partition to K Equal Sum Subsets** - harder; backtracking or bitmask DP.
- **Last Stone Weight II** - same as minimum subset difference.
- **Count subsets with given sum** - change boolean to count.
- **Knapsack 0/1** - same pick/skip pattern with value and weight.
- **Coin Change** - related DP, but coins can be reused in unbounded version.
- **Partition with equal sum and equal size** - add size dimension.

## 9. Quick Revision Notes

- Equal partition: total even, target = total/2.
- `dp[s]` = sum `s` possible.
- Backward loop = use each number once.
- Answer: `dp[target]`.
- Min difference: `total - 2*s` for closest reachable `s <= half`.

## 10. Interview Tips

- Start with odd-total check.
- Explain why backward loop matters.
- Mention minimum subset difference as direct follow-up.
- Test odd total, empty array, and normal case.
