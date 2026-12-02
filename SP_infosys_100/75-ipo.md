# 75. IPO

**Difficulty:** Hard | **Pattern:** Greedy + max-heap | **One-line idea:** Sort projects by capital, unlock affordable ones, and always pick the most profitable.

## 1. Problem (simple words)

You have initial capital `w` and can do at most `k` projects. Project `i` needs `capital[i]` and gives `profits[i]`. Each project once, profit adds to capital. Return maximum capital after at most `k` projects.

## 2. Sample Input / Output

Example 1
```
Input: k=2, w=0, profits=[1,2,3], capital=[0,1,1]
Output: 4
```

## 3. Brute Force Idea

Try every sequence of up to k projects (permutations) - factorial, too slow.

## 4. Optimal Approach (step by step)

Pattern: **greedy + min-capital sort + max-profit heap**.

- Sort projects by required capital ascending.
- For up to k rounds: unlock all projects with `cap <= w` into max-profit heap; if empty break; `w += popped max profit`.

Why optimal: among affordable, max profit gives most future capital; capital never decreases.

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

| Measure | Value | Reason |
|---|---:|---|
| Time | $O(n\log n + k\log n)$ | Sort + heap ops. |
| Space | $O(n)$ | Projects list and heap. |

## 7. Edge Cases & Common Mistakes
- No affordable project: return w.
- `k==0` returns w.
- Do not pick by profit/capital ratio; capital is hard constraint.
- Capital never decreases, so unlocking is monotonic.

## 8. Pattern Family / Variations
- Minimum Number of Refueling Stops (unlock stations, pick best fuel)
- Course Schedule III (greedy with heap)
- Meeting Rooms II
- Maximum Profit in Job Scheduling (DP + binary search)
- Farthest building you can reach

## 9. Quick Revision Notes
- Sort by capital, max-heap by profit.
- Unlock affordable, pick max profit, repeat k times.
- Time $O(n\log n + k\log n)$.

## 10. Interview Tips
- State greedy choice clearly: max profit among affordable.
- Explain monotonic unlocking.
- Mention empty-heap early break.
