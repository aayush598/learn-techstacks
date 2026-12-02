# 15. Split Array Largest Sum

**Difficulty:** Hard | **Pattern:** Binary Search on the Answer + Greedy Check | **One-line idea:** Guess the largest allowed sum, then check if the array can be split into `m` parts within that limit.

## 1. Problem (simple words)

You are given an array of **non-negative** integers `nums` and an integer `m`.
Split the array into exactly `m` **non-empty contiguous** parts.
Among all ways to split, return the **smallest possible value of the largest part sum**.

Input: `nums` and `m`.
Output: one integer, the minimised maximum part sum.

Constraints: `1 <= n <= 10^5`, `0 <= nums[i] <= 10^9`, and `1 <= m <= n`.
Sums can be large, so use 64-bit integers in C++.

## 2. Sample Input / Output

Example 1:
```
Input: nums = [7, 2, 5, 10, 8], m = 2
Output: 18
Explanation: Split as [7,2,5] and [10,8]. The larger sum is 14 vs 18, so the answer is 18.
```

Example 2:
```
Input: nums = [1, 2, 3, 4, 5], m = 2
Output: 9
Explanation: Best split is [1,2,3] and [4,5], giving max(6, 9) = 9.
```

Example 3:
```
Input: nums = [1, 4, 4], m = 3
Output: 4
Explanation: Every part is one element, so the largest is max(1, 4, 4) = 4.
```

## 3. Brute Force Idea

Try every possible placement of `m - 1` cut points and compute the largest part.
This is exponential (or `O(n^(m-1))`), so it is far too slow.
Even a DP over cut positions takes `O(m * n^2)`, which is large for `10^5`.

## 4. Optimal Approach (step by step)

Name: **Binary search on the answer** (a shared pattern also used by Aggressive Cows,
Painter's Partition, Allocate Books, K-th Smallest Pair Distance, and
Minimize Max Distance to Gas Station).

The answer is a number between two easy bounds:
- `low = max(nums)`: no part can be smaller than the biggest single element.
- `high = sum(nums)`: putting everything in one part is always allowed.

For a guessed limit `L`, check greedily: can we split the array into **at most** `m`
parts, each with sum `<= L`? Greedy works because keeping each part as full as
possible uses the fewest parts. If the needed parts `<= m`, then `L` is feasible.

Binary search the smallest feasible `L`:

- If `can(L)` is true, try a smaller limit: `high = mid`.
- Else try a bigger limit: `low = mid + 1`.

Why it works: `can(L)` is monotonic. If a limit works, every larger limit also works.
That monotonic property is exactly what binary search needs.

Dry run on sample 1, `nums = [7,2,5,10,8]`, `m = 2`:

- Bounds: `low = 10`, `high = 32`.
- `mid = 21`. Greedy: [7,2,5,10]=24 > 21, so cut -> [7,2,5]=14, [10,8]=18. Parts = 2 <= 2. Feasible; `high = 21`.
- `mid = 15`. Greedy: [7,2,5]=14, [10]=10, [8]=8. Parts = 3 > 2. Not feasible; `low = 16`.
- `mid = 18`. Greedy: [7,2,5]=14, [10,8]=18. Parts = 2. Feasible; `high = 18`.
- `mid = 17`. Greedy needs 3 parts. `low = 18`. Loop ends. Answer `18`.

Pseudo-code:
```
lo, hi = max(nums), sum(nums)
while lo < hi:
    mid = (lo + hi) // 2
    if can_split(mid): hi = mid
    else: lo = mid + 1
return lo
```

The check:
```
parts = 1, cur = 0
for x in nums:
    if cur + x > limit:
        parts += 1
        cur = x
    else:
        cur += x
return parts <= m
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

bool canSplit(const vector<int>& nums, int m, long long limit) {
    int parts = 1;
    long long cur = 0;
    for (int x : nums) {
        if (cur + x > limit) {
            ++parts;
            cur = x;
        } else {
            cur += x;
        }
    }
    return parts <= m;
}

int splitArray(const vector<int>& nums, int m) {
    long long lo = 0;
    long long hi = 0;
    for (int x : nums) {
        lo = max(lo, static_cast<long long>(x));
        hi += x;
    }

    while (lo < hi) {
        long long mid = lo + (hi - lo) / 2;
        if (canSplit(nums, m, mid)) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }
    return static_cast<int>(lo);
}

int main() {
    cout << splitArray({7, 2, 5, 10, 8}, 2) << "\n"; // 18
    cout << splitArray({1, 2, 3, 4, 5}, 2) << "\n";  // 9
    cout << splitArray({1, 4, 4}, 3) << "\n";        // 4
    return 0;
}
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n * log(sum)) | O(1) | Each feasibility check is `O(n)`; binary search runs `O(log(sum))` times. |

## 7. Edge Cases & Common Mistakes

- `m = 1`: answer is the total sum.
- `m = n`: answer is the maximum element.
- `m > n`: impossible in the usual version; return `-1` if the problem allows it.
- `low` must start at `max(nums)`, not `0`, otherwise a single big element fails.
- Use `parts <= m`, not `parts == m`; using fewer parts is fine because extra cuts
  can always be added without increasing the maximum.
- In C++, `sum` can overflow `int`; use `long long`.
- Zero values are allowed; they do not break the greedy check.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Aggressive Cows** - maximise the minimum distance between cows - the same binary search on the answer with a different check.
- **Painter's Partition / Allocate Books** - minimise the maximum pages or board length - identical greedy check to this problem.
- **Capacity to Ship Packages Within D Days** - minimise ship capacity - `can(cap)` counts days instead of parts.
- **Koko Eating Bananas** - minimise eating speed - binary search on speed with a hours check.
- **Minimum Number of Days to Make Bouquets** - minimise days - check bouquet counts.
- **Find K-th Smallest Pair Distance** - binary search on a distance - count pairs within that distance.
- **Minimize Max Distance to Gas Station** - binary search on a real-valued gap - needs precision handling.
- **Reverse the problem:** maximise the minimum part sum with `m` parts - flip the check to `parts >= m` style comparisons.
- **Constraint change:** allow empty parts - then `m > n` becomes possible and the check changes.
- **Divide Chocolate / Split Array into `m` parts with a different cost** - reuse the same template with a custom cost function.

## 9. Quick Revision Notes

- Binary search the answer between `max(nums)` and `sum(nums)`.
- Feasibility check: greedily fill parts up to `limit`; count parts.
- Feasible if `parts <= m`.
- If feasible, move `high = mid`; else `low = mid + 1`.
- Return `low` at the end.
- The check must be monotonic for binary search to be valid.

## 10. Interview Tips

- Say the two bounds first; they show you understand the search space.
- Explain why greedy uses the fewest parts, which justifies `parts <= m`.
- Mention that "at most `m` parts" is equivalent to "exactly `m` parts" here.
- Test `m = 1`, `m = n`, and arrays with zeros.
