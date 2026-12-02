# 07. Count of Smaller Numbers After Self

**Difficulty:** Hard | **Pattern:** Fenwick Tree (BIT) + Coordinate Compression | **One-line idea:** Scan from right to left and use a Fenwick tree to count how many seen values are smaller.

## 1. Problem (simple words)

You are given an array `nums`. For every position `i`, count how many numbers to its right are strictly smaller than `nums[i]`. Return an array of these counts.

- Input: integer array `nums`.
- Output: array `counts` of the same length.
- Constraint: `n` up to `10^5`; values may be negative or repeated.
- "After self" means indices `j > i`.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [5,2,6,1]
Output: [2,1,1,0]
Explanation: For 5, smaller on right are 2 and 1 (count 2). For 2, only 1. For 6, only 1. For 1, none.
```

Example 2
```
Input:  nums = [-1,-1]
Output: [0,0]
Explanation: Equal values are not strictly smaller, so both counts are 0.
```

Example 3
```
Input:  nums = [3,4,9,6,1]
Output: [1,1,2,1,0]
Explanation: 3 sees 1; 4 sees 1; 9 sees 6 and 1; 6 sees 1; 1 sees nothing.
```

## 3. Brute Force Idea

For each `i`, loop over all `j > i` and compare. This is O(n^2) time and O(1) extra space. Too slow for `n = 10^5`.

## 4. Optimal Approach (step by step)

Pattern: **Fenwick tree (Binary Indexed Tree)** with **coordinate compression**.

Idea:
- Process numbers from right to left. When at index `i`, the tree already contains all numbers to the right.
- Coordinate compression maps values to ranks `1..m`, so the tree only needs size `m`.
- Count of smaller values = prefix sum up to `rank - 1`.
- Then insert the current value with an update at its rank.

Fenwick tree operations:
- `add(pos, delta)`: add to index `pos`, then move to `pos + (pos & -pos)`.
- `query(pos)`: sum from index `pos` down using `pos -= pos & -pos`.

Dry run on sample 1 `[5,2,6,1]`, sorted unique `[1,2,5,6]` with ranks `1..4`:
- 1 (rank 1): query(0)=0 -> count 0; add rank 1.
- 6 (rank 4): query(3)=1 (the 1) -> count 1; add rank 4.
- 2 (rank 2): query(1)=1 -> count 1; add rank 2.
- 5 (rank 3): query(2)=2 (1 and 2) -> count 2.
Result reversed order processed gives `[2,1,1,0]`.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Fenwick {
    int size;
    vector<int> tree;

    explicit Fenwick(int n) : size(n), tree(n + 1, 0) {}

    void add(int pos, int delta) {
        while (pos <= size) {
            tree[pos] += delta;
            pos += pos & -pos;
        }
    }

    int query(int pos) const {
        int total = 0;
        int i = pos;
        while (i > 0) {
            total += tree[i];
            i -= i & -i;
        }
        return total;
    }
};

vector<int> countSmaller(const vector<int>& nums) {
    vector<int> sortedUnique = nums;
    sort(sortedUnique.begin(), sortedUnique.end());
    sortedUnique.erase(unique(sortedUnique.begin(), sortedUnique.end()), sortedUnique.end());

    unordered_map<int, int> rank;
    rank.reserve(sortedUnique.size() * 2);
    for (int i = 0; i < static_cast<int>(sortedUnique.size()); ++i) {
        rank[sortedUnique[i]] = i + 1;
    }

    Fenwick bit(static_cast<int>(sortedUnique.size()));
    vector<int> result(nums.size(), 0);

    for (int i = static_cast<int>(nums.size()) - 1; i >= 0; --i) {
        int r = rank[nums[i]];
        result[i] = bit.query(r - 1);
        bit.add(r, 1);
    }

    return result;
}

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        if (i) cout << ", ";
        cout << v[i];
    }
    cout << "]\n";
}

int main() {
    printVec(countSmaller({5, 2, 6, 1}));     // [2, 1, 1, 0]
    printVec(countSmaller({-1, -1}));         // [0, 0]
    printVec(countSmaller({3, 4, 9, 6, 1}));  // [1, 1, 2, 1, 0]
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n log n) | Sorting plus n queries/updates, each O(log n). |
| Space | O(n) | Fenwick tree and rank map store up to n entries. |

## 7. Edge Cases & Common Mistakes

- Empty array: return an empty list.
- All equal values: every count is 0 (strictly smaller).
- Negative numbers: coordinate compression handles them fine.
- Use `query(rank - 1)` to exclude the value itself.
- Build the rank map on unique sorted values, not on the original array.
- Duplicates on the right must not be counted as smaller.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Reverse Pairs** - count pairs with `nums[i] > 2*nums[j]` - merge sort or BIT with a shifted rank.
- **Count of Smaller Numbers Before Self** - scan left to right instead - same tree, reverse direction.
- **Count Inversions** - count pairs `nums[i] > nums[j]` - merge sort or BIT.
- **Count of Range Sum** - count subarray sums in `[low, high]` - prefix sums plus BIT.
- **Create Sorted Array through Instructions** - insert and count smaller/larger - BIT with compression.
- **Number of Longest Increasing Subsequences** - segment tree by value - different but related structure.
- **Reverse the problem: counts given, rebuild relative order** - process by rank - reconstruct a consistent permutation.
- **K-th Smallest Queries** - order statistics - enhanced Fenwick or segment tree.
- **Maximum Sum Increasing Subsequence** - BIT keyed by value storing max sums.

## 9. Quick Revision Notes

- Process right to left for "after self".
- Compress values to ranks before using the BIT.
- `query(rank - 1)` counts strictly smaller.
- Fenwick update: `pos += pos & -pos`.
- Fenwick query: `pos -= pos & -pos`.
- Complexity O(n log n), space O(n).

## 10. Interview Tips

- Explain why coordinate compression is needed (values can be large or negative).
- Show the tree update and query loops clearly.
- Mention merge sort as an alternative with the same complexity.
- Test duplicates to prove the strict inequality is handled.
