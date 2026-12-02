# 17. Painter's Partition / Allocate Books

**Difficulty:** Hard | **Pattern:** Binary Search on the Answer + Greedy Check | **One-line idea:** Guess the maximum time allowed, then greedily count how many painters are needed.

## 1. Problem (simple words)

**Painter's Partition:** You have `n` boards with given lengths and `k` painters.
Each painter paints a **contiguous** group of boards, and one board is painted by only
one painter. All painters work in parallel. Minimise the **maximum total time**
(the largest sum of board lengths given to one painter).

Input: `boards` (lengths) and `k` (painters).
Output: one integer, the minimum possible maximum workload.

Constraints: `1 <= n <= 10^5`, `1 <= k <= n`, `0 <= boards[i] <= 10^9`.
This is exactly the same shape as Split Array Largest Sum and Aggressive Cows
(see the Pattern Family for the shared "binary search on the answer" template).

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

Try every way to place `k - 1` cut points between boards.
Compute the largest group sum for each placement and take the minimum.
This is exponential in `k`, so it is not usable for `n = 10^5`.

## 4. Optimal Approach (step by step)

Name: **Binary search on the answer** (shared with Split Array Largest Sum,
Aggressive Cows, Allocate Books, K-th Smallest Pair Distance, and
Minimize Max Distance to Gas Station).

The answer lies between:
- `low = max(boards)`: a painter must paint the longest single board.
- `high = sum(boards)`: one painter paints everything.

For a guessed limit `L`, greedily count painters:
- Start with one painter and a running sum `0`.
- Add boards one by one.
- If adding the next board would exceed `L`, give it to a new painter.
- If the number of painters needed is `<= k`, the limit `L` is feasible.

Because a larger limit never needs more painters, feasibility is monotonic.
Binary search the smallest feasible `L`.

Dry run on sample 1, `boards = [10,20,30,40]`, `k = 2`:

- Bounds: `low = 40`, `high = 100`.
- `mid = 70`: groups [10,20,30]=60, [40]=40 -> 2 painters. Feasible; `high = 70`.
- `mid = 55`: [10,20]=30, [30]=30, [40]=40 -> 3 painters. Not feasible; `low = 56`.
- `mid = 63`: [10,20,30]=60, [40]=40 -> 2 painters. Feasible; `high = 63`.
- `mid = 59`: [10,20]=30, [30]=30, [40]=40 -> 3 painters. `low = 60`.
- `mid = 61`: [10,20,30]=60, [40] -> 2 painters. `high = 61`.
- `mid = 60`: 2 painters. `high = 60`. Answer `60`.

Pseudo-code:
```
lo, hi = max(boards), sum(boards)
while lo < hi:
    mid = (lo + hi) // 2
    if painters_needed(mid) <= k:
        hi = mid
    else:
        lo = mid + 1
return lo
```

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

| Time | Space | Reason |
|------|-------|--------|
| O(n log(sum)) | O(1) | Each greedy count is `O(n)`; binary search runs `log(sum)` times. |

## 7. Edge Cases & Common Mistakes

- `k = 1`: answer is the total sum.
- `k = n`: answer is the maximum single board.
- `k > n`: not allowed in the standard version; if allowed, empty painters make the answer `max(boards)`.
- Start `low` at `max(boards)`, never at `0`.
- Use `painters <= k`, because using fewer painters than allowed is fine.
- Zero-length boards are harmless but must still be assigned.
- Use 64-bit sums in C++ to avoid overflow.
- Do not sort the boards; the order must stay contiguous.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Split Array Largest Sum** - identical problem with `m` parts - same binary search and greedy check.
- **Aggressive Cows** - maximise the minimum distance instead - same template, different check.
- **Allocate Books** (the second problem in this title) - books have pages, `m` students, minimise the maximum pages - the exact same code with `boards -> pages` and `k -> students`.
- **Capacity to Ship Packages Within D Days** - minimise ship capacity - count days needed.
- **Koko Eating Bananas** - minimise speed - count hours needed.
- **Minimize Max Distance to Gas Station** - add gas stations - binary search a floating-point distance.
- **K-th Smallest Pair Distance** - count pairs within a distance - binary search on the distance.
- **Reverse the problem:** maximise the minimum workload when each painter must get at least one board - flip the comparison and search downward.
- **Constraint change:** painters do not need contiguous boards - then the problem becomes load balancing and is much harder.
- **Split Array into K Subarrays to Minimize the Largest Sum with a limit on parts** - add a second constraint to the check.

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

- This is Split Array Largest Sum with a story.
- Bounds: `max(boards)` to `sum(boards)`.
- Greedy count painters by cutting before a board would overflow the limit.
- Feasible when `painters <= k`.
- Binary search the smallest feasible limit.
- Allocate Books uses the same code with pages and students.

## 10. Interview Tips

- Recognise out loud that the problem asks to minimise a maximum, a signal for binary search on the answer.
- Explain the greedy check in terms of "keep adding until it would overflow".
- Mention the identical structure of Aggressive Cows and Split Array Largest Sum.
- Confirm whether `k > n` is allowed, as it changes the edge case.
