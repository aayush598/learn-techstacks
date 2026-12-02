# 79. Candy / Task Scheduler (Greedy)

**Difficulty:** Hard | **Pattern:** Greedy (Two Pass / Frequency Slots) | **One-line idea:** Use greedy local rules to satisfy neighbor constraints (Candy) and idle-time constraints (Task Scheduler).

## 1. Problem (simple words)

This file covers **two** greedy problems.

### A. Candy
Children stand in a line. Each child has a rating. Give candies with rules:
- Every child gets at least 1 candy.
- If a child has higher rating than a neighbor, that child must get more candies than that neighbor.

Return the minimum total candies.

Input: `ratings` array. Output: integer total.

### B. Task Scheduler
You have CPU tasks represented by letters. Same tasks must be separated by at least `n` cooldown intervals. Each interval does one task or stays idle.

Return the least number of intervals to finish all tasks.

Input: `tasks`, `n` cooldown. Output: integer intervals.

## 2. Sample Input / Output

Example 1 (Candy)
```
Input:  ratings = [1,0,2]
Output: 5
Explanation: Candies [2,1,2]. Total 5.
```

Example 2 (Candy)
```
Input:  ratings = [1,2,2]
Output: 4
Explanation: Candies [1,2,1].
```

Example 3 (Task Scheduler)
```
Input:  tasks = ["A","A","A","B","B","B"], n = 2
Output: 8
Explanation: A B idle A B idle A B.
```

Example 4 (Task Scheduler)
```
Input:  tasks = ["A","A","A","B","B","B"], n = 0
Output: 6
```

## 3. Brute Force Idea

**Candy:** Try all candy assignments satisfying rules and minimize sum. Too many combinations.

**Task Scheduler:** Simulate all possible task orders and pick shortest schedule. Exponential.

Both need greedy observations.

## 4. Optimal Approach (step by step)

### A. Candy - Two Pass Greedy

Pattern: **Left-to-right and right-to-left greedy**.

Steps:
1. Create `candies = [1] * n`.
2. Left pass: if `ratings[i] > ratings[i-1]`, set `candies[i] = candies[i-1] + 1`.
3. Right pass: if `ratings[i] > ratings[i+1]`, set `candies[i] = max(candies[i], candies[i+1] + 1)`.
4. Sum candies.

### B. Task Scheduler - Greedy by Most Frequent Task

Pattern: **Count frequencies / frame formula**.

Let `max_freq` be highest count, and `max_count` be how many tasks have this count.
Formula:
`ans = max(len(tasks), (max_freq - 1) * (n + 1) + max_count)`

Why: make `max_freq - 1` frames of size `n+1`, put one of most frequent tasks in each frame start. Last frame has `max_count` tasks. If tasks fill all gaps, answer is just total tasks.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int candy(vector<int>& ratings) {
        int n = (int)ratings.size();
        if (n == 0) return 0;
        vector<int> candies(n, 1);

        for (int i = 1; i < n; ++i) {
            if (ratings[i] > ratings[i - 1]) {
                candies[i] = candies[i - 1] + 1;
            }
        }
        for (int i = n - 2; i >= 0; --i) {
            if (ratings[i] > ratings[i + 1]) {
                candies[i] = max(candies[i], candies[i + 1] + 1);
            }
        }

        int total = 0;
        for (int c : candies) total += c;
        return total;
    }

    int leastInterval(vector<char>& tasks, int n) {
        if (n == 0) return (int)tasks.size();
        vector<int> freq(26, 0);
        for (char t : tasks) freq[t - 'A']++;

        int maxFreq = 0;
        for (int f : freq) maxFreq = max(maxFreq, f);
        int maxCount = 0;
        for (int f : freq) if (f == maxFreq) ++maxCount;

        int formula = (maxFreq - 1) * (n + 1) + maxCount;
        return max((int)tasks.size(), formula);
    }
};

int main() {
    Solution sol;

    vector<int> r1 = {1, 0, 2};
    cout << sol.candy(r1) << "\n"; // 5

    vector<int> r2 = {1, 2, 2};
    cout << sol.candy(r2) << "\n"; // 4

    vector<char> t1 = {'A','A','A','B','B','B'};
    cout << sol.leastInterval(t1, 2) << "\n"; // 8

    vector<char> t2 = {'A','A','A','B','B','B'};
    cout << sol.leastInterval(t2, 0) << "\n"; // 6

    return 0;
}
```

## 6. Complexity

| Problem | Time | Space | Reason |
|---------|------|-------|--------|
| Candy | O(n) | O(n) | Two passes over ratings and candies array. |
| Task Scheduler | O(t) | O(1) | Count 26 task types; `t` is number of tasks. |

## 7. Edge Cases & Common Mistakes

- Candy: equal ratings do not require more candies.
- Candy: forgetting `max(...)` in right pass breaks left-side rule.
- Candy: single child should return 1.
- Task Scheduler: when `n == 0`, answer is just `tasks.size()`.
- Task Scheduler: many different tasks can fill idle slots; use `max(len(tasks), formula)`.
- Task Scheduler: count all tasks with max frequency, not just one.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Gas Station** - circular greedy feasibility - track total and current tank.
- **Jump Game II** - minimum jumps - greedy by farthest reach per level.
- **Task Scheduler with different cooldowns** - each task type has own cooldown - heap + time simulation.
- **Reorganize String** - no same adjacent chars - greedy by max frequency / heap.
- **Rearrange String k Distance Apart** - like task scheduler for strings - max heap + cooldown queue.
- **Least Interval with task order given** - cannot reorder - simple simulation.
- **Minimum Number of Refueling Stops** - greedy with max heap - pick best past station.
- **Candy with k neighbors** - more local constraints - usually hard; may need graph/greedy approximation depending on variant.
- **Reverse constraint: maximize idle time** - opposite objective - place same tasks close when allowed; unusual, analyze formula inverse.

## 9. Quick Revision Notes

- Candy: left pass for right-neighbor violations, right pass for left-neighbor violations.
- Candy right pass uses `max(current, right+1)`.
- Task Scheduler frame formula: `(max_freq-1)*(n+1)+max_count`.
- Task Scheduler answer is never less than total tasks.

## 10. Interview Tips

- For Candy, explain why one pass is not enough.
- For Task Scheduler, derive the frame formula on whiteboard.
- Mention both problems are greedy but with different greedy proofs.
- Time budget: Candy 7 min, Task Scheduler 5 min.
