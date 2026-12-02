# 79. Candy / Task Scheduler (Greedy)

## 1. Problem (simple words)

This file covers **two** greedy (pick the best choice at each step) problems.

### A. Candy
Children stand in a line. Each child has a rating number.
Rules:
- Every child must get at least 1 candy.
- If a child has a higher rating than a neighbor next to them, that child must get more candies than that neighbor.

We want the minimum total candies.

**Real-life example:** Imagine giving stars to kids in a row based on test scores. Anyone who scored more than the kid next to them should get more stars, but you want to use as few stars as possible.

**What we need to return:** The minimum total number of candies.

**Input/constraints in plain words:**
- `ratings` is an array of numbers.
- Compare only left and right neighbors.

### B. Task Scheduler
You have CPU tasks shown as letters like A, B, C. The same task must have at least `n` cooldown intervals between two runs of that same task. In each interval, you can do one task or stay idle.

We want the least total intervals to finish all tasks.

**Real-life example:** Think of a machine that overheats. After running task A, it must rest or do other tasks for `n` steps before running A again.

**What we need to return:** The minimum number of intervals needed.

**Input/constraints in plain words:**
- `tasks` is a list of task letters.
- `n` is the cooldown gap required between same tasks.
- You can reorder tasks.

## 2. Sample Input / Output

Example 1 (Candy)
```
Input:  ratings = [1,0,2]
Output: 5
```
Explanation: Candies [2,1,2]. Total 5.

Example 2 (Candy)
```
Input:  ratings = [1,2,2]
Output: 4
```
Explanation: Candies [1,2,1].

Example 3 (Task Scheduler)
```
Input:  tasks = ["A","A","A","B","B","B"], n = 2
Output: 8
```
Explanation: A B idle A B idle A B.

Example 4 (Task Scheduler)
```
Input:  tasks = ["A","A","A","B","B","B"], n = 0
Output: 6
```

## 3. Brute Force Idea

**Candy:** Try every possible candy assignment that follows rules and pick the one with smallest sum. There are too many assignments.
**Task Scheduler:** Try every possible task order and simulate cooldown. Also too many possibilities.

Both problems have a clear greedy pattern: make a good local decision that leads to the right total answer.

## 4. Optimal Approach (step by step)

### The simple idea
**Candy:** Check neighbors from left to right, then from right to left. Each pass fixes one side. Take the bigger requirement so both sides are satisfied.
**Task Scheduler:** The most frequent task creates the main "skeleton". Place it with cooldown gaps, then fill gaps with other tasks. If gaps are filled, answer is just total tasks.

### Real-life analogy
**Candy:** Like adjusting seat cushions in a row - first make sure everyone is higher than left neighbor when needed, then check right neighbor and raise only where needed.
**Task Scheduler:** Like scheduling the most tiring exercise first with required rest gaps, then filling rest gaps with other exercises.

### Step-by-step procedure

#### A. Candy - Two Pass
1. **Give everyone 1 candy.** This satisfies the "at least 1" rule.
2. **Left to right pass:** If `ratings[i] > ratings[i-1]`, give child `i` one more candy than child `i-1`. This fixes right-neighbor-bigger cases.
3. **Right to left pass:** If `ratings[i] > ratings[i+1]`, child `i` needs at least `candies[i+1] + 1`. Use `max(current, candies[i+1] + 1)` so left pass result is not broken.
4. **Sum all candies.**

#### B. Task Scheduler - Frequency formula
1. **Count how many times each task appears.**
2. **Find `maxFreq`:** the highest count among all tasks.
3. **Find `maxCount`:** how many different tasks have this `maxFreq`.
4. **Build frame formula:** `(maxFreq - 1) * (n + 1) + maxCount`. This creates `maxFreq - 1` blocks of size `n+1`, and the last block holds all max-frequency tasks.
5. **Take max with total tasks:** `max(tasks.size(), formula)`. If there are enough different tasks, no idle time is needed.

### Small example: see data change

#### Candy example: `ratings = [1,0,2]`

| Step | Index | Ratings compare | Candies before | Candies after | What happened |
|---:|---:|---|---|---|---|
| Init | all | - | [1,1,1] | [1,1,1] | Everyone gets 1. |
| Left pass | 1 | 0 > 1? No | [1,1,1] | [1,1,1] | No change. |
| Left pass | 2 | 2 > 0? Yes | [1,1,1] | [1,1,2] | Child 2 gets more than child 1. |
| Right pass | 1 | 0 > 2? No | [1,1,2] | [1,1,2] | No change. |
| Right pass | 0 | 1 > 0? Yes | [1,1,2] | [2,1,2] | Child 0 gets more than child 1. |

Total = `2 + 1 + 2 = 5`.

#### Task Scheduler example: `tasks = [A,A,A,B,B,B], n = 2`

| Step | Value | Result | What happened |
|---:|---|---|---|
| Count freq | A=3, B=3 | maxFreq=3 | A and B appear most. |
| maxCount | 2 tasks have freq 3 | maxCount=2 | Both A and B are max-frequency. |
| Frame formula | (3-1)*(2+1)+2 = 8 | 8 slots | Pattern: `A B _ A B _ A B` |
| Final answer | max(6, 8) | 8 | 2 idle slots needed. |

### Pseudo-code

```text
# Candy
candies = array of 1s, length n
for i from 1 to n-1:
    if ratings[i] > ratings[i-1]:
        candies[i] = candies[i-1] + 1
for i from n-2 down to 0:
    if ratings[i] > ratings[i+1]:
        candies[i] = max(candies[i], candies[i+1] + 1)
return sum(candies)

# Task Scheduler
count frequency of each task
maxFreq = highest frequency
maxCount = number of tasks with maxFreq
formula = (maxFreq - 1) * (n + 1) + maxCount
return max(totalTasks, formula)
```

### Why this is easy to remember
- **Candy needs two directions.** Left neighbor rule and right neighbor rule are checked separately.
- **Right pass uses max.** Do not destroy what left pass already fixed.
- **Task Scheduler: most frequent task makes gaps.** It decides the frame.
- **Formula vs total tasks.** Answer is at least total tasks, maybe more if idle gaps remain.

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

| Problem | Time | Space | Simple reason |
|---------|------|-------|--------|
| Candy | $O(n)$ | $O(n)$ | Two passes over array; candies array stores result. |
| Task Scheduler | $O(t)$ | $O(1)$ | Count tasks once; frequency array has fixed 26 letters. |

## 7. Edge Cases & Common Mistakes
- **Candy: equal ratings.** Equal neighbors do not need more candies.
- **Candy: forgetting `max` in right pass.** This can break the left-side condition.
- **Candy: single child.** Answer is 1.
- **Task Scheduler: `n == 0`.** No cooldown, answer is total tasks.
- **Task Scheduler: enough variety.** When other tasks fill all gaps, answer is total tasks, not formula.
- **Task Scheduler: multiple max-frequency tasks.** Count all of them in `maxCount`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Gas Station** - circular greedy feasibility - track total and current tank.
- **Jump Game II** - minimum jumps - greedy by farthest reach per level.
- **Task Scheduler with different cooldowns** - each task type has own cooldown - heap + time simulation.
- **Reorganize String** - no same adjacent chars - greedy by max frequency / heap.
- **Rearrange String k Distance Apart** - like task scheduler for strings - max heap + cooldown queue.
- **Least Interval with task order given** - cannot reorder - simple simulation.
- **Minimum Number of Refueling Stops** - greedy with max heap - pick best past station.
- **Candy with k neighbors** - more local constraints - usually hard; may need graph/greedy approximation depending on variant.

## 9. Quick Revision Notes
- Candy: left pass, right pass, right pass uses `max`.
- Candy: equal rating means no extra candy needed.
- Task Scheduler: `(maxFreq - 1) * (n + 1) + maxCount`.
- Task Scheduler: final answer is `max(totalTasks, formula)`.

## 10. Interview Tips
- For Candy, explain why one pass is not enough with a small example.
- For Task Scheduler, draw the frame/skeleton to derive the formula.
- Be clear that both are greedy but use different ideas.
- Mention edge cases: `n==0`, equal ratings, multiple max-frequency tasks.
