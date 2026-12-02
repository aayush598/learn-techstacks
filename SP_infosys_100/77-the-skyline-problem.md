# 77. The Skyline Problem

## 1. Problem (simple words)

You are given buildings on a flat ground. Each building is written as `[left, right, height]`.
- `left` is where the building starts on the x-axis.
- `right` is where it ends.
- `height` is how tall it is.

If you look at the city from far away, you see only the outer shape. That shape is called the skyline. We need the key points where the skyline height goes up or down.

**Real-life example:** Imagine looking at a city from a distance at sunset. You do not see every wall; you only see the top outline. Every time that outline changes height, that is a key point.

**What we need to return:** A list of `[x, height]` key points in increasing x order.

**Input/constraints in plain words:**
- Each building has left, right, and height.
- `right` edge is not included as part of building width.
- Buildings can overlap.
- Coordinates and heights can be large.

## 2. Sample Input / Output

Example 1
```
Input:  buildings = [[2,9,10],[3,7,15],[5,12,12],[15,20,10],[19,24,8]]
Output: [[2,10],[3,15],[7,12],[12,0],[15,10],[20,8],[24,0]]
```

Example 2
```
Input:  buildings = [[0,2,3],[2,5,3]]
Output: [[0,3],[5,0]]
```

## 3. Brute Force Idea

For every x position on the ground, check all buildings and find the tallest height covering that x. Then output points where height changes.
This is easy to imagine but very slow when x coordinates are large, because you check too many positions.

## 4. Optimal Approach (step by step)

### The simple idea
Only important x positions matter: where a building starts or ends. We sweep (move) from left to right through these events. We keep a max-heap (a structure that quickly gives the tallest active building height). When the tallest height changes, we record a key point.

### Real-life analogy
Imagine walking along a street with tall cardboard buildings. You only care when a building appears or disappears. At every such moment, you look up and note the tallest building still standing at your position.

### Step-by-step procedure
1. **Create events.** For each building `[L,R,H]`, add a start event `(L, -H, R)` and an end event `(R, 0, 0)`. The negative height is a trick so taller starts come first when x is same.
2. **Sort events.** Sort by x; if x same, starts with taller height come before others.
3. **Use a max-heap of active buildings.** Each heap item stores `(height, endX)`. Also push ground `(0, infinity)`.
4. **Process events in x order.** For current x, add all starting buildings at x into heap.
5. **Remove expired buildings.** Pop heap top while its `endX <= x`, because that building is no longer active.
6. **Check current height.** Top of heap is current tallest height. If it is different from last output height, add `[x, currentHeight]`.
7. **Continue until all events processed.**

### Small example: see data change

Example 2 is small: `buildings = [[0,2,3],[2,5,3]]`

| Step | Current x | Event processed | Heap top height after cleanup | Last output height | Output change |
|---:|---:|---|---:|---:|---|
| 1 | 0 | start building [0,2,3] | 3 | none | add [0,3] |
| 2 | 2 | end [0,2,3], start [2,5,3] | 3 | 3 | no change (same height) |
| 3 | 5 | end [2,5,3] | 0 | 3 | add [5,0] |

Result: `[[0,3],[5,0]]`.

### Pseudo-code

```text
events = []
for each building (L, R, H):
    add (L, -H, R)   # start
    add (R, 0, 0)    # end
sort events

heap = max-heap by height
heap.push((0, INF))   # ground
result = []

i = 0
while i < events count:
    x = events[i].x
    while i < events count and events[i].x == x:
        if events[i] is start:
            heap.push((H, R))
        i = i + 1
    while heap.top.end <= x:
        heap.pop()
    currH = heap.top.height
    if result is empty or result.last.height != currH:
        result.add([x, currH])

return result
```

### Why this is easy to remember
- **Events only at starts/ends.** Heights only change there.
- **Heap keeps tallest active building.** The skyline follows the tallest active height.
- **Remove old buildings first.** If a building ended, it cannot count.
- **Record only changes.** Same height means no new key point.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<vector<int>> getSkyline(vector<vector<int>>& buildings) {
        vector<vector<int>> events;
        events.reserve(buildings.size() * 2);
        for (auto& b : buildings) {
            int left = b[0], right = b[1], height = b[2];
            events.push_back({left, -height, right}); // start
            events.push_back({right, 0, 0});          // end
        }
        sort(events.begin(), events.end());

        vector<vector<int>> result;
        // max-heap: (height, endX)
        priority_queue<pair<int, int>> heap;
        heap.push({0, INT_MAX}); // ground

        size_t i = 0;
        int n = (int)events.size();
        while (i < events.size()) {
            int x = events[i][0];

            // Process all events at same x.
            while (i < events.size() && events[i][0] == x) {
                int negH = events[i][1];
                int rightX = events[i][2];
                if (negH != 0) {
                    heap.push({-negH, rightX}); // start: push height
                }
                ++i;
            }

            // Remove buildings that ended.
            while (heap.top().second <= x) {
                heap.pop();
            }

            int currHeight = heap.top().first;
            if (result.empty() || result.back()[1] != currHeight) {
                result.push_back({x, currHeight});
            }
        }

        return result;
    }
};

void printResult(const vector<vector<int>>& res) {
    cout << "[";
    for (size_t i = 0; i < res.size(); ++i) {
        cout << "[" << res[i][0] << "," << res[i][1] << "]";
        if (i + 1 < res.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;

    vector<vector<int>> b1 = {{2,9,10},{3,7,15},{5,12,12},{15,20,10},{19,24,8}};
    printResult(sol.getSkyline(b1));
    // [[2,10],[3,15],[7,12],[12,0],[15,10],[20,8],[24,0]]

    vector<vector<int>> b2 = {{0,2,3},{2,5,3}};
    printResult(sol.getSkyline(b2));
    // [[0,3],[5,0]]

    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---|---:|---|
| Time | $O(n \log n)$ | We sort events and do heap push/pop operations. |
| Space | $O(n)$ | Events and heap store building information. |

## 7. Edge Cases & Common Mistakes
- **Same start x.** Taller building should be handled first, or you may output extra points.
- **Buildings touching at same height.** No height change, so no extra key point.
- **Expired buildings in heap.** Always pop buildings whose end is <= current x.
- **Right edge is not included.** A building ending at x does not cover x.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Meeting Rooms II** - count overlapping intervals - sweep starts/ends or min heap by end time.
- **Merge Intervals** - combine overlapping intervals - sort by start, extend end.
- **My Calendar I/II/III** - booking overlaps - sweep line/map or segment counting.
- **Falling Squares** - squares drop and stack - coordinate compression + interval max.
- **Amount of New Area Painted Each Day** - paint intervals - sweep with ordered map/segment tree.
- **The Skyline with updates** - buildings added online - harder, needs dynamic ordered structure.
- **Maximum population year** - year range increments - difference array sweep line.
- **Stabbing intervals/count points covered** - query how many intervals cover x - sweep or prefix diff.

## 9. Quick Revision Notes
- Skyline = tallest active building at each important x.
- Use start/end events and sort them.
- Max-heap gives current tallest height.
- Add output only when height changes.

## 10. Interview Tips
- Say "sweep line + max-heap" and explain what each stores.
- Mention same-x ordering - this is a common bug.
- Draw the small example to show event processing.
- Clearly explain why expired heap entries must be removed.
