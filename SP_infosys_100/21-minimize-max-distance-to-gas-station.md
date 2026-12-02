# 21. Minimize Max Distance to Gas Station

**Difficulty:** Hard | **Pattern:** Binary Search on the Answer + Greedy Count | **One-line idea:** Guess a maximum gap, count how many stations are needed to keep every gap under it, and binary search the smallest feasible gap.

## 1. Problem (simple words)

There is a number line with existing gas stations at given positions.
You may add **`k` new stations** anywhere (positions can be fractional).
After adding them, look at the distance between every two neighbouring stations.
Choose the positions to **minimise the largest such distance**.
Return that minimum possible maximum distance.

Input: `stations` (positions, sorted or not) and integer `k`.
Output: a floating-point number, the smallest achievable maximum gap.

Constraints: `1 <= n <= 10^5`, `0 <= stations[i] <= 10^9`, `0 <= k <= 10^5`.
Answers within `10^-6` of the true value are accepted.

This is the floating-point cousin of Split Array Largest Sum, Aggressive Cows,
Painter's Partition, Allocate Books, and K-th Smallest Pair Distance; all use the
same **binary search on the answer** template.

## 2. Sample Input / Output

Example 1:
```
Input: stations = [1, 2, 3, 4, 5], k = 1
Output: 1.0
Explanation: One new station can split one gap, but the other gaps stay 1, so the max stays 1.
```

Example 2:
```
Input: stations = [1, 10], k = 1
Output: 4.5
Explanation: Put one station at 5.5 to split the gap of 9 into two equal parts of 4.5.
```

Example 3:
```
Input: stations = [1, 10], k = 2
Output: 3.0
Explanation: Place stations at 4 and 7, giving gaps 3, 3, 3.
```

## 3. Brute Force Idea

Try every possible placement of `k` stations (positions can be real numbers, so there
are infinitely many choices) and compute the maximum gap.
This is not feasible. Even a discrete search is exponential.

## 4. Optimal Approach (step by step)

Name: **Binary search on the answer + greedy counting** (shared pattern with
Aggressive Cows, Split Array Largest Sum, Painter's Partition, Allocate Books,
and K-th Smallest Pair Distance).

Key idea: instead of choosing positions, fix a candidate maximum gap `d` and ask:
**how many new stations are needed so that every gap is `<= d`?**

For an original gap of length `g`, splitting it into pieces of size at most `d`
needs `ceil(g / d) - 1` new stations inside that gap.
Sum this over all gaps. If the total needed is `<= k`, the guess `d` is feasible.

Feasibility is monotonic: a larger `d` never needs more stations.
So binary search `d` on a real range:
- `lo = 0`, `hi = max gap between existing neighbouring stations`.
- Repeat enough times (about 100) for precision:
  - `mid = (lo + hi) / 2`.
  - If `needed(mid) <= k`, set `hi = mid`.
  - Else set `lo = mid`.
- Return `hi`.

Dry run on sample 2, `stations = [1,10]`, `k = 1`, gap `9`:

| mid | ceil(9/mid)-1 | <= 1? | Range |
|-----|----------------|-------|-------|
| 4.5 | 1 | Yes | hi=4.5 |
| 2.25 | 3 | No | lo=2.25 |
| 3.375 | 2 | No | lo=3.375 |
| 4.21875 | 2 | No | lo=4.21875 |

Answer `4.5`.

Pseudo-code:
```
sort(stations)
lo, hi = 0.0, max gap
for _ in range(100):
    mid = (lo + hi) / 2
    needed = 0
    for each gap g:
        needed += ceil(g / mid) - 1
    if needed <= k: hi = mid
    else: lo = mid
return hi
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

double minMaxDistance(vector<int> stations, int k) {
    sort(stations.begin(), stations.end());
    int n = (int)stations.size();

    double hi = 0.0;
    for (int i = 1; i < n; ++i) {
        hi = max(hi, (double)(stations[i] - stations[i - 1]));
    }

    if (hi == 0.0) return 0.0;

    double lo = 0.0;
    for (int iter = 0; iter < 100; ++iter) {
        double mid = (lo + hi) / 2.0;
        long long needed = 0;
        for (int i = 1; i < n; ++i) {
            double gap = (double)(stations[i] - stations[i - 1]);
            needed += (long long)ceil(gap / mid) - 1;
            if (needed > k) break;
        }

        if (needed <= k) {
            hi = mid;
        } else {
            lo = mid;
        }
    }

    return hi;
}

int main() {
    cout << fixed << setprecision(1);
    cout << minMaxDistance({1, 2, 3, 4, 5}, 1) << "\n";
    cout << minMaxDistance({1, 10}, 1) << "\n";
    cout << minMaxDistance({1, 10}, 2) << "\n";
    return 0;
}
```

Expected output:
```
1.0
4.5
3.0
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n log n + n * 100) | O(1) extra | Sort once; each feasibility check scans all gaps, repeated a fixed 100 times. |

## 7. Edge Cases & Common Mistakes

- `k = 0`: the answer is the largest existing gap; the search handles it.
- All stations at the same position: `hi = 0`, so return `0.0` to avoid division by zero.
- Use `ceil(gap / mid) - 1`, not integer division, to avoid an off-by-one when `gap` is an exact multiple of `mid`.
- Binary search on floating point needs a fixed iteration count or an epsilon. Use around 100 iterations for safe precision.
- `mid` can be very small; `gap / mid` may be huge, so break early when `needed > k`.
- Do not use integer division, because the answer can be fractional.
- The number of needed stations can be large; use a 64-bit type in C++.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Aggressive Cows** - maximise the minimum distance - the same template with a placement check.
- **Split Array Largest Sum** - minimise the maximum part sum - integer answer binary search.
- **Painter's Partition / Allocate Books** - minimise the maximum workload - same greedy check.
- **K-th Smallest Pair Distance** - count pairs within a distance - same "count under a threshold" idea.
- **Capacity to Ship Packages Within D Days** - minimise capacity - count days needed.
- **Koko Eating Bananas** - minimise eating speed - count hours needed.
- **Minimum Speed to Arrive on Time** - real/integer speed - check arrival time.
- **Cutting Ribbons / Koko variant** - maximise ribbon length - binary search length with a floor count.
- **Reverse the problem:** maximise the minimum gap after adding stations - flip the check and search upward.
- **Constraint change:** new stations must be at integer positions - use integer binary search instead of floating point.

## 9. Quick Revision Notes

- Sort the stations; only adjacent gaps matter.
- Binary search the answer `d` in `[0, max gap]`.
- For a gap `g`, new stations needed = `ceil(g/d) - 1`.
- Feasible when total needed `<= k`.
- Use about 100 iterations for floating-point precision.
- Return `hi` (or `lo`, they are almost equal).

## 10. Interview Tips

- Say why only adjacent gaps matter and why the answer is monotonic.
- Carefully explain the `ceil(g/d) - 1` formula with one gap example.
- Mention precision: fixed iterations or `1e-6` stopping rule.
- Test `k = 0`, equal positions, and a single gap with several stations.
