# 74. Find Median from Data Stream

**Difficulty:** Hard | **Pattern:** Two heaps (max-heap + min-heap) | **One-line idea:** Keep lower half in a max-heap and upper half in a min-heap so median is at the top.

## 1. Problem (simple words)

Design a data structure:
- `addNum(num)`: add integer from stream.
- `findMedian()`: return median of all numbers.

If count even, median is average of two middle values.

Input: sequence of operations. Output: median results.

## 2. Sample Input / Output

Example 1
```
addNum(1), addNum(2), findMedian() -> 1.5
addNum(3), findMedian() -> 2.0
```

## 3. Brute Force Idea

Store all in list; on add append, on median sort and pick middle. Sorting each time is $O(m\log m)$.

## 4. Optimal Approach (step by step)

Pattern: **two heaps**.

- `low` (max-heap) stores smaller half; `high` (min-heap) stores larger half.
- Add: push to `low`, move `low.top` to `high`, if `high.size > low.size` move back.
- Median: if odd, `low.top`; if even, `(low.top + high.top)/2`.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class MedianFinder {
public:
    MedianFinder() {}

    void addNum(int num) {
        low.push(num); // max-heap
        high.push(low.top());
        low.pop();
        if (high.size() > low.size()) {
            low.push(high.top());
            high.pop();
        }
    }

    double findMedian() {
        if (low.size() > high.size()) return (double)low.top();
        return (low.top() + high.top()) / 2.0;
    }

private:
    priority_queue<int> low;                 // max-heap
    priority_queue<int, vector<int>, greater<int>> high; // min-heap
};

int main() {
    MedianFinder mf;
    mf.addNum(1);
    mf.addNum(2);
    cout << mf.findMedian() << "\n"; // 1.5
    mf.addNum(3);
    cout << mf.findMedian() << "\n"; // 2.0
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---|---:|---|
| Time | $O(\log m)$ add, $O(1)$ find | Heap ops; median reads tops. |
| Space | $O(m)$ | All numbers stored. |

## 7. Edge Cases & Common Mistakes
- Even count needs average of two middles.
- Rebalancing must keep `low.size >= high.size`.
- Duplicates allowed.
- Negatives allowed.

## 8. Pattern Family / Variations
- Sliding Window Median
- Kth Largest Element in a Stream
- IPO / Task Selection
- Find Median in Sorted Arrays (binary search method)
- Order Statistics Tree alternative

## 9. Quick Revision Notes
- `low` max-heap (smaller half), `high` min-heap (larger half).
- Add: push low -> move top to high -> rebalance.
- Median: top of low, or average of tops.
- $O(\log m)$ add, $O(1)$ find.

## 10. Interview Tips
- Draw two halves and invariant.
- Explain even-count average.
- Mention lazy deletion if asked for remove.
