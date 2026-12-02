# 39. Dungeon Game

**Difficulty:** Hard | **Pattern:** DP from the end (suffix DP) | **One-line idea:** Work backwards from the princess to find the minimum health needed at each cell.

## 1. Problem (simple words)

A knight is in a dungeon grid. Each cell has a number:
- negative means damage (health goes down),
- positive means magic orb (health goes up),
- zero means no change.

The knight starts at top-left and must reach bottom-right, moving only right or down. Health must always be at least `1`. Find the minimum starting health.

**Real-life example:** Think of a hiking trip where some stops make you tired and some give you water/food. You must never collapse (health below 1). You plan from the destination backward to know how much energy to start with.

**What we need to return:** Minimum initial health needed.

**Input/constraints in plain words:**
- `m x n` grid of integers.
- Moves only right or down.
- Health must stay >= 1 at every cell, including start and end.
- Grid can be up to 200x200.

## 2. Sample Input / Output

Example 1
```
Input: dungeon = [[-2,-3,3],[-5,-10,1],[10,30,-5]]
Output: 7
Explanation: Starting with 7 health lets the knight survive to the princess.
```

Example 2
```
Input: dungeon = [[0]]
Output: 1
Explanation: No damage, but health must always be at least 1.
```

Example 3
```
Input: dungeon = [[100]]
Output: 1
Explanation: A big heal still needs only 1 starting health.
```

## 3. Brute Force Idea

Try every path from start to end and simulate health. For each path, find the smallest starting health that keeps health >= 1 all the time. There are many paths, so this is too slow.

## 4. Optimal Approach (step by step)

### The simple idea

Go backwards from the bottom-right cell. For each cell, ask: "What is the minimum health I need when I enter this cell so I can still survive to the end?" This is easier backward because the future (right/down) is already known.

### Real-life analogy

When planning a hard trip, you can start from the finish: "To reach the finish safely, how much water should I have at the last camp? The camp before that?" Going backward gives clear answers.

### Step-by-step procedure

1. **Create a DP table with extra border.** `dp[i][j]` = minimum health needed when entering cell `(i,j)`.
   - Fill with a very large number (INF, meaning impossible for now).
2. **Set base near the end.** Set `dp[m][n-1] = 1` and `dp[m-1][n] = 1`.
   - Why: after the princess cell, you need at least 1 health.
3. **Fill from bottom-right to top-left.**
   - `need = min(dp[i+1][j], dp[i][j+1]) - dungeon[i][j]`
   - `dp[i][j] = max(1, need)`
4. **Why `max(1, need)`?** Health can never drop below 1, even if cell gives a big heal.
5. **Return `dp[0][0]`.** This is the minimum starting health.

### Small example: see data change

Example 1, bottom-right area:

| Cell (i,j) | dungeon value | min(next down/right need) | need = minNext - value | dp[i][j]=max(1,need) | What happened |
|------------|---------------|---------------------------|------------------------|----------------------|---------------|
| (2,2) | -5 | 1 | 1 - (-5)=6 | 6 | Need 6 before -5 damage. |
| (2,1) | 30 | 6 | 6 - 30 = -24 | 1 | Big heal, but health must stay >=1. |
| (1,2) | 1 | 6 | 6 - 1 = 5 | 5 | Small heal reduces need. |
| (2,0) | 10 | 1 | 1 - 10 = -9 | 1 | Can come up through heal. |
| (1,1) | -10 | min(1,5)=1 | 1 - (-10)=11 | 11 | Heavy damage, need 11. |
| (0,2) | 3 | 5 | 5 - 3 = 2 | 2 | Heal helps. |
| (1,0) | -5 | min(11,1)=1 | 1 - (-5)=6 | 6 | Need 6 before damage. |
| (0,1) | -3 | min(11,2)=2 | 2 - (-3)=5 | 5 | Need 5. |
| (0,0) | -2 | min(6,5)=5 | 5 - (-2)=7 | 7 | Start needs 7. |

Answer is `7`.

### Pseudo-code

```text
dp table of size (m+1)x(n+1) filled with INF
dp[m][n-1] = 1
dp[m-1][n] = 1

for i from m-1 down to 0:
    for j from n-1 down to 0:
        need = min(dp[i+1][j], dp[i][j+1]) - dungeon[i][j]
        dp[i][j] = max(1, need)

return dp[0][0]
```

### Why this is easy to remember

- **Go backward from the end.**
- **Need at least 1 health always.**
- **Pick the easier next step:** min of right and down.
- **Formula:** `max(1, min(next) - cell)`.
- **Answer at `dp[0][0]`.**

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int calculateMinimumHP(const vector<vector<int>>& dungeon) {
    int m = (int)dungeon.size(), n = (int)dungeon[0].size();
    const int INF = 1e9;

    vector<vector<int>> dp(m + 1, vector<int>(n + 1, INF));
    dp[m][n - 1] = 1;
    dp[m - 1][n] = 1;

    for (int i = m - 1; i >= 0; --i) {
        for (int j = n - 1; j >= 0; --j) {
            int need = min(dp[i + 1][j], dp[i][j + 1]) - dungeon[i][j];
            dp[i][j] = max(1, need);
        }
    }

    return dp[0][0];
}

int main() {
    cout << calculateMinimumHP({{-2,-3,3},{-5,-10,1},{10,30,-5}}) << "\n";
    cout << calculateMinimumHP({{0}}) << "\n";
    cout << calculateMinimumHP({{100}}) << "\n";
    return 0;
}
```

Output:
```
7
1
1
```

## 6. Complexity

| Time | Space | Reason in plain words |
|------|-------|------------------------|
| O(m * n) | O(m * n) | Each cell is computed once. A table stores needed health for cells. |

## 7. Edge Cases & Common Mistakes

- Single cell: answer is `max(1, 1 - value)`.
- Big positive cell still needs starting health at least 1.
- Do not do forward DP; you do not know future damage.
- Do not let `dp` go below 1.
- Set sentinel border to INF so min picks a real neighbor.
- Base cells after princess should be 1.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Minimum Path Sum** - minimize total cost, no health floor - forward 2D DP.
- **Cherry Pickup** - maximize collection with two walkers - forward DP.
- **Dungeon Game on a rectangle** - same code, `m` and `n` may differ.
- **Grid with obstacles** - treat blocked cells as impossible with `INF`.
- **Minimum initial energy for a robot** - same suffix DP with an energy floor.
- **Maximum minimum path** - binary search the answer and check with BFS/DFS.
- **Triangle minimum path** - 1D bottom-up DP.
- **Dungeon with 4-direction moves** - no simple grid DP; use Dijkstra on states.
- **Print a valid path** - store the chosen neighbor during the reverse DP.
- **Reverse health cap** - also cap maximum health if problem adds that rule.

## 9. Quick Revision Notes

- Work from the end, not the start.
- `dp[i][j] = max(1, min(down, right) - grid[i][j])`.
- End sentinel is 1.
- Health floor 1 is mandatory.
- Answer is `dp[0][0]`.

## 10. Interview Tips

- Explain why forward DP fails: future damage is unknown.
- Say clearly what `dp[i][j]` means before writing code.
- Point out the `max(1, ...)` guard; it is a common bug.
- Test a single positive cell and a single negative cell.
