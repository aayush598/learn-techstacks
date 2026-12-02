# 90. N-Queens

**Difficulty:** Hard | **Pattern:** Backtracking with Sets | **One-line idea:** Place one queen per row, and block columns and diagonals that are already attacked.

## 1. Problem (simple words)

We need to place `n` queens on an `n x n` chessboard so that no two queens attack each other. A queen can attack in the same row, same column, and both diagonals.

**Real-life example:** Imagine placing security cameras in rows so no two cameras can "see" each other along straight or diagonal lines. Each row gets one camera, but you must pick safe spots.

**What we need to return:** All valid boards. Each board shows `Q` for queen and `.` for empty cell.

**Input/constraints in plain words:**
- Input is one integer `n`.
- Board is `n x n`.
- Return every possible valid arrangement.
- `n` is usually small (like up to 9), but we still need smart search.

## 2. Sample Input / Output

Example 1
```
Input:  n = 4
Output: [
 [".Q..","...Q","Q...","..Q."],
 ["..Q.","Q...","...Q",".Q.."]
]
Explanation: There are 2 different ways to place 4 queens safely.
```

Example 2
```
Input:  n = 1
Output: [["Q"]]
Explanation: A single queen on a 1x1 board is safe.
```

## 3. Brute Force Idea

Try putting queens in all possible positions and check if the board is safe. That creates too many useless boards. A better brute force is to try every column in every row, but still check attacks repeatedly. Backtracking is better because we stop early when a choice is already unsafe.

## 4. Optimal Approach (step by step)

### The simple idea
Place queens row by row. For the current row, try each column. If that column or diagonal is attacked, skip it. If safe, place queen and move to next row. If we reach row `n`, we found a solution. When coming back, remove the queen (backtrack).

### Real-life analogy
Think of seating people in theater rows with a rule: no one can sit in the same column line or diagonal sight line. You fill row 1, then row 2, etc. If row 3 has no safe seat, you go back and move the person in row 2.

### Step-by-step procedure
1. **Make an empty board.** Fill `n x n` with `.`.
2. **Track used attacks.** Keep sets/arrays for used columns, used `row-col` diagonals, and used `row+col` diagonals.
3. **Go row by row.** In row `r`, try column `c` from 0 to n-1.
4. **Check safety in O(1).** Safe if column and both diagonals are not used.
5. **Place queen.** Set board cell to `Q`, mark column and diagonals used, recurse to `r+1`.
6. **Backtrack.** Remove queen, unmark column and diagonals, try next column.
7. **Save solution.** When `r == n`, all rows are filled safely.

### Small example: see data change

Example: `n = 4`, first few steps

| Step | Row | Col tried | Safe? | Board change | What happened |
|------|-----|-----------|-------|--------------|---------------|
| 1 | 0 | 0 | Yes | Q at (0,0) | Place first queen |
| 2 | 1 | 0,1 | No,No | - | Attacked by column/diagonal |
| 3 | 1 | 2 | Yes | Q at (1,2) | Place second queen |
| 4 | 2 | all | No | - | Dead end, backtrack |
| 5 | 1 | 2 removed | - | back to (0,0) | Try other choices |
| 6 | 0 | 1 | Yes | Q at (0,1) | Leads to full solution |

One final solution is `[".Q..","...Q","Q...","..Q."]`.

### Pseudo-code

```text
function solveNQueens(n):
    board = n x n filled with '.'
    cols, diag1, diag2 = empty sets
    answers = []

    function backtrack(row):
        if row == n:
            save copy of board
            return

        for col from 0 to n-1:
            if col used or (row-col) used or (row+col) used:
                continue
            place Q at (row,col)
            mark col, row-col, row+col
            backtrack(row+1)
            remove Q from (row,col)
            unmark col, row-col, row+col

    backtrack(0)
    return answers
```

### Why this is easy to remember

- **One row, one queen.** Row is fixed by recursion level.
- **Try columns, skip attacks.** Only safe choices go forward.
- **Mark, go deeper, unmark.** That is backtracking.
- **Diagonals use formulas:** `row-col` and `row+col`.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    vector<vector<string>> answers;
    vector<string> board;
    vector<bool> cols, diag1, diag2;
    int n = 0;

    void backtrack(int row) {
        if (row == n) {
            answers.push_back(board);
            return;
        }
        for (int col = 0; col < n; ++col) {
            int d1 = row - col + n - 1;
            int d2 = row + col;
            if (cols[col] || diag1[d1] || diag2[d2]) continue;

            board[row][col] = 'Q';
            cols[col] = diag1[d1] = diag2[d2] = true;

            backtrack(row + 1);

            board[row][col] = '.';
            cols[col] = diag1[d1] = diag2[d2] = false;
        }
    }

public:
    vector<vector<string>> solveNQueens(int n_) {
        n = n_;
        answers.clear();
        board.assign(n, string(n, '.'));
        cols.assign(n, false);
        diag1.assign(2 * n - 1, false);
        diag2.assign(2 * n - 1, false);
        if (n <= 0) return answers;
        backtrack(0);
        return answers;
    }
};

int main() {
    Solution sol;
    auto boards = sol.solveNQueens(4);
    for (const auto& b : boards) {
        for (const string& row : b) cout << row << " ";
        cout << "\n";
    }
    cout << sol.solveNQueens(5).size() << "\n"; // 10
    return 0;
}
```

## 6. Complexity

| Measure | Value | Plain-language reason |
|---------|-------|-----------------------|
| Time | O(n!) in typical backtracking sense | We place one queen per row and prune many unsafe choices early. |
| Space | O(n^2) for boards + O(n) recursion | We store board and solution boards; recursion goes at most `n` rows deep. |

## 7. Edge Cases & Common Mistakes

- **`n = 0`:** return empty list (or based on problem statement).
- **`n = 2` or `n = 3`:** no solution exists.
- **Forgetting to unmark:** after backtracking, remove column/diagonal marks.
- **Diagonal formula bug:** `row-col` can be negative; add `n-1` for array index.
- **Saving board reference:** push a copy of board when solution found.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **N-Queens II** - count solutions only - same backtracking, increment counter.
- **Sudoku Solver** - fill board with constraints - backtracking with row/col/box checks.
- **Permutations** - place unique items - backtracking with used array.
- **Combination Sum** - choose numbers to reach target - backtracking with sum pruning.
- **Word Search** - place path on grid - backtracking with visited mark.
- **Rat in a Maze** - find path - backtracking/DFS with visited.
- **Knight's Tour** - place knight moves - backtracking with move order heuristics.
- **M-Coloring Problem** - assign colors with constraints - backtracking + constraint check.
- **Restore IP Addresses** - split string into valid parts - backtracking with pruning.

## 9. Quick Revision Notes

- Place one queen per row.
- Check column, `row-col`, and `row+col`.
- Use backtrack: choose, explore, undo.
- Save board when row == n.

## 10. Interview Tips

- Explain why one queen per row reduces search.
- Draw the two diagonal formulas on a small grid.
- Mention pruning: we skip unsafe cells immediately.
- Start with n=4; it's the classic example.
