# 76. Minimum Number of Refueling Stops

## 1. Problem (simple words)

You want to drive a car from start to a target distance. The car starts at position 0 with `startFuel`. Each 1 fuel lets you drive 1 distance.

On the way, there are gas stations. Each station is `[position, fuel]`. If you stop there, you add that fuel to your car. Stations are sorted by position.

You want to reach the target using the **fewest number of stops**. If it is not possible, return `-1`.

**Real-life example:** You are on a road trip with limited fuel. You pass many petrol pumps. You do not want to stop often, so you only stop when needed, and when you must stop, you prefer the pump that gives most fuel among pumps you already passed.

**What we need to return:** The minimum number of refueling stops, or `-1` if impossible.

**Input/constraints in plain words:**
- `target` is the distance you need to reach.
- `startFuel` is the fuel you have at position 0.
- `stations` is a list of `[position, fuel]`, sorted by position.
- You may pass a station without stopping, but you can only refuel at stations you have reached.

## 2. Sample Input / Output

Example 1
```
Input: target = 100, startFuel = 10, stations = [[10,60],[20,30],[30,30],[60,40]]
Output: 2
```
Explanation: Reach station 10, refuel (+60), reach 60, refuel (+40), reach 100.

Example 2
```
Input: target = 100, startFuel = 1, stations = [[10,100]]
Output: -1
```
Explanation: Cannot reach the first station.

Example 3
```
Input: target = 100, startFuel = 50, stations = [[25,25],[50,50]]
Output: 1
```

## 3. Brute Force Idea

Try every possible set of stations where you might stop. For each choice, simulate the trip and see if you reach the target. There are $2^n$ possible subsets, which is way too slow.
We need a way to decide stops only when necessary.

## 4. Optimal Approach (step by step)

### The simple idea
Drive as far as you can. When you pass a station, do not decide immediately - just remember its fuel in a max-heap (a structure that gives the largest value first). If you get stuck and cannot reach the next point, take the biggest fuel from stations you already passed. That gives the most extra distance for one stop.

### Real-life analogy
You carry a list of petrol pumps you passed. You skip them while you still have fuel. Only when the tank is about to fail, you "use" the best pump from your passed list - meaning you choose the one with most fuel.

### Step-by-step procedure
1. **Set initial state:** `maxReach = startFuel` (how far you can go now), `stops = 0`, and an empty max-heap for fuels.
2. **Treat target as a final point.** Add `[target, 0]` so we also check reaching the target.
3. **For each point `(pos, fuel)`:**
   - While `maxReach < pos` and heap is not empty, you are stuck. Pop the largest fuel from heap, add it to `maxReach`, and increase `stops` by 1.
   - If `maxReach < pos` and heap is empty, you cannot reach this point. Return `-1`.
   - If this point is a station (not target), push its fuel into the heap as "available for future use".
4. **Return `stops`.**

### Small example: see data change

Example: `target=100, startFuel=10, stations=[[10,60],[20,30],[30,30],[60,40]]`

| Step | Point (pos,fuel) | `maxReach` before | Stuck? | Action | `maxReach` after | `stops` | Heap after |
|---:|---:|---:|---:|---|---:|---:|---|
| 1 | (10,60) | 10 | No | Reach station, remember fuel 60 | 10 | 0 | [60] |
| 2 | (20,30) | 10 | Yes | Pop 60, refuel | 70 | 1 | [] |
| 2b | (20,30) | 70 | No | Reach station, remember fuel 30 | 70 | 1 | [30] |
| 3 | (30,30) | 70 | No | Reach station, remember fuel 30 | 70 | 1 | [30,30] |
| 4 | (60,40) | 70 | No | Reach station, remember fuel 40 | 70 | 1 | [40,30,30] |
| 5 | (100,0) target | 70 | Yes | Pop 40, refuel | 110 | 2 | [30,30] |
| 5b | (100,0) target | 110 | No | Target reached | 110 | 2 | [30,30] |

Answer is `2`.

### Pseudo-code

```text
maxReach = startFuel
stops = 0
maxHeap = empty
points = stations + [target, 0]

for each (pos, fuel) in points:
    while maxReach < pos and maxHeap not empty:
        maxReach = maxReach + maxHeap.popLargest()
        stops = stops + 1
    if maxReach < pos:
        return -1
    if pos != target:
        maxHeap.push(fuel)

return stops
```

### Why this is easy to remember
- **Drive now, decide later.** Passing a station does not force a stop.
- **Stuck? Use best past fuel.** Largest fuel gives most distance per stop.
- **Heap remembers passed stations.** It always gives the best one quickly.
- **If stuck and heap empty, impossible.** No passed fuel left to use.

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

| Measure | Value | Simple reason |
|---|---:|---|
| Time | $O(n \log n)$ | Each station fuel is pushed into the heap once and may be popped once. |
| Space | $O(n)$ | The heap can hold fuels from passed stations. |

## 7. Edge Cases & Common Mistakes
- **Already enough fuel.** If `startFuel >= target`, answer is 0.
- **Cannot reach first station.** Return `-1`.
- **Refueling too early.** Do not refuel until you are stuck; choose best passed station when needed.
- **Using min-heap by mistake.** We need the largest fuel, so use a max-heap.
- **Big distances.** `maxReach` can grow beyond normal int; 64-bit integer is safer.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **IPO (LeetCode 502)** - pick projects by capital/profit - same "unlock then take best" heap pattern.
- **Jump Game II** - minimum jumps to reach end - greedy reach expansion, different state.
- **Course Schedule III** - take maximum courses within time - max-heap and replace worst choice when over limit.
- **Task Scheduler with cooldown** - schedule by highest frequency - greedy with heap/counting.
- **Farthest building you can reach** - use ladders/bricks - min-heap for ladder replacements.
- **Car fueling with station costs** - minimize cost, not stops - shortest path / Dijkstra style.
- **Maximum distance with k stops** - choose best k stations - pick largest fuels reachable.
- **Minimum path cost with refills** - graph version - Dijkstra with fuel state.
- **Leetcode 871 with DP** - `dp[t] = farthest with t stops` - $O(n^2)$ DP alternative.
- **Minimum refueling stops with limited tank capacity** - capacity cap changes feasibility - needs careful simulation/DP.

## 9. Quick Revision Notes
- Drive first, refuel only when stuck.
- Heap stores fuels of stations already passed.
- When stuck, pop largest fuel for minimum stops.
- If stuck and heap empty, return `-1`.

## 10. Interview Tips
- Explain the "do not decide early" idea - it is the key insight.
- Say why largest passed fuel is best when you must stop now.
- Mention the DP alternative briefly if you know it.
- Test with: no stations, unreachable, already enough fuel.
