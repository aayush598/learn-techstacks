# 08. Reverse Pairs

**Difficulty:** Hard | **Pattern:** Merge Sort (Divide and Conquer) | **One-line idea:** While merging two sorted halves, count pairs where a left value is more than twice a right value.

## 1. Problem (simple words)

We need to count special pairs `(i, j)` in an array where `i` comes before `j`, and `nums[i]` is more than `2 * nums[j]`. This is stricter than a normal inversion (a normal inversion only needs `nums[i] > nums[j]`).

**Real-life example:** Imagine comparing scores from earlier tests to later tests. You count only when an earlier score is more than double a later score.

**What we need to return:** The total number of reverse pairs.

**Input/constraints in plain words:**
- `nums` is an array of integers.
- A valid pair needs `i < j` and `nums[i] > 2 * nums[j]`.
- The array can have up to 50,000 numbers.
- Values can be negative or large, so `2 * nums[j]` may need 64-bit math.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [1,3,2,3,1]
Output: 2
Explanation: The reverse pairs are (1,4) and (3,4), because 3 > 2*1.
```

Example 2
```
Input:  nums = [2,4,3,5,1]
Output: 3
Explanation: Pairs are (0,4), (1,4), and (3,4).
```

Example 3
```
Input:  nums = [1,2,3,4]
Output: 0
Explanation: No element is more than twice any later element.
```

## 3. Brute Force Idea

Check every pair `(i, j)` with `i < j` and test `nums[i] > 2 * nums[j]`. This is simple, but it checks too many pairs for large arrays.

## 4. Optimal Approach (step by step)

### The simple idea

Use merge sort (a method that splits the array, sorts pieces, and merges them back). While merging, the left half and right half are already sorted. That makes it easy to count how many right-half values are small enough to form a reverse pair with each left-half value.

### Real-life analogy

Imagine two sorted piles of papers. If an earlier pile's paper is more than double a later pile's paper, then it will also be more than double all even smaller papers in that later pile. Sorting helps us count in one sweep.

### Step-by-step procedure

1. Split the array into left and right halves until pieces are size 1.
2. Recursively count reverse pairs inside left half and inside right half.
3. Before merging, count cross pairs: for each value in left half, move pointer `j` in right half while `left[i] > 2 * right[j]`. Add `j` (number of valid right items) to the answer.
4. Because left half is sorted, `j` does not need to go back. This keeps counting fast.
5. Merge the two halves into normal sorted order and return the total count.

### Small example: see data change

Sample: `nums = [1,3,2,3,1]`

| Step | Left half | Right half | Cross-pair check | Count added | Note |
|------|-----------|------------|------------------|-------------|------|
| split | [1,3] | [2,3,1] | recurse into parts | 0 | break into small pieces |
| merge [2],[3],[1] | [3] | [1] | 3 > 2*1 | +1 | pair (3,1) |
| merge [2,3],[1] | [2,3] | [1] | 2 > 2? no, 3 > 2 yes | +1 | pair (3,1) in that merge |
| merge [1,3],[1,2,3] | [1,3] | [1,2,3] | 1 > 2? no, 3 > 2 yes for right value 1 | +1 | pair (3,1) across halves |

Total = 2. (The exact split order may vary by implementation, but total count is the same.)

### Pseudo-code

```text
function sortAndCount(arr, left, right):
    if size <= 1: return 0
    mid = middle
    count = sortAndCount(left half) + sortAndCount(right half)

    j = mid
    for i from left to mid-1:
        while j < right and arr[i] > 2*arr[j]:
            j = j + 1
        count = count + (j - mid)

    merge left and right in sorted order
    return count
```

### Why this is easy to remember

- Sort gives order, and order makes counting easier.
- Count cross pairs before merging.
- Use `j` as a moving pointer; it never goes back in the same merge step.
- Check `arr[i] > 2*arr[j]` with 64-bit math.
- Every pair is counted once, at the level where it crosses halves.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

long long mergeSortCount(vector<int>& arr, int left, int right) {
    if (right - left <= 1) return 0;

    int mid = left + (right - left) / 2;
    long long count = mergeSortCount(arr, left, mid) + mergeSortCount(arr, mid, right);

    int j = mid;
    for (int i = left; i < mid; ++i) {
        while (j < right && static_cast<long long>(arr[i]) > 2LL * arr[j]) {
            ++j;
        }
        count += j - mid;
    }

    vector<int> merged;
    merged.reserve(right - left);
    int i = left;
    int k = mid;
    while (i < mid && k < right) {
        if (arr[i] <= arr[k]) {
            merged.push_back(arr[i++]);
        } else {
            merged.push_back(arr[k++]);
        }
    }
    while (i < mid) merged.push_back(arr[i++]);
    while (k < right) merged.push_back(arr[k++]);
    for (int idx = 0; idx < static_cast<int>(merged.size()); ++idx) {
        arr[left + idx] = merged[idx];
    }

    return count;
}

int reversePairs(vector<int> nums) {
    return static_cast<int>(mergeSortCount(nums, 0, static_cast<int>(nums.size())));
}

int main() {
    cout << reversePairs({1, 3, 2, 3, 1}) << "\n"; // 2
    cout << reversePairs({2, 4, 3, 5, 1}) << "\n"; // 3
    cout << reversePairs({1, 2, 3, 4}) << "\n";    // 0
    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | O(n log n) | Merge sort splits into log n levels, and each level does linear work. |
| Space | O(n) | Temporary arrays are used during merging. |

## 7. Edge Cases & Common Mistakes

- Empty array or one element: answer is 0.
- Negative numbers: the comparison still works, but use 64-bit for `2 * nums[j]`.
- Use `>` (strictly greater), not `>=`.
- Count cross pairs before merging, while halves are still in their sorted split form.
- Do not reset the logic incorrectly; `j` moves forward within the same merge count loop.
- The answer can be larger than a normal 32-bit int in some environments; counting in 64-bit is safer.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Count Inversions** - count `nums[i] > nums[j]` - same merge sort with simpler condition.
- **Count of Smaller Numbers After Self** - per-index counts - merge sort with index tracking or BIT.
- **Count of Range Sum** - count subarray sums in a range - prefix sums plus merge sort or BIT.
- **K-th Smallest Pair Distance** - binary search on distance plus two-pointer counting.
- **Maximum Number of Pairs with Difference <= K** - sorting plus two pointers.
- **Reverse the problem: given pair count, reconstruct an array** - build an increasing array to control inversions.
- **Count Pairs with Sum Less Than K** - sort and two pointers - different relation.
- **Number of Pairs Satisfying Inequality** - variations of the `2*x` condition - adjust comparison.
- **Sort an Array** - the merge sort base used here - O(n log n) stable sort.

## 9. Quick Revision Notes

- Split, count left, count right, count cross, merge.
- Cross count uses sorted halves and a moving `j`.
- Condition is `nums[i] > 2 * nums[j]`.
- Use 64-bit for `2 * nums[j]`.
- O(n log n) time, O(n) space.

## 10. Interview Tips

- Explain why sorting helps count many pairs at once.
- State clearly when cross pairs are counted (before merge).
- Mention 64-bit multiplication as a common bug.
- Compare with normal inversion count to show you understand the difference.
