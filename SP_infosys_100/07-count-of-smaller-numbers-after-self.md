# 07. Count of Smaller Numbers After Self

**Difficulty:** Hard | **Pattern:** Fenwick Tree (BIT) + Coordinate Compression | **One-line idea:** Scan from right to left and use a Fenwick tree to count how many seen values are smaller.

## 1. Problem (simple words)

For each number in the list, we want to know how many numbers to its right are smaller than it. We do this for every position and return all those counts.

**Real-life example:** Imagine people standing in a line facing right. Each person asks, "How many people to my right are shorter than me?" We want everyone's answer.

**What we need to return:** A list of counts, one count for each number in the input.

**Input/constraints in plain words:**
- `nums` is a list of integers.
- "After self" means positions to the right (`j > i`).
- "Smaller" means strictly smaller, not equal.
- The list can be long (up to 100,000 numbers), and values can be negative or repeated.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [5,2,6,1]
Output: [2,1,1,0]
Explanation: For 5, smaller on right are 2 and 1. For 2, only 1. For 6, only 1. For 1, none.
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

For each number, look at every number to its right and count how many are smaller. This is easy, but it compares many pairs. For a big list, it becomes too slow.

## 4. Optimal Approach (step by step)

### The simple idea

We scan the array from right to left. We keep a Fenwick tree (also called BIT, a simple structure that can quickly count how many numbers have appeared in a range). When we are at a number, the tree already has all numbers to its right. We ask: "How many numbers smaller than this one have I seen?" Then we add the current number to the tree.

### Real-life analogy

Imagine walking backward through a line and keeping a scoreboard of heights you have already seen. Before adding your own height, you check the scoreboard to see how many shorter people are already recorded.

### Step-by-step procedure

1. **Coordinate compression (make values small ranks):** Values can be negative or large. Sort unique values and give each a rank like 1,2,3,... This makes them easy to use in the tree.
2. Create a Fenwick tree of size equal to number of ranks.
3. Scan `nums` from right to left.
4. For current value, get its rank `r`. Ask the tree for `query(r - 1)`. This gives how many numbers with smaller rank are already on the right.
5. Store that answer for current index.
6. Add current rank to the tree with `add(r, 1)`, meaning "I have seen this value once."
7. Return the result array.

### Small example: see data change

Sample: `nums = [5,2,6,1]`, sorted unique values `[1,2,5,6]`, ranks: 1->1, 2->2, 5->3, 6->4

| Step (right to left) | Value | Rank | Smaller seen before adding? (query rank-1) | Add to tree | Result so far |
|----------------------|-------|------|-------------------------------------------|-------------|---------------|
| i=3 | 1 | 1 | query(0)=0 | add rank 1 | [_,_,_,0] |
| i=2 | 6 | 4 | query(3)=1 (saw 1) | add rank 4 | [_,_,1,0] |
| i=1 | 2 | 2 | query(1)=1 (saw 1) | add rank 2 | [_,1,1,0] |
| i=0 | 5 | 3 | query(2)=2 (saw 1,2) | add rank 3 | [2,1,1,0] |

### Pseudo-code

```text
ranks = compress nums to 1..m
tree = Fenwick tree of size m
result = array of zeros

for i from n-1 down to 0:
    r = rank of nums[i]
    result[i] = tree.query(r - 1)
    tree.add(r, 1)

return result
```

### Why this is easy to remember

- Go right to left, so the tree only contains numbers on the right.
- Compress values to ranks because Fenwick trees need small indexes.
- `query(r-1)` means "count smaller".
- `add(r,1)` means "record this number".
- Strictly smaller means do not include same rank.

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

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | O(n log n) | Sorting and each Fenwick tree query/update takes log n steps. |
| Space | O(n) | We store ranks, the tree, and the answer. |

## 7. Edge Cases & Common Mistakes

- Empty array: return an empty list.
- All equal values: every count is 0 because we need strictly smaller.
- Negative numbers: coordinate compression handles them fine.
- Use `query(r - 1)`, not `query(r)`, to avoid counting equal values.
- Process from right to left; left to right counts "before self" instead.
- Build ranks on unique sorted values.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Reverse Pairs** - count pairs with `nums[i] > 2*nums[j]` - merge sort or BIT with a shifted rank.
- **Count of Smaller Numbers Before Self** - scan left to right instead - same tree, reverse direction.
- **Count Inversions** - count pairs `nums[i] > nums[j]` - merge sort or BIT.
- **Count of Range Sum** - count subarray sums in `[low, high]` - prefix sums plus BIT.
- **Create Sorted Array through Instructions** - insert and count smaller/larger - BIT with compression.
- **Number of Longest Increasing Subsequences** - segment tree by value - different structure.
- **Reverse the problem: counts given, rebuild relative order** - process by rank - reconstruct a consistent order.
- **K-th Smallest Queries** - order statistics - enhanced Fenwick or segment tree.
- **Maximum Sum Increasing Subsequence** - BIT keyed by value storing max sums.

## 9. Quick Revision Notes

- Process right to left for "after self".
- Compress values to ranks before using the tree.
- `query(rank - 1)` counts strictly smaller.
- `add(rank, 1)` records the current number.
- O(n log n) time, O(n) space.

## 10. Interview Tips

- Explain why coordinate compression is needed (values can be large or negative).
- Say clearly that equal values should not be counted.
- Mention merge sort as another valid O(n log n) solution.
- Walk through the small sample to show the tree idea.
