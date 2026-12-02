# 33. Maximum Profit in Job Scheduling

**Difficulty:** Hard | **Pattern:** Sorting + DP + Binary Search on ends | **One-line idea:** Sort jobs by end time; for each job choose "take it + best compatible profit" or "skip it".

## 1. Problem (simple words)

You have jobs. Each job has a start time, an end time, and a profit. You can do jobs that do not overlap. If one job ends at time `t` and another starts at time `t`, that is allowed. Pick jobs to get the maximum total profit.

**Real-life example:** Imagine you are a freelancer. Each project has a start day, end day, and payment. You can take only one project at a time. You want the best total payment.

**What we need to return:** The maximum total profit.

**Input/constraints in plain words:**
- Three arrays/lists: `startTime`, `endTime`, `profit`.
- Jobs cannot overlap in time, but touching at end/start is okay.
- There can be many jobs, and times can be large numbers.
- We need an efficient way, not checking every subset.

## 2. Sample Input / Output

Example 1:

```text
Input: startTime = [1, 2, 3, 3], endTime = [3, 4, 5, 6], profit = [50, 10, 40, 70]
Output: 120
Explanation: Take job 1 (1-3, 50) and job 4 (3-6, 70). Total = 120.
```

Example 2:

```text
Input: startTime = [1, 2, 3, 4, 6], endTime = [3, 5, 10, 6, 9],
       profit = [20, 20, 100, 70, 60]
Output: 150
Explanation: Take jobs (1-3,20), (4-6,70), (6-9,60). Total = 150.
```

Example 3:

```text
Input: startTime = [1, 1, 1], endTime = [2, 3, 4], profit = [5, 6, 7]
Output: 7
Explanation: All overlap, so pick the best single job.
```

Example 4 (no jobs):

```text
Input: startTime = [], endTime = [], profit = []
Output: 0
Explanation: Nothing to schedule.
```

## 3. Brute Force Idea

Try every possible set of jobs and check if they overlap. Keep the set with highest profit. There are too many subsets (`2^n`), so it becomes impossible for large input.

## 4. Optimal Approach (step by step)

### The simple idea

Sort jobs by end time. Then go job by job and decide: skip this job, or take this job and add the best profit from jobs that finished before this job starts. We use binary search (fast lookup in a sorted list) to find compatible jobs quickly.

### Real-life analogy

Think of booking meeting rooms. You sort meetings by when they finish. Before taking a new meeting, you quickly check the last meeting that finished on time so you can combine payments.

### Step-by-step procedure

1. **Make a job list.** Combine each job as `(end, start, profit)`.
   - Why: sorting by end makes compatibility easy.
2. **Sort by end time.**
   - Why: when looking at a job, all compatible jobs are before it.
3. **Create `ends` array and `dp` array.** `ends[i]` is end time of job i. `dp[i]` means best profit using first `i` jobs. Set `dp[0]=0`.
   - Why: `dp[0]=0` because no jobs means zero profit.
4. **For each job, find compatible count `k`.** `k` is how many earlier jobs end `<= start`.
   - Use `upper_bound` (first position greater than value). This includes jobs ending exactly at start.
5. **Take or skip.** `dp[i] = max(dp[i-1], dp[k] + profit)`.
   - Skip: keep previous best.
   - Take: current profit + best compatible profit.
6. **Return `dp[n]`.**

### Small example: see data change

Example 1 sorted by end: `(3,1,50), (4,2,10), (5,3,40), (6,3,70)`.
`ends = [3,4,5,6]`.

| Step | Job (end,start,profit) | k = jobs ending <= start | Take `dp[k]+profit` | Skip `dp[i-1]` | `dp[i]` | What happened |
|------|-------------------------|--------------------------|---------------------|----------------|---------|---------------|
| 1 | (3,1,50) | 0 | 0+50=50 | 0 | 50 | Take first job. |
| 2 | (4,2,10) | 0 | 0+10=10 | 50 | 50 | Skip, profit too small. |
| 3 | (5,3,40) | 1 | 50+40=90 | 50 | 90 | Take job 3 with job 1. |
| 4 | (6,3,70) | 1 | 50+70=120 | 90 | 120 | Take job 4 with job 1. Best. |

Answer is `120`.

### Pseudo-code

```text
jobs = list of (end, start, profit)
sort jobs by end
ends = list of end times
dp[0] = 0

for i from 1 to n:
    (e, s, p) = jobs[i-1]
    k = number of jobs with end <= s   (binary search)
    dp[i] = max(dp[i-1], dp[k] + p)

return dp[n]
```

### Why this is easy to remember

- **Sort by end time.** Finished jobs are easy to check.
- **Two choices only:** take or skip.
- **Binary search finds last compatible job fast.**
- **Use `upper_bound`** because touching at boundary is allowed.
- **`dp[i]` means best using first i jobs.**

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

| Time | Space | Reason in plain words |
|------|-------|------------------------|
| O(n log n) | O(n) | Sorting is `n log n`. Each job does one binary search (`log n`) and one simple DP step. |

## 7. Edge Cases & Common Mistakes

- Empty job list: return `0`.
- Jobs touching at boundary are compatible; use `upper_bound`.
- Do not use `lower_bound`, or you may wrongly reject end == start.
- Sort by end time, not start time.
- Be careful with indexes: `dp[i]` uses first `i` jobs, job data is `jobs[i-1]`.
- Time values can be big; binary search on ends is fine, do not create a time array.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Weighted Interval Scheduling** - same problem, general name.
- **Maximum Number of Non-Overlapping Intervals** - profit is 1, greedy by end time works.
- **Minimum Number of Arrows to Burst Balloons** - greedy end-point grouping.
- **Meeting Rooms II** - count maximum overlapping meetings, use sweep/heap.
- **Non-Overlapping Intervals (minimum removals)** - keep most intervals by earliest end.
- **Minimize profit lost** - total profit minus best scheduled profit.
- **At most k non-overlapping jobs** - add another DP dimension for count k.
- **Jobs with deadlines and unit time** - pick by profit and assign latest free slot.
- **Jobs with release times** - more constraints; may need different DP or heap.

## 9. Quick Revision Notes

- Sort jobs by end time.
- `dp[i] = max(skip, take)`.
- `take = profit + dp[k]`, where k jobs end <= start.
- Use `upper_bound` for touching intervals.
- Time `O(n log n)`.

## 10. Interview Tips

- Explain take/skip clearly; it is the core decision.
- Mention why binary search is needed (fast compatible job lookup).
- Call out the touching-boundary rule.
- Test all-overlapping jobs and empty input.
