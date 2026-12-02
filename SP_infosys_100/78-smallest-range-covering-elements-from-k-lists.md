# 78. Smallest Range Covering Elements from K Lists

**Difficulty:** Hard | **Pattern:** Min Heap + K-way Merge | **One-line idea:** Keep one element from each list and shrink the range by advancing the list with current minimum.

## 1. Problem (simple words)

You have `k` sorted lists of integers. Pick one number from each list. Look at the smallest and largest among these picked numbers. That makes a range `[a, b]`.

We want the smallest range. "Smaller" means:
- `b - a` is smaller, or
- if tie, `a` is smaller.

Input: `nums`, a list of `k` sorted lists. Output: `[a, b]`.
Constraints: `k` can be up to 3500, total elements can be large, values can be negative.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [[4,10,15,24,26],[0,9,12,20],[5,18,22,30]]
Output: [20,24]
Explanation: Pick 24 from list 1, 20 from list 2, 22 from list 3. Range [20,24] is best.
```

Example 2
```
Input:  nums = [[1,2,3],[1,2,3],[1,2,3]]
Output: [1,1]
```

## 3. Brute Force Idea

Try every combination: one element from each list. For each combination compute min and max and keep best range. This is `O(m^k)`, impossible.

## 4. Optimal Approach (step by step)

Pattern: **Min Heap + Sliding Window over merged view**.

Intuition:
- The range must include at least one element from every list.
- Start by taking the first (smallest) element from each list.
- Current range is `[min_among_picked, max_among_picked]`.
- To try a smaller range, we must increase the minimum. So move forward in the list that gave the minimum.

Steps:
1. Push `(value, list_index, element_index)` for first element of each list into a min heap.
2. Track `current_max` as max of these first elements.
3. While heap has `k` elements:
   - Pop minimum `(val, i, j)`. Current range is `[val, current_max]`.
   - Update answer if this range is better.
   - If list `i` has next element `j+1`, push it and update `current_max`.
   - If list `i` is exhausted, stop. We can no longer include all lists.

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

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(N log k) | `N` total elements may be pushed/popped; heap size is `k`. |
| Space | O(k) | Heap holds one current element from each list. |

## 7. Edge Cases & Common Mistakes

- Negative numbers: comparisons still work, initialize max properly.
- Duplicate values across lists: range `[x,x]` is valid.
- Forgetting to stop when a list is exhausted.
- Not updating `current_max` when pushing next element.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Merge K Sorted Lists** - merge all values in order - same min heap, output every popped node.
- **Kth Smallest Element in Sorted Matrix** - rows sorted - min heap by row/col or binary search on value.
- **Find K Pairs with Smallest Sums** - two arrays - min heap expands next pair.
- **Smallest Range II (array transform)** - different problem, same "range" word - sort + greedy.
- **Minimum Window Substring** - cover required chars in string - sliding window with counts.
- **Longest Substring with At Most K Distinct** - reverse feel: grow/shrink window - two pointers + map.
- **K-way merge iterator** - design iterator over k sorted streams - heap of current heads.
- **Closest pair from k sorted lists** - minimize max-min or other metric - heap/window variant.
- **Cover all intervals with minimum points** - different cover objective - greedy by end.

## 9. Quick Revision Notes

- Keep one candidate from each list; heap gives current minimum.
- Range = `[heap_min, current_max]`.
- Always advance the list that produced the minimum.
- If any list finishes, answer cannot improve with full coverage.

## 10. Interview Tips

- Explain why moving max is useless: range only shrinks by increasing min or decreasing max, but max is already current.
- State the stop condition clearly (list exhausted).
- Mention `N log k` complexity, where `N` is total elements.
- Time budget: 5 min intuition, 10 min code, 3 min edge cases.
