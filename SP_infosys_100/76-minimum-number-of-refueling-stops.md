# 76. Minimum Number of Refueling Stops

**Difficulty:** Hard | **Pattern:** Greedy + max-heap | **One-line idea:** Drive as far as possible, and when fuel runs out, refuel at the best station passed so far.

## 1. Problem (simple words)

You want to drive a car from start to a target distance. The car starts at position 0 with some fuel. Each unit of fuel moves the car 1 unit of distance.

You are given a list of gas stations. Each station is `[position, fuel]`, meaning at that position you can add `fuel` to the tank. Stations are sorted by position.

Return the **minimum number of refueling stops** needed to reach the target. If it is impossible, return `-1`.

Input: `target`, `startFuel`, `stations`.
Output: minimum stops, or `-1`.
Constraints: `1 <= target <= 10^9`, `0 <= startFuel <= 10^9`, `0 <= len(stations) <= 500`, stations are sorted by position.

## 2. Sample Input / Output

Example 1
```
Input: target = 100, startFuel = 10, stations = [[10,60],[20,30],[30,30],[60,40]]
Output: 2
Explanation: Start with 10 fuel, reach station at 10. Refuel at 10 (+60), reach 60. Refuel at 60 (+40), reach 100.
```

Example 2
```
Input: target = 100, startFuel = 1, stations = [[10,100]]
Output: -1
Explanation: We cannot reach the first station at position 10.
```

Example 3
```
Input: target = 100, startFuel = 50, stations = [[25,25],[50,50]]
Output: 1
Explanation: Reach station at 25, refuel there (+25), now total reach becomes 100.
```

## 3. Brute Force Idea

Try every subset of stations to stop at. For each subset, simulate the trip in order and check if target is reachable. There can be many subsets (`2^n`), which is too slow.

## 4. Optimal Approach (step by step)

Pattern: **greedy with max-heap (priority queue)**.

Intuition: Do not decide too early where to refuel. Drive as far as current fuel allows. If you pass stations, remember their fuel in a max-heap. When you cannot reach the next station or target, refuel from the station with the largest fuel among those already passed. This gives the farthest reach for one stop.

Why it works: any fuel taken from a passed station gives the same distance benefit now; choosing the largest fuel first minimizes the number of stops.

Steps:
1. Add a fake station `[target, 0]` as the final goal.
2. Keep `max_reach = startFuel`, `stops = 0`, and a max-heap of fuels from passed stations.
3. For each station `(pos, fuel)`:
   - While `max_reach < pos` and heap is not empty, pop largest fuel and add it to `max_reach`, `stops += 1`.
   - If `max_reach < pos`, return `-1`.
   - Push `fuel` into heap.
4. Return `stops`.

Dry run on Example 1 (`target=100, startFuel=10`):
- `max_reach=10`. Reach station 10, push 60.
- Next station 20: cannot reach (`10 < 20`), pop 60 -> `max_reach=70`, `stops=1`. Now reach 20, push 30.
- Station 30 reachable, push 30.
- Station 60 reachable, push 40.
- Target 100: `70 < 100`, pop 40 -> `max_reach=110`, `stops=2`. Reach target.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int minRefuelStops(int target, int startFuel, vector<vector<int>>& stations) {
        long long maxReach = startFuel;
        int stops = 0;
        priority_queue<int> maxHeap; // fuels from passed stations
        size_t i = 0;
        int n = (int)stations.size();

        vector<vector<int>> points = stations;
        points.push_back({target, 0});

        for (const auto& p : points) {
            int pos = p[0], fuel = p[1];
            while (maxReach < pos && !maxHeap.empty()) {
                maxReach += maxHeap.top();
                maxHeap.pop();
                ++stops;
            }
            if (maxReach < pos) return -1;
            if (pos != target) maxHeap.push(fuel);
        }
        return stops;
    }
};

int main() {
    Solution sol;

    vector<vector<int>> s1 = {{10,60},{20,30},{30,30},{60,40}};
    cout << sol.minRefuelStops(100, 10, s1) << "\n"; // 2

    vector<vector<int>> s2 = {{10,100}};
    cout << sol.minRefuelStops(100, 1, s2) << "\n"; // -1

    vector<vector<int>> s3 = {{25,25},{50,50}};
    cout << sol.minRefuelStops(100, 50, s3) << "\n"; // 1

    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---|---:|---|
| Time | $O(n \log n)$ | Each station is pushed and popped from heap at most once. |
| Space | $O(n)$ | Heap can hold fuels of all passed stations. |

## 7. Edge Cases & Common Mistakes

- `startFuel >= target`: answer is 0.
- Cannot reach first station: return `-1` when heap is empty.
- Do not refuel before you need it; refuel only when stuck.
- Use a max-heap (C++ `priority_queue<int>` is max by default).
- Target can be larger than 32-bit in other contexts; `maxReach` should be 64-bit.
- Empty stations list: just check if `startFuel >= target`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **IPO (LeetCode 502)** - pick projects by capital/profit - same "unlock then take best" heap pattern.
- **Jump Game II** - minimum jumps to reach end - greedy reach expansion, different state.
- **Course Schedule III** - take maximum courses within time - max-heap and replace worst choice when over limit.
- **Task Scheduler with cooldown** - schedule by highest frequency - greedy with heap/counting.
- **Farthest building you can reach** - use ladders/bricks - min-heap for ladder replacements.
- **Car fueling with station costs** - minimize cost, not stops - shortest path / DP / Dijkstra style.
- **Reverse the problem: maximum distance with k stops** - choose best k stations - pick largest fuels reachable.
- **Minimum path cost with refills** - graph version - Dijkstra with fuel state.
- **Leetcode 871 with DP** - `dp[t] = farthest with t stops` - $O(n^2)$ DP alternative.
- **Minimum refueling stops with limited tank capacity** - capacity cap changes feasibility - needs careful simulation/DP.

## 9. Quick Revision Notes

- Drive first, refuel only when stuck.
- Heap stores fuels of stations already passed.
- When stuck, pop largest fuel: fewest stops for most distance.
- C++ max-heap is default `priority_queue<int>`.
- If stuck and heap empty, answer is `-1`.
- Each station enters/leaves heap once: $O(n \log n)$.

## 10. Interview Tips

- Explain the "do not decide early" intuition clearly; it is the key greedy idea.
- Mention why largest passed fuel is optimal when you must stop.
- State both heap and DP solutions if time allows; heap is usually preferred.
- Test edge cases: no stations, unreachable first station, already enough fuel.
