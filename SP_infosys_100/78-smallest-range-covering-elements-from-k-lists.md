# 78. Smallest Range Covering Elements from K Lists

## 1. Problem (simple words)

You have `k` sorted lists of numbers. You must pick **one number from each list**. Among the numbers you picked, look at the smallest and largest. That forms a range `[a, b]`.

We want this range to be as small as possible. Smaller means:
- `b - a` is smaller, or
- if there is a tie, `a` is smaller.

**Real-life example:** Imagine `k` friends each give you a sorted list of possible meeting times. You must pick one time from each friend. You want the earliest and latest picked times to be close together.

**What we need to return:** The smallest range `[a, b]`.

**Input/constraints in plain words:**
- `nums` contains `k` sorted lists.
- Each list is sorted in increasing order.
- You must include one element from every list.
- Values can be negative.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [[4,10,15,24,26],[0,9,12,20],[5,18,22,30]]
Output: [20,24]
```
Explanation: Pick 24 from list 1, 20 from list 2, 22 from list 3. Range [20,24] is best.

Example 2
```
Input:  nums = [[1,2,3],[1,2,3],[1,2,3]]
Output: [1,1]
```

## 3. Brute Force Idea

Try every possible combination by picking one element from each list. For each combination, compute min and max and keep the best range.
This is impossible when lists are big because combinations grow very fast.

## 4. Optimal Approach (step by step)

### The simple idea
Always keep one current number from each list. The current range is `[current minimum, current maximum]`. To make the range smaller, you should try to increase the minimum. So move forward in the list that gave the current minimum. A min-heap (smallest-first structure) helps find that minimum quickly.

### Real-life analogy
Imagine `k` runners each on their own sorted track of checkpoints. You pick one checkpoint per runner. To reduce the gap between the earliest and latest checkpoint, you can only move the earliest runner forward.

### Step-by-step procedure
1. **Push first element of each list into a min-heap.** Heap item keeps `(value, listIndex, elementIndex)`.
2. **Track current maximum.** When inserting first elements, also remember the largest among them.
3. **Repeat while heap has one element from every list:**
   - Pop the smallest value from heap. This gives current minimum.
   - Current range is `[minVal, currentMax]`. If it is better than best answer, update answer.
   - Move forward in the same list: push its next element into heap.
   - Update `currentMax` if that next element is larger.
   - If that list has no next element, stop. You can no longer cover all lists.
4. **Return best range.**

### Small example: see data change

Example: `[[4,10,15,24,26],[0,9,12,20],[5,18,22,30]]`

| Step | Heap min (val,list) | `currentMax` | Range | Best range | Action |
|---:|---|---:|---|---|---|
| Start | mins are 4,0,5 | 5 | - | [0,∞] | pushed first of each list |
| 1 | 0 (L2) | 5 | [0,5] | [0,5] | push next of L2: 9 |
| 2 | 4 (L1) | 9 | [4,9] | [4,9] | push next of L1: 10 |
| 3 | 5 (L3) | 10 | [5,10] | [5,10] | push next of L3: 18 |
| 4 | 9 (L2) | 18 | [9,18] | [9,18] | push next of L2: 12 |
| 5 | 10 (L1) | 18 | [10,18] | [10,18] | push next of L1: 15 |
| 6 | 12 (L2) | 18 | [12,18] | [12,18] | push next of L2: 20 |
| 7 | 15 (L1) | 20 | [15,20] | [15,20] | push next of L1: 24 |
| 8 | 18 (L3) | 24 | [18,24] | [18,24] | push next of L3: 22 |
| 9 | 20 (L2) | 24 | [20,24] | [20,24] | L2 has no next -> stop |

Answer is `[20,24]`.

### Pseudo-code

```text
minHeap = empty
currentMax = -infinity
for each list i:
    push (nums[i][0], i, 0) into minHeap
    currentMax = max(currentMax, nums[i][0])

best = [0, infinity]

while minHeap has k elements:
    (val, i, j) = minHeap.popMin()
    if [val, currentMax] is better than best:
        best = [val, currentMax]
    if j + 1 == length of nums[i]:
        break
    nextVal = nums[i][j+1]
    minHeap.push((nextVal, i, j+1))
    currentMax = max(currentMax, nextVal)

return best
```

### Why this is easy to remember
- **One from each list, always.** Heap always holds k elements.
- **Range = heap min and current max.** Two ends of the range.
- **Move the minimum forward.** That is the only move that can shrink the range.
- **Stop when a list ends.** You cannot cover all lists anymore.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<int> smallestRange(vector<vector<int>>& nums) {
        int k = (int)nums.size();
        // min-heap: (value, listIndex, elementIndex)
        using T = tuple<int, int, int>;
        priority_queue<T, vector<T>, greater<T>> minHeap;
        int currentMax = INT_MIN;

        for (int i = 0; i < k; ++i) {
            minHeap.push({nums[i][0], i, 0});
            currentMax = max(currentMax, nums[i][0]);
        }

        int bestLeft = 0, bestRight = INT_MAX;

        while ((int)minHeap.size() == k) {
            auto [val, i, j] = minHeap.top();
            minHeap.pop();

            if ((long long)currentMax - val < (long long)bestRight - bestLeft ||
                ((long long)currentMax - val == (long long)bestRight - bestLeft && val < bestLeft)) {
                bestLeft = val;
                bestRight = currentMax;
            }

            if (j + 1 == (int)nums[i].size()) break; // cannot cover this list anymore

            int nextVal = nums[i][j + 1];
            minHeap.push({nextVal, i, j + 1});
            currentMax = max(currentMax, nextVal);
        }

        return {bestLeft, bestRight};
    }
};

int main() {
    Solution sol;

    vector<vector<int>> nums1 = {{4,10,15,24,26},{0,9,12,20},{5,18,22,30}};
    auto r1 = sol.smallestRange(nums1);
    cout << "[" << r1[0] << "," << r1[1] << "]\n"; // [20,24]

    vector<vector<int>> nums2 = {{1,2,3},{1,2,3},{1,2,3}};
    auto r2 = sol.smallestRange(nums2);
    cout << "[" << r2[0] << "," << r2[1] << "]\n"; // [1,1]

    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---|---:|---|
| Time | $O(N \log k)$ | $N$ is total elements. Each pushed/popped from heap of size $k$. |
| Space | $O(k)$ | Heap holds one element from each list. |

## 7. Edge Cases & Common Mistakes
- **Not stopping when a list ends.** If you cannot take a next element from that list, you cannot cover all lists anymore.
- **Forgetting to update `currentMax`.** When you push a new element, it may become the new max.
- **Negative numbers.** Initialize max properly; do not assume 0.
- **Tie rule.** If ranges have same size, choose the one with smaller start.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Merge K Sorted Lists** - merge all values in order - same min heap, output every popped node.
- **Kth Smallest Element in Sorted Matrix** - rows sorted - min heap by row/col or binary search on value.
- **Find K Pairs with Smallest Sums** - two arrays - min heap expands next pair.
- **Minimum Window Substring** - cover required chars in string - sliding window with counts.
- **Longest Substring with At Most K Distinct** - grow/shrink window - two pointers + map.
- **K-way merge iterator** - design iterator over k sorted streams - heap of current heads.
- **Smallest Range II (array transform)** - different problem, same "range" word - sort + greedy.

## 9. Quick Revision Notes
- Heap keeps one value from each list.
- Range = `[heap min, current max]`.
- Pop min, try to advance that list.
- If any list is exhausted, stop.

## 10. Interview Tips
- Explain why moving the minimum is the only useful move.
- State the stop condition clearly.
- Mention complexity as $O(N \log k)$, where $N$ is total number of elements.
- Walk through the sample to show the range shrinking.
