# 16. Aggressive Cows

**Difficulty:** Medium | **Pattern:** Binary Search on the Answer + Greedy Check | **One-line idea:** Guess a minimum distance, then greedily check whether `c` cows can be placed that far apart.

## 1. Problem (simple words)

There are `n` stalls at given positions on a line, and you have `c` cows.
Place every cow in a different stall so that the **minimum distance between any two cows
is as large as possible**. Return that largest possible minimum distance.

Input: an array `stalls` of positions and an integer `c` (number of cows).
Output: one integer, the maximum achievable minimum distance.

Constraints: `2 <= n <= 10^5`, `2 <= c <= n`, `0 <= stalls[i] <= 10^9`.
The stall positions may be given in any order.

## 2. Sample Input / Output

Example 1:
```
Input: stalls = [1, 2, 4, 8, 9], c = 3
Output: 3
Explanation: Place cows at 1, 4, 8. The gaps are 3 and 4, so the minimum is 3.
```

Example 2:
```
Input: stalls = [1, 2, 3, 4, 5], c = 2
Output: 4
Explanation: Place cows at 1 and 5 for a distance of 4, the largest possible.
```

Example 3:
```
Input: stalls = [1, 2, 8], c = 3
Output: 1
Explanation: With all three stalls used, the gaps are 1 and 6, so the minimum is 1.
```

## 3. Brute Force Idea

Try every possible minimum distance `d` and check placement.
Or try every combination of `c` stalls and compute the minimum gap.
Both approaches are exponential or `O(n^c)` and far too slow.

## 4. Optimal Approach (step by step)

Name: **Binary search on the answer + greedy check** (the shared pattern with
Split Array Largest Sum, Painter's Partition, Allocate Books,
K-th Smallest Pair Distance, and Minimize Max Distance to Gas Station).

Observation: if cows can be placed with minimum distance `d`, they can also be placed
with any smaller distance. So feasibility is monotonic, and we can binary search `d`.

Steps:
1. Sort the stall positions.
2. Set `low = 1` and `high = stalls[-1] - stalls[0]`.
3. For a guessed distance `d`, place the first cow at the first stall.
   Then walk right and place the next cow at the first stall that is at least `d`
   away from the last placed cow. Count how many cows fit.
4. If the count is at least `c`, the guess works, so search higher (`low = mid + 1`).
   Otherwise search lower (`high = mid - 1`).
5. The answer is the largest feasible `d`.

Greedy is optimal here: always placing a cow as early as possible leaves the most
room for the remaining cows.

Dry run on sample 1, `stalls = [1,2,4,8,9]`, `c = 3`:

| Guess `d` | Placement | Cows | Feasible |
|-----------|-----------|------|----------|
| 4 | 1, 8 | 2 | No |
| 3 | 1, 4, 8 | 3 | Yes |
| 4 again after range narrows | - | - | - |

Binary search ends with `3`.

Pseudo-code:
```
sort(stalls)
lo, hi, ans = 1, stalls[-1] - stalls[0], 0
while lo <= hi:
    mid = (lo + hi) // 2
    if can_place(mid):
        ans = mid
        lo = mid + 1
    else:
        hi = mid - 1
return ans
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

bool canPlace(const vector<int>& stalls, int c, int dist) {
    int cows = 1;
    int last = stalls[0];
    for (int i = 1; i < static_cast<int>(stalls.size()); ++i) {
        if (stalls[i] - last >= dist) {
            ++cows;
            last = stalls[i];
            if (cows >= c) return true;
        }
    }
    return false;
}

int aggressiveCows(vector<int> stalls, int c) {
    if (c <= 1) return 0;
    sort(stalls.begin(), stalls.end());

    int lo = 1;
    int hi = stalls.back() - stalls.front();
    int ans = 0;

    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (canPlace(stalls, c, mid)) {
            ans = mid;
            lo = mid + 1;
        } else {
            hi = mid - 1;
        }
    }

    return ans;
}

int main() {
    cout << aggressiveCows({1, 2, 4, 8, 9}, 3) << "\n"; // 3
    cout << aggressiveCows({1, 2, 3, 4, 5}, 2) << "\n"; // 4
    cout << aggressiveCows({1, 2, 8}, 3) << "\n";       // 1
    return 0;
}
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n log n + n log D) | O(1) extra | Sorting costs `n log n`; each check is `O(n)`, done `log D` times where `D` is the position range. |

## 7. Edge Cases & Common Mistakes

- `c = 1`: there is no pair, so return `0` (or the problem may define it differently).
- `c = n`: the answer is the smallest gap between neighbouring sorted stalls.
- Unsorted input must be sorted first; forgetting this breaks the greedy scan.
- Use `>= dist`, not `> dist`, when comparing gaps.
- Binary search bounds: starting `low` at `0` is fine too, but `1` avoids pointless checks.
- Duplicate stall positions would make a minimum distance of `0`; handle if allowed.
- Large positions need 64-bit types in C++ for arithmetic if needed.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Split Array Largest Sum** - minimise the maximum part sum - same binary search, different check.
- **Painter's Partition / Allocate Books** - minimise the maximum workload - the same template with a sum-based check.
- **Minimize Max Distance to Gas Station** - add stations to reduce the largest gap - binary search on a floating-point gap.
- **K-th Smallest Pair Distance** - find the k-th smallest pair distance - binary search the distance and count pairs.
- **Capacity to Ship Packages Within D Days** - minimise capacity - check days needed.
- **Koko Eating Bananas** - minimise speed - check total hours.
- **Maximum Minimum Difference** - same as Aggressive Cows on any array - sort and binary search.
- **Reverse the problem:** place `c` cows to **minimise** the maximum gap - binary search the maximum gap and check coverage.
- **Constraint change:** stalls on a circle - double the array or handle wrap-around when computing gaps.
- **Magnetic Force Between Two Balls** - the LeetCode version of this exact problem.

## 9. Quick Revision Notes

- Sort the stalls.
- Binary search the distance from `1` to `max - min`.
- Greedy check: place a cow whenever the gap is at least `d`.
- Feasible if at least `c` cows fit.
- Move `low = mid + 1` when feasible to maximise `d`.
- Time is `O(n log n + n log D)`.

## 10. Interview Tips

- Say why the answer is monotonic: a smaller gap is always easier.
- Explain the greedy placement in one sentence: place each cow as early as possible.
- Mention the sort and the resulting complexity.
- Test `c = 2` and `c = n` to show boundary handling.
