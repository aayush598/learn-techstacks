# 21. Minimize Max Distance to Gas Station

**Difficulty:** Hard | **Pattern:** Binary Search on the Answer + Greedy Count | **One-line idea:** Guess a maximum gap, count how many stations are needed to keep every gap under it, and binary search the smallest feasible gap.

## 1. Problem (simple words)

You have gas stations on a road. The distance between two nearby stations can be big. You are allowed to add `k` new stations anywhere on the road. After adding them, look at every gap between two nearby stations. We want the biggest gap to be as small as possible.

**Real-life example:** Imagine water taps on a long street. You can add a few more taps. You want no person to be too far from the next tap.

**What we need to return:** The smallest possible value of the biggest gap.

**Input/constraints in plain words:**
- `stations` is a list of station positions on a line.
- `k` is how many new stations you can add.
- New stations can be placed at decimal positions, like 4.5.
- Stations are already on the road; we only add new ones.
- A very small decimal error (like 0.000001) is accepted.

## 2. Sample Input / Output

Example 1:
```
Input: stations = [1, 2, 3, 4, 5], k = 1
Output: 1.0
Explanation: All gaps are already 1. Adding 1 station cannot make the biggest gap smaller than 1.
```

Example 2:
```
Input: stations = [1, 10], k = 1
Output: 4.5
Explanation: Put one station at 5.5. The gap of 9 becomes 4.5 and 4.5.
```

Example 3:
```
Input: stations = [1, 10], k = 2
Output: 3.0
Explanation: Put stations at 4 and 7. Gaps become 3, 3, 3.
```

## 3. Brute Force Idea

Try every possible place to put the `k` new stations, then check the biggest gap. This does not work well because stations can be placed at decimal positions, so there are endless choices. Even trying many choices would be too slow.

## 4. Optimal Approach (step by step)

### The simple idea

Instead of choosing positions directly, guess a gap size `d`. Ask: "If I do not allow any gap bigger than `d`, how many new stations do I need?" If I need `k` or fewer, `d` is possible. If a small `d` is possible, a bigger `d` is also possible. So we can try middle values again and again to find the smallest possible `d`. This trying-middle-values method is called binary search on the answer (a way to quickly find a value by checking the middle).

### Real-life analogy

Think of cutting a long rope into pieces. If every piece must be at most 3 meters, a very long rope needs more cuts. If you allow 10 meters, you need fewer cuts. We want the smallest allowed piece size that needs at most `k` cuts.

### Step-by-step procedure

1. **Sort station positions.** We only care about gaps between neighbors.
2. **Find the biggest current gap.** Call it `hi`. The answer is between `0` and `hi`.
3. **Pick a middle gap `mid`.** This is our guess for the allowed maximum gap.
4. **Count needed stations for `mid`.** For each original gap `g`, split it into pieces of size at most `mid`. The number of new stations inside this gap is `ceil(g / mid) - 1`. For example, gap 9 with `mid = 4.5` needs `ceil(9/4.5)-1 = 1`.
5. **Decide the search direction.** If total needed stations `<= k`, `mid` is possible, so try smaller: `hi = mid`. Otherwise `mid` is too strict, so try bigger: `lo = mid`.
6. **Repeat many times.** Because `mid` can be decimal, repeat about 100 times for good accuracy.
7. **Return `hi`.** After enough repeats, `hi` is very close to the best answer.

### Small example: see data change

Example 2: `stations = [1, 10]`, `k = 1`, original gap `g = 9`.

| Step | Current guess `mid` | Stations needed `ceil(9/mid)-1` | Needed <= 1? | What happened |
|------|----------------------|----------------------------------|--------------|---------------|
| 1 | 4.5 | 1 | Yes | Possible, try smaller: `hi = 4.5` |
| 2 | 2.25 | 3 | No | Too strict, try bigger: `lo = 2.25` |
| 3 | 3.375 | 2 | No | Still too strict: `lo = 3.375` |
| 4 | 3.9375 | 2 | No | Still too strict: `lo = 3.9375` |
| 5 | 4.21875 | 2 | No | Close, but still not enough: `lo = 4.21875` |
| ... | ... | ... | ... | Keeps getting closer to 4.5 |
| Final | ~4.5 | 1 | Yes | Answer is `4.5` |

### Pseudo-code

```text
sort stations
lo = 0
hi = biggest gap between neighboring stations

repeat 100 times:
    mid = (lo + hi) / 2
    needed = 0
    for each gap g between neighbors:
        needed = needed + ceil(g / mid) - 1
        if needed > k: break

    if needed <= k:
        hi = mid        # mid is possible, try smaller
    else:
        lo = mid        # mid is too small, need bigger gap

return hi
```

### Why this is easy to remember

- **Guess and check:** guess a gap, count stations needed.
- **Bigger gap = easier:** if a gap limit works, any larger limit also works.
- **Cut formula:** gap `g`, limit `d` needs `ceil(g/d)-1` new stations.
- **Decimal search:** repeat many times instead of looking for an exact whole number.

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

| Time | Space | Why in plain words |
|------|-------|--------------------|
| O(n log n + n * 100) | O(1) extra | We sort once. Then we repeat about 100 guesses, and each guess checks every gap once. |

## 7. Edge Cases & Common Mistakes

- **`k = 0`:** you cannot add stations, so answer is the biggest existing gap.
- **All stations at same position:** biggest gap is 0; return 0 to avoid dividing by zero.
- **Use `ceil(g/mid)-1`:** do not use normal whole-number division. Exact multiples need careful handling.
- **Decimal search:** use about 100 rounds or a small error limit like `1e-6`.
- **Big counts:** needed stations can be large, so use a 64-bit number in C++.
- **Early break:** if `needed > k`, stop checking more gaps for this guess.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Aggressive Cows** - make the smallest distance as big as possible. Same guess-and-check idea.
- **Split Array Largest Sum** - make the biggest part sum as small as possible. Same check pattern with whole numbers.
- **Painter's Partition / Allocate Books** - make the biggest workload as small as possible. Same greedy check.
- **K-th Smallest Pair Distance** - count pairs within a distance. Same "count under a limit" idea.
- **Capacity to Ship Packages Within D Days** - find smallest ship capacity. Count days needed for a guess.
- **Koko Eating Bananas** - find smallest eating speed. Count hours needed for a guess.
- **Minimum Speed to Arrive on Time** - find smallest speed. Check arrival time for a guess.
- **Cutting Ribbons** - make ribbon length as big as possible. Binary search with a count check.

## 9. Quick Revision Notes

- Sort stations and look at neighbor gaps.
- Guess a maximum gap `d`.
- Needed stations for gap `g` is `ceil(g/d)-1`.
- If total needed `<= k`, try smaller `d`; else try bigger `d`.
- Repeat ~100 times for decimal answer.

## 10. Interview Tips

- Say: "I will guess an answer and write a check function."
- Explain the `ceil(g/d)-1` formula with one small gap.
- Mention decimal accuracy (100 rounds or `1e-6`).
- Test `k=0`, same positions, and one big gap.
