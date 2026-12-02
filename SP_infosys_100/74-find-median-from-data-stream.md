# 74. Find Median from Data Stream

## 1. Problem (simple words)

Numbers are coming one by one, like a stream. After each new number, you may be asked: "What is the median right now?"

The median is the middle value when all numbers are sorted.
- If there are odd number of values, median is the middle one.
- If there are even number of values, median is the average of the two middle ones.

**Real-life example:** Imagine a teacher adding test scores one by one and wanting the middle score at any moment. You do not want to sort the whole list every time.

**What we need to return:** Support two operations:
- `addNum(num)` - add a number.
- `findMedian()` - return the current median.

**Input/constraints in plain words:**
- Numbers can arrive in any order.
- There can be many numbers.
- Values can repeat.
- `findMedian` can be called any time after adding numbers.

## 2. Sample Input / Output

Example 1
```
addNum(1)
addNum(2)
findMedian() -> 1.5
addNum(3)
findMedian() -> 2.0
```

## 3. Brute Force Idea

Store all numbers in a list. Every time we need the median, sort the list and pick the middle.
This is easy to understand, but sorting again and again is slow. If there are many operations, it becomes costly.

## 4. Optimal Approach (step by step)

### The simple idea
Split all numbers into two halves:
- A **lower half** that keeps smaller numbers. We want quick access to its largest value.
- An **upper half** that keeps larger numbers. We want quick access to its smallest value.

We use two heaps. A heap is a structure that gives the top priority item quickly. A max-heap gives the largest first; a min-heap gives the smallest first.

### Real-life analogy
Imagine two piles of papers on a desk. Left pile has the smaller half, right pile has the larger half. You always keep the piles balanced. The median is either the top of the left pile, or the average of both pile tops.

### Step-by-step procedure
1. **Keep two heaps:** `low` is a max-heap for the smaller half. `high` is a min-heap for the larger half.
2. **Add a number:** First push it into `low` (smaller-half heap).
3. **Fix order:** Move the top of `low` into `high`. This ensures every number in `low` is <= every number in `high`.
4. **Fix size:** If `high` has more elements than `low`, move `high`'s top back to `low`. We keep `low` equal in size or having 1 extra element.
5. **Find median:** If `low` has more elements, median is `low.top()`. If both equal, median is `(low.top() + high.top()) / 2.0`.

### Small example: see data change

Operations: `addNum(1), addNum(2), findMedian(), addNum(3), findMedian()`

| Step | Operation | `low` (smaller half) | `high` (larger half) | Median / Result | What happened |
|---:|---|---|---|---|---|
| 1 | addNum(1) | [1] | [] | - | 1 goes to low. Sizes are balanced. |
| 2 | addNum(2) | [1] | [2] | - | 2 goes to low, then 2 moves to high to keep order. |
| 3 | findMedian() | [1] | [2] | 1.5 | Even count: average of 1 and 2. |
| 4 | addNum(3) | [2,1] | [3] | - | 3 placed; after balancing low has 2 items, high has 1. |
| 5 | findMedian() | [2,1] | [3] | 2.0 | Odd count: top of low is 2. |

### Pseudo-code

```text
low = max-heap (smaller half)
high = min-heap (larger half)

function addNum(num):
    low.push(num)
    high.push(low.popMax())        # keep order: low <= high
    if high.size > low.size:
        low.push(high.popMin())    # keep size: low has equal or +1

function findMedian():
    if low.size > high.size:
        return low.top()
    return (low.top() + high.top()) / 2.0
```

### Why this is easy to remember
- **Two halves, two heaps.** Small half uses max-heap, large half uses min-heap.
- **Add -> fix order -> fix size.** Always do these three actions.
- **Median sits at the border.** It is at top of `low`, or average of both tops.
- **No full sorting needed.** Heaps keep the middle ready.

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

| Measure | Value | Simple reason |
|---|---:|---|
| Time | $O(\log m)$ per `addNum`, $O(1)$ per `findMedian` | Heap insert/remove takes $\log m$; median just looks at tops. |
| Space | $O(m)$ | All `m` numbers are stored in the two heaps. |

## 7. Edge Cases & Common Mistakes
- **Even count.** You must average the two middle values, not pick one.
- **Wrong balancing.** Keep `low.size() == high.size()` or `low.size() == high.size() + 1`.
- **Duplicates.** Duplicates are fine; heaps handle them.
- **Negative numbers.** The same logic works.

## 8. Pattern Family / Variations
- Sliding Window Median
- Kth Largest Element in a Stream
- IPO / Task Selection
- Find Median in Sorted Arrays (binary search method)
- Order Statistics Tree alternative

## 9. Quick Revision Notes
- `low` = max-heap for smaller half, `high` = min-heap for larger half.
- Add: push low, move top to high, rebalance.
- Median is top of low, or average of both tops.
- Fast add, instant median.

## 10. Interview Tips
- Draw the two halves and show where the median sits.
- Say the invariant clearly: all `low` <= all `high`, and sizes differ by at most 1.
- Mention why sorting every time is too slow.
- If asked, mention sliding window median is harder because removals are needed.
