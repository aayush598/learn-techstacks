# 15. Split Array Largest Sum

**Difficulty:** Hard | **Pattern:** Binary Search on the Answer + Greedy Check | **One-line idea:** Guess the biggest allowed part sum, then check if we can split the array into m parts without crossing that limit.

## 1. Problem (simple words)

We have a list of non-negative numbers. We must split it into exactly `m` continuous parts. For any split, look at the sum of each part and take the biggest one. We want to make this biggest part as small as possible.

**Real-life example:** You have `m` workers and a line of tasks with different loads. Tasks must stay in order, and each worker takes a continuous chunk. You want to avoid giving any worker a too-heavy chunk.

**What we need to return:** The smallest possible value of the largest part sum.

**Input/constraints in plain words:**
- `nums` is the list of numbers.
- `m` is how many parts we must make.
- Numbers are non-negative.
- Array can be large, and sums can be big (use 64-bit in C++).

## 2. Sample Input / Output

Example 1:
```
Input: nums = [7, 2, 5, 10, 8], m = 2
Output: 18
Explanation: Split as [7,2,5] and [10,8]. The larger sum is 14 vs 18, so the answer is 18.
```

Example 2:
```
Input: nums = [1, 2, 3, 4, 5], m = 2
Output: 9
Explanation: Best split is [1,2,3] and [4,5], giving max(6, 9) = 9.
```

Example 3:
```
Input: nums = [1, 4, 4], m = 3
Output: 4
Explanation: Every part is one element, so the largest is max(1, 4, 4) = 4.
```

## 3. Brute Force Idea

Try every possible place to cut the array into `m` parts. For each split, compute the largest part sum and keep the smallest among these. There are too many ways to cut, so this is too slow.

## 4. Optimal Approach (step by step)

### The simple idea

Instead of trying all cuts, guess an answer: "Can we keep every part sum <= `L`?" If yes, try smaller `L`. If no, try bigger `L`. This guessing method is binary search on the answer (keep halving the possible range). The check is greedy (take the simple best choice now): fill current part until next number would cross `L`.

### Real-life analogy

You are testing bag weight limits. If workers can carry bags with limit 20kg, maybe 18kg also works. If 10kg fails, 9kg will also fail. So you test limits smartly in the middle.

### Step-by-step procedure

1. **Set the range.** Lowest possible answer is `max(nums)` because one part must hold the biggest number. Highest is `sum(nums)` because one part can hold everything.
2. **Pick middle limit.** `mid = (lo+hi)/2`.
3. **Check if `mid` works.** Go left to right. Add numbers to current part. If adding next number makes sum > `mid`, start a new part. Count how many parts needed.
4. **Decide direction.** If parts needed <= `m`, `mid` is possible, try smaller: `hi = mid`. Otherwise `mid` is too small, try bigger: `lo = mid+1`.
5. **Stop when `lo == hi`.** That value is the answer.

### Small example: see data change

Example 1: `nums=[7,2,5,10,8], m=2`

| Step | lo | hi | mid | Parts needed with limit mid | What happened | Next range |
|------|----|----|-----|-----------------------------|---------------|------------|
| 1 | 10 | 32 | 21 | 2 ([7,2,5]=14, [10,8]=18) | Works | hi=21 |
| 2 | 10 | 21 | 15 | 3 ([7,2,5]=14,[10],[8]) | Too small | lo=16 |
| 3 | 16 | 21 | 18 | 2 ([7,2,5]=14,[10,8]=18) | Works | hi=18 |
| 4 | 16 | 18 | 17 | 3 | Too small | lo=18 |
| 5 | 18 | 18 | - | - | stop | answer=18 |

### Pseudo-code

```text
lo = max(nums)
hi = sum(nums)

while lo < hi:
    mid = (lo + hi) / 2
    if canSplit(mid):
        hi = mid
    else:
        lo = mid + 1

return lo

function canSplit(limit):
    parts = 1
    currentSum = 0
    for x in nums:
        if currentSum + x > limit:
            parts = parts + 1
            currentSum = x
        else:
            currentSum = currentSum + x
    return parts <= m
```

### Why this is easy to remember

- Answer range is from biggest element to total sum.
- If a limit works, bigger limit also works.
- Greedy check: fill part until it would overflow.
- `parts <= m` means limit is good.
- Binary search finds the smallest good limit.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

bool canSplit(const vector<int>& nums, int m, long long limit) {
    int parts = 1;
    long long cur = 0;
    for (int x : nums) {
        if (cur + x > limit) {
            ++parts;
            cur = x;
        } else {
            cur += x;
        }
    }
    return parts <= m;
}

int splitArray(const vector<int>& nums, int m) {
    long long lo = 0;
    long long hi = 0;
    for (int x : nums) {
        lo = max(lo, static_cast<long long>(x));
        hi += x;
    }

    while (lo < hi) {
        long long mid = lo + (hi - lo) / 2;
        if (canSplit(nums, m, mid)) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }
    return static_cast<int>(lo);
}

int main() {
    cout << splitArray({7, 2, 5, 10, 8}, 2) << "\n"; // 18
    cout << splitArray({1, 2, 3, 4, 5}, 2) << "\n";  // 9
    cout << splitArray({1, 4, 4}, 3) << "\n";        // 4
    return 0;
}
```

## 6. Complexity

| Time | Space | Why |
|------|-------|-----|
| O(n * log(sum)) | O(1) | Each check scans the array once. Binary search tries about `log(sum)` limits. We only keep a few variables. |

## 7. Edge Cases & Common Mistakes

- `m == 1`: answer is total sum.
- `m == n`: answer is max element.
- `lo` must start at `max(nums)`, not 0.
- Use `parts <= m`, not `parts == m`.
- Use 64-bit for sums.
- Do not reorder the array; parts must be continuous.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Aggressive Cows** - maximise minimum distance - same binary search on answer.
- **Painter's Partition / Allocate Books** - same split/check idea.
- **Capacity to Ship Packages Within D Days** - minimise capacity, count days.
- **Koko Eating Bananas** - minimise speed, count hours.
- **Minimum Number of Days to Make Bouquets** - minimise days, count bouquets.
- **Find K-th Smallest Pair Distance** - binary search distance, count pairs.
- **Minimize Max Distance to Gas Station** - binary search gap, may need decimal.
- **Reverse the problem:** maximise minimum part sum changes the check.
- **Constraint change:** allowing empty parts changes rules.
- **Divide Chocolate / split with custom cost** - same template, different check.

## 9. Quick Revision Notes

- Range: `max(nums)` to `sum(nums)`.
- Guess `mid` as max allowed part sum.
- Greedy check counts parts needed.
- If parts <= m, try smaller.
- Else try bigger.
- Answer is smallest working limit.

## 10. Interview Tips

- Say "minimize the maximum" means binary search on answer.
- Explain why greedy gives fewest parts.
- Mention `parts <= m` is enough.
- Test `m==1`, `m==n`, and zeros.
