# 77. The Skyline Problem

**Difficulty:** Hard | **Pattern:** Sweep Line + Max Heap | **One-line idea:** Sweep buildings by x and track the tallest active height to draw skyline contour points.

## 1. Problem (simple words)

You are given buildings as `[left, right, height]`. Each building sits on the ground (`y = 0`) on a flat city line.

- `left` is the start x.
- `right` is the end x (building does not include the right edge).
- `height` is the building height.

The skyline is the outer shape you see from far away. Return the key points of that shape as `[x, y]`.
A key point is where the height changes.

Input: list of `n` buildings. Output: list of key points in increasing x order.
Constraints: `1 <= n <= 10^4`, coordinates and heights can be large.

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

Make a height array for every x coordinate and set `h[x] = max(h[x], height)` for each building.
Then scan x and output points where height changes. Bad when coordinates are large: `O(n * W)`.

## 4. Optimal Approach (step by step)

Pattern: **Sweep Line + Max Heap** (priority queue).

Intuition:
- The skyline height at any x is the tallest building still active.
- Process important x points (building starts and ends) from left to right.
- Use a max heap to quickly get current tallest height.

Steps:
1. Build events: for each building add `(left, -height, right)` as start, and `(right, 0, 0)` as end marker. Negative height makes taller starts come first at same x.
2. Sort events by `x`, then by start height desc (because `-height`), then ends.
3. Use heap entries `(-height, end)`. Push a ground entry `(0, inf)`.
4. For each event x:
   - Push starts into heap.
   - Pop heap tops whose `end <= x` (they are no longer active).
   - Current height is `-heap[0].height`. If different from last output height, add `[x, current_height]`.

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

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n log n) | Sorting events and heap push/pop for building starts/ends. |
| Space | O(n) | Events list and heap store active buildings. |

## 7. Edge Cases & Common Mistakes

- Same start x: taller building should be processed first, otherwise extra points appear.
- Same end and start x: handle both before deciding output.
- Buildings touching with same height should not create a point.
- Forgetting to remove expired heap tops (`end <= x`).
- Using `right` as inclusive by mistake; problem states right edge is not included.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Meeting Rooms II** - count overlapping intervals - sweep starts/ends or min heap by end time.
- **Merge Intervals** - combine overlapping intervals - sort by start, extend end.
- **My Calendar I/II/III** - booking overlaps - sweep line/map or segment counting.
- **Falling Squares** - squares drop and stack - coordinate compression + interval max.
- **Amount of New Area Painted Each Day** - paint intervals - sweep with ordered map/segment tree.
- **The Skyline with updates** - buildings added online - harder, needs dynamic ordered structure.
- **Reverse problem: buildings from skyline** - reconstruct possible buildings - greedy stack/interval merge.
- **Maximum population year** - year range increments - difference array sweep line.
- **Stabbing intervals/count points covered** - query how many intervals cover x - sweep or prefix diff.

## 9. Quick Revision Notes

- Skyline height = max height among active buildings.
- Event trick: start as `(x, -h, right)`, end as `(x, 0, 0)`.
- After processing all events at x, clean expired heap tops first.
- Output only when current max height changes.

## 10. Interview Tips

- Say "sweep line + max heap" clearly, then explain what heap stores.
- Mention the same-x ordering issue; interviewers often test it.
- Draw a small timeline dry run.
- Time budget: 5 min idea, 10 min code, 5 min edge cases.
