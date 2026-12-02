# 19. Find K-th Smallest Pair Distance

**Difficulty:** Hard | **Pattern:** Binary Search on the Answer + Two-Pointer Counting | **One-line idea:** Guess a distance, count how many pairs are within that distance, and binary search to the k-th smallest.

## 1. Problem (simple words)

We have a list of numbers. Pick any two numbers and look at their distance `|a-b|`. If we list distances of all pairs from smallest to biggest, we want the k-th one.

**Real-life example:** Imagine houses on a road. You can measure distance between any two houses. You want the k-th smallest distance among all house pairs.

**What we need to return:** The k-th smallest pair distance.

**Input/constraints in plain words:**
- `nums` is the array.
- `k` tells which smallest distance to return.
- Array can have up to `10^4` numbers, so checking all pairs directly is too much memory/time in bad ways.
- Distances are absolute differences.

## 2. Sample Input / Output

Example 1:
```
Input: nums = [1, 3, 1], k = 1
Output: 0
Explanation: Pair distances are 0, 2, 2. The 1st smallest is 0.
```

Example 2:
```
Input: nums = [1, 1, 1], k = 2
Output: 0
Explanation: All three pairs have distance 0.
```

Example 3:
```
Input: nums = [1, 6, 1], k = 3
Output: 5
Explanation: Pair distances are 0, 5, 5. The 3rd smallest is 5.
```

## 3. Brute Force Idea

Make every pair, calculate distance, store all distances, sort them, and pick k-th. There are `n*(n-1)/2` pairs. For `10^4` numbers, storing all pairs is too much.

## 4. Optimal Approach (step by step)

### The simple idea

Do not create all pair distances. Guess a distance `d` and count how many pairs have distance <= `d`. If count is at least `k`, `d` is enough, try smaller. If count is less than `k`, try bigger. Counting is fast after sorting the array using two pointers (two indexes moving forward).

### Real-life analogy

Instead of measuring every pair and writing all results, you ask: "How many house pairs are within 5 km?" If enough pairs, try 4 km. If not enough, try 6 km.

### Step-by-step procedure

1. **Sort array.** Sorting makes close values near each other.
2. **Set range.** `lo=0`, `hi=max(nums)-min(nums)`.
3. **Guess mid distance.** 
4. **Count pairs with difference <= mid.** Use `left` and `right`. For each `right`, move `left` forward while `nums[right]-nums[left] > mid`. Then all pairs `(left..right-1, right)` are valid. Add `right-left`.
5. **Binary search decision.** If count >= k, `hi=mid`. Else `lo=mid+1`.
6. **Return `lo`.**

### Small example: see data change

Example 3 sorted: `nums=[1,1,6], k=3`

| Step | lo | hi | mid | Pairs with distance <= mid | Count >= 3? | New range |
|------|----|----|-----|----------------------------|-------------|-----------|
| 1 | 0 | 5 | 2 | only (1,1) => 1 pair | No | lo=3 |
| 2 | 3 | 5 | 4 | only (1,1) => 1 pair | No | lo=5 |
| 3 | 5 | 5 | - | stop | - | answer=5 |

You can also see mid=5 gives pairs (1,1),(1,6),(1,6) = 3 pairs.

### Pseudo-code

```text
sort nums
lo = 0
hi = nums[last] - nums[first]

while lo < hi:
    mid = (lo + hi) / 2
    if countPairs(mid) >= k:
        hi = mid
    else:
        lo = mid + 1

return lo

function countPairs(limit):
    count = 0
    left = 0
    for right from 0 to n-1:
        while nums[right] - nums[left] > limit:
            left++
        count += right - left
    return count
```

### Why this is easy to remember

- Sort first.
- Binary search the distance.
- Two pointers count pairs within distance.
- `count >= k` means distance can be smaller or equal.
- Never store all pairs.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

long long countPairs(const vector<int>& nums, int limit) {
    long long count = 0;
    int left = 0;
    for (int right = 0; right < static_cast<int>(nums.size()); ++right) {
        while (nums[right] - nums[left] > limit) {
            ++left;
        }
        count += right - left;
    }
    return count;
}

int kthSmallestPairDistance(vector<int> nums, int k) {
    sort(nums.begin(), nums.end());
    int lo = 0;
    int hi = nums.back() - nums.front();

    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (countPairs(nums, mid) >= k) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }

    return lo;
}

int main() {
    cout << kthSmallestPairDistance({1, 3, 1}, 1) << "\n"; // 0
    cout << kthSmallestPairDistance({1, 1, 1}, 2) << "\n"; // 0
    cout << kthSmallestPairDistance({1, 6, 1}, 3) << "\n"; // 5
    return 0;
}
```

## 6. Complexity

| Time | Space | Why |
|------|-------|-----|
| O(n log n + n log D) | O(1) extra | Sorting takes `n log n`. Counting pairs is `O(n)` because left and right move forward. Binary search does this `log D` times. |

## 7. Edge Cases & Common Mistakes

- Duplicate numbers create distance 0 pairs.
- Count can be large; use 64-bit for count.
- Must sort array before two-pointer counting.
- Use `while` to move left.
- Return `lo` at end.
- `k==1` with duplicates should return 0.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Aggressive Cows** - maximise minimum distance - binary search + check.
- **Split Array Largest Sum** - minimise maximum sum - same template.
- **Painter's Partition / Allocate Books** - same template.
- **Minimize Max Distance to Gas Station** - binary search on gap.
- **Kth Smallest Element in a Sorted Matrix** - value binary search + counting.
- **Count Pairs with Distance <= D** - the counting step itself.
- **Maximum Distance Between a Pair of Values** - different two-pointer use.
- **Reverse the problem:** k-th largest pair distance can be converted.
- **Constraint change:** weighted/2D distance makes counting harder.
- **Kth Smallest Subarray Sum** - harder value binary search.

## 9. Quick Revision Notes

- Sort the array.
- Binary search distance from 0 to max-min.
- Count pairs with difference <= mid by two pointers.
- If enough pairs, go lower.
- If not enough, go higher.
- Do not build all pair distances.

## 10. Interview Tips

- Say why sorting is safe: pair distance does not change.
- Explain two-pointer count with a small example.
- Mention 64-bit count.
- Test duplicates and k=1.
