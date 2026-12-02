# 16. Aggressive Cows

**Difficulty:** Medium | **Pattern:** Binary Search on the Answer + Greedy Check | **One-line idea:** Guess a minimum distance, then greedily place cows to see if all cows fit.

## 1. Problem (simple words)

We have stalls at different positions on a line and `c` cows. We must place each cow in a stall. We want the cows to be as far apart as possible, in the worst case. So we maximize the minimum distance between any two cows.

**Real-life example:** You are placing security guards along a road. You want them spread out so no two guards are too close to each other.

**What we need to return:** The largest possible minimum distance.

**Input/constraints in plain words:**
- `stalls` gives stall positions.
- `c` is the number of cows.
- Each stall can hold at most one cow.
- Positions can be in any order in input.
- There are at least 2 stalls and 2 cows.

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

Try placing cows in every possible set of stalls and compute the minimum gap. This is too many combinations. Another slow idea is to test every distance from large to small without a smart search.

## 4. Optimal Approach (step by step)

### The simple idea

If distance `d` is possible, any smaller distance is also possible. If `d` is not possible, any bigger distance is also not possible. This yes/no pattern lets us binary search the answer. To check a distance, place the first cow at first stall and place next cow at the next stall that is at least `d` away.

### Real-life analogy

If you can place guards 5 meters apart, you can also place them 4 meters apart. But if 6 meters is impossible, 7 meters is impossible too. So you test the middle distance.

### Step-by-step procedure

1. **Sort stalls.** We need positions in order to place cows left to right.
2. **Set distance range.** `lo=1`, `hi=max(stall)-min(stall)`.
3. **Pick middle distance.** `mid`.
4. **Greedy check.** Put first cow at `stalls[0]`. For each next stall, if gap from last placed cow >= `mid`, place a cow there. Count cows placed.
5. **Decide direction.** If we placed at least `c` cows, `mid` works, save it and try bigger: `lo=mid+1`. If not, try smaller: `hi=mid-1`.
6. **Return saved answer.**

### Small example: see data change

Example 1: `stalls=[1,2,4,8,9], c=3`

| Step | lo | hi | mid | Placement check | Cows placed | Works? | ans |
|------|----|----|-----|-----------------|-------------|--------|-----|
| 1 | 1 | 8 | 4 | place at 1, then 8 | 2 | No | 0 |
| 2 | 1 | 3 | 2 | place at 1,4,8 | 3 | Yes | 2 |
| 3 | 3 | 3 | 3 | place at 1,4,8 | 3 | Yes | 3 |
| 4 | 4 | 3 | - | stop | - | - | 3 |

### Pseudo-code

```text
sort stalls
lo = 1
hi = last stall - first stall
ans = 0

while lo <= hi:
    mid = (lo + hi) / 2
    if canPlace(mid):
        ans = mid
        lo = mid + 1
    else:
        hi = mid - 1

return ans

function canPlace(dist):
    cows = 1
    lastPos = stalls[0]
    for each stall from second:
        if stall - lastPos >= dist:
            place cow here
            lastPos = stall
            cows++
    return cows >= c
```

### Why this is easy to remember

- Sort stalls first.
- Binary search on distance.
- Greedy check places cows as early as possible.
- If possible, try bigger distance.
- If not possible, try smaller distance.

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

| Time | Space | Why |
|------|-------|-----|
| O(n log n + n log D) | O(1) extra | Sorting takes `n log n`. Each distance check scans stalls once, and binary search does it `log D` times. |

## 7. Edge Cases & Common Mistakes

- Forgetting to sort stalls breaks the greedy check.
- Use `>= dist`, not `> dist`.
- `c==n` means use all stalls; answer is smallest neighboring gap.
- `c==2` means put cows at farthest stalls.
- Do not place two cows in same stall.
- Large positions are okay in C++ int here, but be careful in other languages.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Split Array Largest Sum** - minimise maximum sum - same template.
- **Painter's Partition / Allocate Books** - same binary search on answer.
- **Minimize Max Distance to Gas Station** - add stations to reduce gap.
- **K-th Smallest Pair Distance** - count pairs within distance.
- **Capacity to Ship Packages Within D Days** - minimise capacity.
- **Koko Eating Bananas** - minimise speed.
- **Maximum Minimum Difference** - same as aggressive cows idea.
- **Reverse the problem:** minimise maximum gap gives a different check.
- **Constraint change:** circular stalls need wrap-around handling.
- **Magnetic Force Between Two Balls** - same problem in different words.

## 9. Quick Revision Notes

- Sort stall positions.
- Binary search the minimum distance.
- Place cows greedily when gap is enough.
- If all cows fit, try bigger distance.
- If not, try smaller distance.
- This is "maximize the minimum".

## 10. Interview Tips

- Clearly state the monotonic property.
- Explain greedy placement in one sentence.
- Mention sorting cost.
- Test small cases like `c==2` and `c==n`.
