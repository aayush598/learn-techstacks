# 17. Painter's Partition / Allocate Books

**Difficulty:** Hard | **Pattern:** Binary Search on the Answer + Greedy Check | **One-line idea:** Guess a maximum allowed workload, then check how many painters or students are needed.

## 1. Problem (simple words)

This file covers two very similar problems.

**Painter's Partition:** Boards are in a line. Each painter paints continuous boards. All painters work at the same time. We want to minimize the maximum work any painter gets.

**Allocate Books:** Books are in a line. Each student gets continuous books. We want to minimize the maximum pages any student gets.

**Real-life example:** You are dividing a line of tasks among workers. Tasks must stay in order. You do not want one worker to get a much heavier chunk than others.

**What we need to return:** The smallest possible value of the largest workload.

**Input/constraints in plain words:**
- `boards/pages` is the list of workloads.
- `k/m` is number of painters/students.
- Each item goes to exactly one worker.
- Items must be continuous for each worker.
- Sums can be large, use 64-bit in C++.

## 2. Sample Input / Output

Example 1:
```
Input: boards = [10, 20, 30, 40], k = 2
Output: 60
Explanation: Painter 1 takes [10,20,30] = 60; painter 2 takes [40] = 40. Max is 60.
```

Example 2:
```
Input: boards = [10, 20, 30], k = 1
Output: 60
Explanation: One painter must paint everything, so the time is 60.
```

Example 3:
```
Input: boards = [10, 20, 30], k = 3
Output: 30
Explanation: Each painter takes one board; the maximum is 30.
```

## 3. Brute Force Idea

Try all ways to cut the line into `k` continuous groups. For each way, find the biggest group sum and keep the smallest among them. Too many cuts make this very slow.

## 4. Optimal Approach (step by step)

### The simple idea

Guess a limit `L`: "Can one worker take at most `L`?" Then greedily fill workers from left to right. If we need too many workers, `L` is too small. If we need `k` or fewer, `L` works. Binary search finds the smallest working `L`.

### Real-life analogy

Suppose you set a backpack weight limit. You keep adding items in order until the next item would break the limit, then start a new backpack. If you need too many backpacks, increase the limit.

### Step-by-step procedure

1. **Set range.** `lo = max(item)` because no worker can avoid the biggest single item. `hi = sum(items)` because one worker can take everything.
2. **Pick mid limit.** Test `mid`.
3. **Greedy count.** Start with 1 worker and current sum 0. For each item, if current sum + item > mid, assign item to a new worker; else add to current worker.
4. **Check.** If workers needed <= k, limit works, so try smaller: `hi=mid`. Else try bigger: `lo=mid+1`.
5. **Return `lo`.**

### Small example: see data change

Example 1: `boards=[10,20,30,40], k=2`

| Step | lo | hi | mid | Workers needed | Works? | Next range |
|------|----|----|-----|----------------|--------|------------|
| 1 | 40 | 100 | 70 | 2 | Yes | hi=70 |
| 2 | 40 | 70 | 55 | 3 | No | lo=56 |
| 3 | 56 | 70 | 63 | 2 | Yes | hi=63 |
| 4 | 56 | 63 | 59 | 3 | No | lo=60 |
| 5 | 60 | 63 | 61 | 2 | Yes | hi=61 |
| 6 | 60 | 61 | 60 | 2 | Yes | hi=60 |
| 7 | 60 | 60 | - | - | stop | 60 |

### Pseudo-code

```text
lo = max(boards)
hi = sum(boards)

while lo < hi:
    mid = (lo + hi) / 2
    if workersNeeded(mid) <= k:
        hi = mid
    else:
        lo = mid + 1

return lo

function workersNeeded(limit):
    workers = 1
    current = 0
    for item in boards:
        if current + item > limit:
            workers++
            current = item
        else:
            current += item
    return workers
```

### Why this is easy to remember

- Same as Split Array Largest Sum.
- Minimize the maximum workload.
- Range is max item to total sum.
- Greedy check counts workers.
- Fewer workers than allowed is okay.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int paintersNeeded(const vector<int>& boards, long long limit) {
    int painters = 1;
    long long cur = 0;
    for (int length : boards) {
        if (cur + length > limit) {
            ++painters;
            cur = length;
        } else {
            cur += length;
        }
    }
    return painters;
}

long long paintersPartition(const vector<int>& boards, int k) {
    long long lo = 0;
    long long hi = 0;
    for (int b : boards) {
        lo = max(lo, static_cast<long long>(b));
        hi += b;
    }

    while (lo < hi) {
        long long mid = lo + (hi - lo) / 2;
        if (paintersNeeded(boards, mid) <= k) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }
    return lo;
}

int main() {
    cout << paintersPartition({10, 20, 30, 40}, 2) << "\n"; // 60
    cout << paintersPartition({10, 20, 30}, 1) << "\n";     // 60
    cout << paintersPartition({10, 20, 30}, 3) << "\n";     // 30
    return 0;
}
```

## 6. Complexity

| Time | Space | Why |
|------|-------|-----|
| O(n * log(sum)) | O(1) | The greedy check is one pass over items. Binary search runs `log(sum)` checks. |

## 7. Edge Cases & Common Mistakes

- `k==1` means total sum.
- `k==n` means max item.
- Do not sort items; order must stay same.
- Start `lo` at max item.
- Use `<= k` in check.
- Use 64-bit sums.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Split Array Largest Sum** - identical structure.
- **Aggressive Cows** - same binary search on answer, different check.
- **Allocate Books** - same as painters, rename boards to pages and painters to students.
- **Capacity to Ship Packages Within D Days** - count days.
- **Koko Eating Bananas** - count hours.
- **Minimize Max Distance to Gas Station** - distance check.
- **K-th Smallest Pair Distance** - count pairs.
- **Reverse the problem:** maximise minimum workload flips logic.
- **Constraint change:** non-contiguous assignment becomes load balancing and is harder.
- **Split Array with extra constraints** - add more rules inside check.

### Second problem in the title: Allocate Books

You have `pages` (pages in each book, in order) and `m` students.
Give each student a **contiguous** set of books, every book to exactly one student,
and minimise the maximum pages given to a student. Every student must get at least
one book, so `m <= n`.

```cpp
int studentsNeeded(const vector<int>& pages, long long limit) {
    int students = 1;
    long long cur = 0;
    for (int p : pages) {
        if (cur + p > limit) {
            ++students;
            cur = p;
        } else {
            cur += p;
        }
    }
    return students;
}

long long allocateBooks(const vector<int>& pages, int m) {
    long long lo = 0, hi = 0;
    for (int p : pages) { lo = max(lo, (long long)p); hi += p; }
    while (lo < hi) {
        long long mid = lo + (hi - lo) / 2;
        if (studentsNeeded(pages, mid) <= m) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
```

For `pages = [12, 34, 67, 90]` and `m = 2`, the answer is `113`
(one student gets `[12,34,67] = 113`, the other gets `[90]`).

## 9. Quick Revision Notes

- Minimize the maximum = binary search on answer.
- Bounds: max item and sum.
- Greedy check counts workers.
- `workers <= k` means limit works.
- Allocate Books is same code with different names.
- Keep item order unchanged.

## 10. Interview Tips

- Mention this is same pattern as Split Array Largest Sum.
- Explain the greedy check clearly.
- Confirm contiguous rule.
- Test `k==1`, `k==n`, and large sums.
