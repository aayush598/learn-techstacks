# 93. Partition to K Equal Sum Subsets

## 1. Problem (simple words)

You have a list of positive numbers and a number `k`. You want to split all numbers into `k` groups. Every group must have the same total sum. Each number can be used in only one group.

- **Real-life example:** Imagine you have bags of candies with different counts. You want to give them to `k` kids so every kid gets the same total number of candies, without opening any bag.
- **What we need to return:** `true` if this split is possible, otherwise `false`.
- **Input/constraints in plain words:**
  - `nums` is an array of positive integers.
  - `k` is the number of groups.
  - Use every number exactly once.
  - Typical size is small (like up to 16 numbers), so trying smart choices is possible.

## 2. Sample Input / Output

Example 1
```
Input:  nums = [4, 3, 2, 3, 5, 2, 1], k = 4
Output: true
Explanation: Groups (5), (1,4), (2,3), (2,3) all sum to 5.
```

Example 2
```
Input:  nums = [1, 2, 3, 4], k = 3
Output: false
Explanation: Total is 10, which cannot be split equally into 3 groups.
```

Example 3
```
Input:  nums = [1, 1, 1, 1], k = 2
Output: true
Explanation: (1,1) and (1,1) both sum to 2.
```

Example 4
```
Input:  nums = [2, 2, 2, 2, 3, 4, 5], k = 4
Output: false
Explanation: Total is 20, target is 5, but the numbers cannot form four groups of 5.
```

## 3. Brute Force Idea

Try putting every number into any of the `k` groups in all possible ways. That is too many combinations. We can do better by stopping early when a group goes over the target sum and by avoiding repeated work when groups look the same.

## 4. Optimal Approach (step by step)

### The simple idea

First, calculate the target sum for each group: `total / k`. Then try to place numbers into `k` buckets (groups) so no bucket goes above target. Place bigger numbers first because they are harder to fit. If a placement fails, undo it and try another bucket.

### Real-life analogy

You have `k` lunch boxes, and each must weigh exactly the same. You start by placing the heaviest items first. If an item does not fit in a box, you try another box. If nothing fits, you move the previous item to a different box.

### Step-by-step procedure

1. **Check basic rules.** Add all numbers. If total is not divisible by `k`, return `false`. Target is `total / k`.
2. **Sort big to small.** Sort numbers in descending order (largest first). If the largest number is bigger than target, return `false`.
3. **Create k buckets.** Keep an array `buckets` with `k` zeros. Each value is the current sum of that bucket.
4. **Place numbers one by one.** For the current number, try putting it into each bucket where `bucket sum + number <= target`.
5. **Skip duplicate bucket states.** If a bucket has the same sum as one you already tried for this number, skip it. It gives the same situation.
6. **Undo and try next.** After adding to a bucket, recurse to place the next number. If it fails, subtract the number back.
7. **Empty bucket shortcut.** If you tried putting a number into an empty bucket and it failed, do not try other empty buckets. Empty buckets are all the same.

### Small example: see data change

Example: `nums = [4,3,2,3,5,2,1]`, `k = 4`, target = `5`. Sorted: `[5,4,3,3,2,2,1]`

| Step | Number to place | Buckets before | Choice | Buckets after | What happened |
|------|-----------------|----------------|--------|---------------|---------------|
| 1 | 5 | [0,0,0,0] | Bucket 1 | [5,0,0,0] | 5 fills bucket 1 exactly |
| 2 | 4 | [5,0,0,0] | Bucket 2 | [5,4,0,0] | 4 goes to empty bucket |
| 3 | 3 | [5,4,0,0] | Bucket 3 | [5,4,3,0] | 3 goes to next bucket |
| 4 | 3 | [5,4,3,0] | Bucket 3 too full, Bucket 4 | [5,4,3,3] | 3 fits in bucket 4 |
| 5 | 2 | [5,4,3,3] | Bucket 2 | [5,6,3,3] impossible, try Bucket 3 | 2 makes bucket 3 become 5 |
| 6 | 2,1 | ... | ... | [5,5,5,5] | All buckets reach target |

### Pseudo-code

```text
total = sum of nums
if total % k != 0: return false
target = total / k
sort nums from big to small
if nums[0] > target: return false

buckets = array of k zeros

function place(index):
    if index == length of nums:
        return true

    value = nums[index]
    tried_sums = empty set
    for each bucket b:
        if buckets[b] + value > target: continue
        if buckets[b] already tried in tried_sums: continue
        remember buckets[b] in tried_sums

        buckets[b] += value
        if place(index + 1): return true
        buckets[b] -= value

        if buckets[b] == 0: break

    return false

return place(0)
```

### Why this is easy to remember

- **Target first:** total must divide evenly by `k`.
- **Big numbers first:** hard items first reduces wasted tries.
- **Buckets are lunch boxes:** never overfill a box.
- **Undo on failure:** add, try, remove.
- **Empty buckets are identical:** do not repeat the same failed empty-bucket test.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    vector<int> nums;
    vector<int> buckets;
    int target = 0;

    bool dfs(int index) {
        if (index == (int)nums.size()) return true;

        int value = nums[index];
        unordered_set<int> tried;
        for (int b = 0; b < (int)buckets.size(); ++b) {
            if (buckets[b] + value > target) continue;
            if (tried.count(buckets[b])) continue;
            tried.insert(buckets[b]);

            buckets[b] += value;
            if (dfs(index + 1)) return true;
            buckets[b] -= value;

            if (buckets[b] == 0) break;
        }
        return false;
    }

public:
    bool canPartitionKSubsets(vector<int> nums_, int k) {
        nums = std::move(nums_);
        int total = accumulate(nums.begin(), nums.end(), 0);
        if (k <= 0 || k > (int)nums.size() || total % k != 0) return false;

        target = total / k;
        sort(nums.begin(), nums.end(), greater<int>());
        if (nums[0] > target) return false;

        buckets.assign(k, 0);
        return dfs(0);
    }
};

int main() {
    Solution sol;
    cout << boolalpha;
    cout << sol.canPartitionKSubsets({4, 3, 2, 3, 5, 2, 1}, 4) << "\n"; // true
    cout << sol.canPartitionKSubsets({1, 2, 3, 4}, 3) << "\n";           // false
    cout << sol.canPartitionKSubsets({1, 1, 1, 1}, 2) << "\n";           // true
    cout << sol.canPartitionKSubsets({2, 2, 2, 2, 3, 4, 5}, 4) << "\n";  // false
    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | Worst case exponential | Each number may try several buckets, but sorting and pruning cut many bad paths. |
| Space | O(n + k) | Recursion can go n deep, and we keep k bucket sums. |

## 7. Edge Cases & Common Mistakes

- **Not divisible:** If total sum is not divisible by `k`, answer is immediately `false`.
- **Too big number:** Any number larger than target makes it impossible.
- **Not sorting:** Without sorting big numbers first, the search can be much slower.
- **Missing undo:** Always subtract the number from the bucket after recursion returns false.
- **Duplicate bucket work:** Skipping already-tried bucket sums is important for speed.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Partition Equal Subset Sum** - `k = 2` - can often be solved with sum-based dynamic programming (table-building method).
- **Split Array Largest Sum** - split into contiguous parts and minimize largest sum - binary search on answer plus greedy check.
- **Fair distribution to workers** - minimize the maximum bucket sum - backtracking or binary search depending on constraints.
- **Repeated numbers** - duplicates appear often - sort and skip same failed choices.
- **Count valid partitions** - do not stop at first success - count all valid ways.
- **3-Partition problem** - exactly three equal groups - same bucket idea, still hard in general.
- **Different bucket capacities** - buckets are not equal - check each bucket's own limit.
- **Minimum number of buckets** - find smallest `k` that works - try possible `k` values with a decision check.

## 9. Quick Revision Notes

- First check: `total % k == 0`.
- Target sum is `total / k`.
- Sort descending, then place numbers into buckets.
- Never let a bucket go above target.
- Skip same bucket sums and use the empty-bucket shortcut.

## 10. Interview Tips

- Start with the simple checks: divisibility and max number.
- Explain why sorting big-first helps.
- Mention that this is a hard search problem, so pruning (early stopping) matters.
- Walk through a small example showing buckets changing.
