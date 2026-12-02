# 75. IPO

## 1. Problem (simple words)

You start with some money called capital `w`. You can do at most `k` projects. Each project has:
- `capital[i]`: minimum money you must have before starting it.
- `profits[i]`: money you earn after finishing it.

You can do each project only once. When you finish a project, its profit is added to your capital. You want the maximum capital you can have after doing at most `k` projects.

**Real-life example:** Imagine you have some cash to invest in small businesses. Some businesses need more starting cash. Every time you finish one, you earn profit and can afford bigger businesses next.

**What we need to return:** The maximum possible capital after at most `k` projects.

**Input/constraints in plain words:**
- `k` = maximum number of projects you can choose.
- `w` = starting capital.
- `profits` and `capital` arrays have the same length `n`.
- You cannot start a project if your current capital is less than its required capital.

## 2. Sample Input / Output

Example 1
```
Input: k=2, w=0, profits=[1,2,3], capital=[0,1,1]
Output: 4
```
Explanation: Start with 0. Do project 0 (needs 0, gives 1) -> capital becomes 1. Then do project 2 (needs 1, gives 3) -> capital becomes 4.

Example 2
```
Input: k=3, w=0, profits=[1,2,3], capital=[0,1,2]
Output: 6
```

## 3. Brute Force Idea

Try every possible order of picking up to `k` projects and check which order is allowed. There are too many possible orders, so this becomes extremely slow.
The key observation is simple: at any moment, among projects you can afford right now, picking the one with highest profit is best.

## 4. Optimal Approach (step by step)

### The simple idea
Sort projects by required capital (smallest first). Keep a max-heap (a structure that quickly gives the biggest profit) for all projects you can currently afford. Repeat `k` times: unlock affordable projects, pick the most profitable one.

### Real-life analogy
Think of a game where new shops unlock when you have enough coins. Every time you can buy, you pick the shop that gives the most coins back, so you unlock even more shops.

### Step-by-step procedure
1. **Pair and sort projects by required capital.** Put `(capital needed, profit)` together and sort by capital needed, smallest first.
2. **Make a max-profit heap.** This heap will hold profits of projects we can afford right now.
3. **Repeat up to `k` times:**
   - Move all projects whose required capital is `<= w` into the max-profit heap. These are now unlocked.
   - If the heap is empty, stop. You cannot afford any more projects.
   - Take the project with the biggest profit from the heap and add it to `w`.
4. **Return `w`.** This is the maximum capital.

### Small example: see data change

Example: `k=2, w=0, profits=[1,2,3], capital=[0,1,1]`
Projects sorted by capital: `(0,1), (1,2), (1,3)`

| Round | Current `w` | Unlocked into heap | Heap (profits available) | Picked profit | `w` after pick |
|---:|---:|---|---|---:|---:|
| Start | 0 | (0,1) | [1] | - | 0 |
| 1 | 0 | already unlocked | [1] | 1 | 1 |
| 2 | 1 | (1,2), (1,3) | [3,2] | 3 | 4 |

Answer is `4`. We picked profits 1 and 3.

### Pseudo-code

```text
make list of (needCapital, profit)
sort by needCapital ascending

maxHeap = empty
i = 0
for round in 1..k:
    while i < n and projects[i].needCapital <= w:
        maxHeap.push(projects[i].profit)
        i = i + 1
    if maxHeap is empty: break
    w = w + maxHeap.popMax()

return w
```

### Why this is easy to remember
- **Sort by entry cost, pick by reward.** Capital is the door, profit is the prize.
- **Unlock as you grow.** More capital means more projects become affordable.
- **Always take best affordable profit.** Greedy (take best now) works here because capital never goes down.
- **Heap does the "best now" job.** Max-heap gives highest profit quickly.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int findMaximizedCapital(int k, int w, vector<int>& profits, vector<int>& capital) {
        int n = profits.size();
        vector<pair<int,int>> projects(n);
        for (int i = 0; i < n; ++i) projects[i] = {capital[i], profits[i]};
        sort(projects.begin(), projects.end());

        priority_queue<int> maxProfit; // max-heap
        int i = 0;
        for (int round = 0; round < k; ++round) {
            while (i < n && projects[i].first <= w) {
                maxProfit.push(projects[i].second);
                ++i;
            }
            if (maxProfit.empty()) break;
            w += maxProfit.top();
            maxProfit.pop();
        }
        return w;
    }
};

int main() {
    Solution sol;
    vector<int> p1 = {1,2,3}, c1 = {0,1,1};
    cout << sol.findMaximizedCapital(2, 0, p1, c1) << "\n"; // 4

    vector<int> p2 = {1,2,3}, c2 = {0,1,2};
    cout << sol.findMaximizedCapital(3, 0, p2, c2) << "\n"; // 6

    vector<int> p3 = {5,1}, c3 = {3,1};
    cout << sol.findMaximizedCapital(1, 2, p3, c3) << "\n"; // 3
    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---|---:|---|
| Time | $O(n\log n + k\log n)$ | Sorting takes $n\log n$. Each project is pushed/popped at most once, and we do up to $k$ picks. |
| Space | $O(n)$ | We store project pairs and the heap. |

## 7. Edge Cases & Common Mistakes
- **No affordable project.** If heap is empty, return current `w`.
- **`k` is 0.** You cannot do any project; return `w`.
- **Picking by ratio is wrong here.** Profit/capital ratio does not work because capital is a hard requirement.
- **Capital never decreases.** Once a project is unlocked, it stays unlocked. That is why the pointer `i` never goes back.

## 8. Pattern Family / Variations
- Minimum Number of Refueling Stops (unlock stations, pick best fuel)
- Course Schedule III (greedy with heap)
- Meeting Rooms II
- Maximum Profit in Job Scheduling (DP + binary search)
- Farthest building you can reach

## 9. Quick Revision Notes
- Sort projects by required capital.
- Max-heap stores profits of affordable projects.
- Each round: unlock, pick max profit, add to capital.
- Stop early if heap is empty.

## 10. Interview Tips
- Say the greedy choice clearly: "among affordable projects, pick maximum profit."
- Explain why this is safe: capital never decreases.
- Mention the two data structures: sorted list for unlocking, max-heap for choosing.
- Handle the case where you cannot afford anything.
