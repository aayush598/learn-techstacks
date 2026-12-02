# 11. Shortest Subarray with Sum at Least K

**Difficulty:** Hard | **Pattern:** Prefix Sum + Monotonic Deque | **One-line idea:** Keep running sums in a helpful order so we can quickly find the shortest window with sum at least K.

## 1. Problem (simple words)

We have a list of numbers. Some numbers can be negative. We want the shortest continuous group of numbers whose total is at least `k`.

**Real-life example:** Imagine daily money changes in your wallet. Some days you gain money, some days you lose money. You want the smallest number of days in a row where your total gain is at least `k`.

**What we need to return:** The length of that shortest group. If no group is big enough, return `-1`.

**Input/constraints in plain words:**
- `nums` is the list of numbers.
- `k` is the target sum.
- The list can have up to `100000` numbers.
- Numbers can be negative, zero, or positive.

## 2. Sample Input / Output

Example 1:
```
Input: nums = [1], k = 1
Output: 1
Explanation: The single element 1 already has sum >= 1.
```

Example 2:
```
Input: nums = [1, 2], k = 4
Output: -1
Explanation: The total sum is 3, which is less than 4, so no subarray works.
```

Example 3:
```
Input: nums = [2, -1, 2], k = 3
Output: 3
Explanation: The whole array sums to 3. No shorter subarray reaches 3.
```

## 3. Brute Force Idea

Try every possible start and end of a group. Add the numbers and check if the sum is at least `k`. This works, but it checks too many groups. For `100000` numbers, it becomes too slow.

## 4. Optimal Approach (step by step)

### The simple idea

We keep a running total from the start of the array. This running total is called a prefix sum (total of numbers from beginning up to now). If running total at right end minus running total at left side is at least `k`, then the middle group has sum at least `k`. We keep useful old running totals in a line (called a deque, a line where we can remove from front or back) so we can find a short answer quickly.

### Real-life analogy

Think of checkpoints on a road showing how far you walked from the start. To know the distance between two checkpoints, subtract the earlier checkpoint from the later one. We keep only helpful checkpoints and throw away bad ones.

### Step-by-step procedure

1. **Make prefix sums.** Create array `P` where `P[0]=0` and `P[i]` is sum of first `i` numbers. This helps us get any group sum quickly: `sum(i..j) = P[j+1] - P[i]`.
2. **Use a deque for candidates.** The deque stores indexes of prefix sums. We want prefix sums in increasing order, because a smaller earlier prefix sum gives a bigger group sum.
3. **Check the front for an answer.** For current index `i`, if `P[i] - P[front] >= k`, we found a valid group. Update answer with length `i-front`. Remove front because using it later would make a longer group.
4. **Remove bad back candidates.** If the last prefix sum in deque is bigger than or equal to current `P[i]`, remove it. Current index is better because it is later and has smaller or equal prefix sum.
5. **Add current index.** Put `i` at the back of deque.
6. **Return result.** After checking all indexes, return best length, or `-1` if none found.

### Small example: see data change

Example: `nums = [2, -1, 2], k = 3`
Prefix sums `P = [0, 2, 1, 3]`

| Step | i | P[i] | Deque before action | What happened | Answer |
|------|---|------|---------------------|---------------|--------|
| 1 | 0 | 0 | [] | Add 0 | inf |
| 2 | 1 | 2 | [0] | 2-0 < 3, so no answer. Add 1 | inf |
| 3 | 2 | 1 | [0,1] | P[1]=2 >= P[2]=1, remove 1. Add 2 | inf |
| 4 | 3 | 3 | [0,2] | 3-0 >= 3, answer becomes 3, remove 0. Add 3 | 3 |

Final answer is `3`.

### Pseudo-code

```text
make prefix sum array P of length n+1
P[0] = 0
for each number, fill P

create empty deque
best = very large

for i from 0 to n:
    while deque not empty and P[i] - P[front] >= k:
        best = min(best, i - front)
        remove front

    while deque not empty and P[back] >= P[i]:
        remove back

    add i to back

if best is still very large: return -1
else return best
```

### Why this is easy to remember

- Prefix sum lets you get group sum by subtraction.
- Front of deque gives shortest valid answer.
- Back of deque removes worse candidates.
- Each index goes in and out of deque only once.
- Negative numbers are why we need deque, not a normal sliding window.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int shortestSubarray(const vector<int>& nums, long long k) {
    int n = static_cast<int>(nums.size());
    vector<long long> prefix(n + 1, 0);
    for (int i = 0; i < n; ++i) {
        prefix[i + 1] = prefix[i] + nums[i];
    }

    deque<int> dq;
    int best = n + 1;

    for (int i = 0; i <= n; ++i) {
        while (!dq.empty() && prefix[i] - prefix[dq.front()] >= k) {
            best = min(best, i - dq.front());
            dq.pop_front();
        }
        while (!dq.empty() && prefix[dq.back()] >= prefix[i]) {
            dq.pop_back();
        }
        dq.push_back(i);
    }

    return best <= n ? best : -1;
}

int main() {
    cout << shortestSubarray({1}, 1) << "\n";          // 1
    cout << shortestSubarray({1, 2}, 4) << "\n";       // -1
    cout << shortestSubarray({2, -1, 2}, 3) << "\n";   // 3
    return 0;
}
```

## 6. Complexity

| Time | Space | Why |
|------|-------|-----|
| O(n) | O(n) | We check each prefix once, and each index enters and leaves the deque only once. The prefix array and deque take extra space. |

## 7. Edge Cases & Common Mistakes

- No valid group: return `-1`.
- Negative numbers mean normal sliding window does not work.
- Single number can be the answer.
- Use `long long` for prefix sums because totals can become large.
- Prefix index math is easy to mess up: group sum is `P[j+1] - P[i]`.
- Do not keep old worse prefix sums at the back.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Minimum Size Subarray Sum (all positive)** - same goal but numbers are positive - simple sliding window works.
- **Subarray Sum Equals K (count)** - count groups with exact sum - use hash map of prefix sums.
- **Count Subarrays with Sum >= K** - count instead of shortest - needs advanced counting.
- **Longest Subarray with Sum <= K (non-negative)** - opposite goal - sliding window for non-negative numbers.
- **Shortest Subarray with Sum at Most K** - change comparison direction carefully.
- **Maximum Sum Subarray of Size K** - fixed size window.
- **Subarray Sums Divisible by K** - use prefix sum remainders in a hash map.
- **Reverse the problem:** if all numbers are positive, deque is not needed.
- **Constraint change:** very large `k` often means answer is `-1`.
- **Minimum Window Substring** - similar window idea, but with character counts.

## 9. Quick Revision Notes

- Build prefix sums first.
- Need `P[right] - P[left] >= k`.
- Deque front checks for answer.
- Deque back removes worse candidates.
- Works even with negative numbers.
- Return `-1` when nothing works.

## 10. Interview Tips

- First explain why normal sliding window fails when negative numbers exist.
- Draw prefix sums for the sample.
- Explain front pop as "found answer" and back pop as "remove worse candidate".
- Test with negative numbers and no-answer case.
