# 33. Maximum Profit in Job Scheduling

**Difficulty:** Hard | **Pattern:** Sorting + DP + Binary Search on ends | **One-line idea:** sort jobs by end time; for each job take it plus the best schedule ending before its start, or skip it.

## 1. Problem (simple words)

You have `n` jobs. Each job has a start time, an end time, and a profit. If you choose a job, you must work on it from its start to its end. Two jobs are compatible if they do not overlap. A job that ends at time t and a job that starts at time t **are** compatible.

Find the maximum total profit from a set of non-overlapping jobs.

- Input: three arrays `startTime`, `endTime`, `profit`, all of the same length.
- Output: maximum total profit.
- Constraints: n up to about 5 * 10^4, times up to about 10^9, profits up to about 10^4.

Times can be large, so an array indexed by time is not practical. Sort and binary search instead.

## 2. Sample Input / Output

Example 1:

```text
Input: startTime = [1, 2, 3, 3], endTime = [3, 4, 5, 6], profit = [50, 10, 40, 70]
Output: 120
Explanation: Take job 1 (1 to 3, profit 50) and job 4 (3 to 6, profit 70).
They touch at time 3, so they do not overlap. Total 120.
```

Example 2:

```text
Input: startTime = [1, 2, 3, 4, 6], endTime = [3, 5, 10, 6, 9],
       profit = [20, 20, 100, 70, 60]
Output: 150
Explanation: Take job 1 (1-3, 20), job 4 (4-6, 70), and job 5 (6-9, 60).
Total 150.
```

Example 3:

```text
Input: startTime = [1, 1, 1], endTime = [2, 3, 4], profit = [5, 6, 7]
Output: 7
Explanation: All jobs overlap, so take the single best job with profit 7.
```

Example 4 (no jobs):

```text
Input: startTime = [], endTime = [], profit = []
Output: 0
Explanation: There is nothing to schedule.
```

## 3. Brute Force Idea

Try every subset of jobs, check whether the chosen jobs overlap, and keep the best profit. There are 2^n subsets, so the time is O(2^n * n) or more. Even a recursive "take or skip" without memoization can branch exponentially. We need to sort jobs and reuse subproblem answers.

## 4. Optimal Approach (step by step)

Pattern: weighted interval scheduling with DP and binary search.

Step 1: sort jobs by end time.

Create triples `(end, start, profit)` and sort them by end. Sorting by end time gives a natural order: when we consider job i, all compatible jobs must end at or before `start_i`, and they appear earlier in the sorted list.

Step 2: define the DP.

Let `dp[i]` = maximum profit using the first i jobs in the sorted order.

- `dp[0] = 0`: no jobs, no profit.
- For job i (1-indexed after sorting), let `(e, s, p)` be its end, start, and profit.
- Find `k` = the number of jobs among the first i-1 that end at or before `s`. Because the array is sorted by end, this is a binary search.
- We have two choices:
  - Skip job i: `dp[i-1]`.
  - Take job i: `dp[k] + p`, because the best compatible schedule uses the first k jobs.
- `dp[i] = max(dp[i-1], dp[k] + p)`.

Step 3: binary search.

Keep a sorted list `ends` of the end times. For start `s`, `upper_bound(ends.begin(), ends.begin() + (i-1), s)` gives the count of ends <= s among the first i-1 jobs. That count is exactly `k`, and `dp[k]` is the best profit for those jobs.

Why `upper_bound` and not `lower_bound`? We want jobs that end at time s to be compatible, so `<= s` is allowed. `upper_bound` returns the position after all values equal to s.

Dry run on Example 1:

Sorted by end: `(3,1,50)`, `(4,2,10)`, `(5,3,40)`, `(6,3,70)`.

| i | Job (end, start, profit) | k = ends <= start | dp[i] |
|---|--------------------------|-------------------|-------|
| 1 | (3, 1, 50) | 0 | max(0, 0+50) = 50 |
| 2 | (4, 2, 10) | 0 | max(50, 0+10) = 50 |
| 3 | (5, 3, 40) | 1 | max(50, 50+40) = 90 |
| 4 | (6, 3, 70) | 1 | max(90, 50+70) = 120 |

Answer 120.

Pseudo-code:

```text
jobs = sorted(zip(endTime, startTime, profit))
ends = [end for each job]
dp[0] = 0
for i in 1..n:
  e, s, p = jobs[i-1]
  k = upper_bound(ends[0:i-1], s)
  dp[i] = max(dp[i-1], dp[k] + p)
return dp[n]
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int jobScheduling(const vector<int>& startTime, const vector<int>& endTime,
                  const vector<int>& profit) {
    int n = (int)startTime.size();
    struct Job { int end, start, profit; };
    vector<Job> jobs(n);
    for (int i = 0; i < n; ++i) {
        jobs[i] = {endTime[i], startTime[i], profit[i]};
    }
    sort(jobs.begin(), jobs.end(), [](const Job& a, const Job& b) {
        return a.end < b.end;
    });

    vector<int> ends(n);
    for (int i = 0; i < n; ++i) ends[i] = jobs[i].end;

    vector<int> dp(n + 1, 0);
    for (int i = 1; i <= n; ++i) {
        int s = jobs[i - 1].start;
        int gain = jobs[i - 1].profit;
        int k = int(upper_bound(ends.begin(), ends.begin() + (i - 1), s) - ends.begin());
        dp[i] = max(dp[i - 1], dp[k] + gain);
    }

    return dp[n];
}

int main() {
    cout << jobScheduling({1,2,3,3}, {3,4,5,6}, {50,10,40,70}) << "\n";
    cout << jobScheduling({1,2,3,4,6}, {3,5,10,6,9}, {20,20,100,70,60}) << "\n";
    cout << jobScheduling({1,1,1}, {2,3,4}, {5,6,7}) << "\n";
    cout << jobScheduling({}, {}, {}) << "\n";
    return 0;
}
```

Output:

```text
120
150
7
0
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n log n) | O(n) | Sorting is O(n log n); each job does one binary search and O(1) DP work. The `ends` and `dp` arrays are O(n). |

## 7. Edge Cases & Common Mistakes

- Empty input: return 0. The loops handle n = 0.
- Jobs that touch at a point (one ends where the next starts) are compatible. Use `upper_bound` to include ends equal to the start.
- Using `lower_bound` would wrongly exclude a job ending exactly at the start time.
- Sort by end time, not start time. The DP relies on compatible jobs appearing earlier.
- 1-indexed `dp` versus 0-indexed jobs: `jobs[i-1]` pairs with `dp[i]`, and `dp[k]` uses the first k jobs.
- Duplicate end times are fine; the sorted `ends` list stays non-decreasing.
- Large time values are fine because we only compare and binary search; no time-indexed array is allocated.
- Only one job can be chosen if all jobs overlap. The max with `dp[i-1]` handles that.
- Profit may be zero or positive. The DP works; if negative profits were allowed, skipping would still be correct via `dp[i-1]`.

## 8. Pattern Family / Variations

- **Weighted Interval Scheduling (max weight)** - the same problem with arbitrary weights - identical DP; this is the general name.
- **Maximum Number of Non-Overlapping Intervals** - profit is 1 for every job - sort by end and use a greedy count instead of DP.
- **Minimum Number of Arrows to Burst Balloons** - intervals on a line, minimize points that hit all - sort by end and greedily place arrows.
- **Meeting Rooms II** - find the maximum number of overlapping meetings - sort starts and ends and use two pointers or a heap.
- **Non-Overlapping Intervals (minimum removals)** - keep the most intervals - greedy by earliest end time.
- **Reverse the problem: minimize total profit lost** - total profit minus the best schedule - the same DP; subtract from the sum of all profits.
- **At most k non-overlapping jobs** - add a count dimension - state `(i, k)` or use min-cost flow for large k.
- **Jobs with deadlines and unit time** - schedule for maximum profit within deadlines - sort by profit and use a disjoint-set or heap for free slots.
- **Jobs with release times and one machine** - start times constrain the order - use DP with more state, or a priority queue sweep.

## 9. Quick Revision Notes

- Sort jobs by end time; keep `(end, start, profit)`.
- `dp[i]` = best profit using the first i sorted jobs.
- Find k = count of jobs ending <= current start via `upper_bound`.
- `dp[i] = max(dp[i-1], dp[k] + profit)`.
- Touching intervals are compatible, so use `upper_bound`.
- Time O(n log n), space O(n).

## 10. Interview Tips

- Explain why sorting by end time makes the compatibility check a prefix.
- Show the take-or-skip choice and how `dp[k]` captures all compatible earlier jobs.
- Mention `upper_bound` versus `lower_bound` for the touching-interval rule.
- Time budget: about 15 minutes. Test empty input, all-overlapping jobs, and the sample.
