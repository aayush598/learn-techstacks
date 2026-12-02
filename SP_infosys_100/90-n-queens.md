# 90. N-Queens

**Difficulty:** Hard | **Pattern:** Backtracking with Sets | **One-line idea:** Place one queen per row and mark the columns and both diagonals that become blocked.

## 1. Problem (simple words)

Place `n` queens on an `n x n` chessboard so that no two queens attack each other. A queen attacks along its row, column, and both diagonals. Return every distinct board arrangement.

- Input: one integer `n`.
- Output: a list of boards. Each board is a list of strings; `Q` means queen and `.` means empty.
- Constraint: `n` up to 9 or 10 for listing all boards. Counting answers works for slightly larger `n`.

Because exactly one queen is placed per row, we only decide the column for each row from 0 to `n - 1`.

## 2. Sample Input / Output

Example 1
```
Input:  n = 4
Output: [".Q..","...Q","Q...","..Q."], ["..Q.","Q...","...Q",".Q.."]
Explanation: These are the only two ways to place 4 non-attacking queens.
```

Example 2
```
Input:  n = 1
Output: ["Q"]
Explanation: A single queen on a single square is valid.
```

Example 3
```
Input:  n = 3
Output: []
Explanation: Three queens cannot be placed without a shared diagonal or column.
```

Example 4
```
Input:  n = 5 (count only)
Output: 10
Explanation: There are 10 valid arrangements for a 5x5 board.
```

## 3. Brute Force Idea

Try every one of the `n` squares in every row and check all previously placed queens each time. That is roughly O(n^(2n)) possibilities with an O(n) check. Most branches are impossible early, so we need pruning.

## 4. Optimal Approach (step by step)

Pattern: **backtracking with conflict sets**.

- Place queens row by row. By construction, no two queens share a row.
- Keep three sets:
  - `columns`: used column numbers.
  - `diag1`: values of `row - column`. Equal values mean the same down-right diagonal.
  - `diag2`: values of `row + column`. Equal values mean the same down-left diagonal.
- For the current row `row`, try each column `col` from 0 to `n - 1`.
- Skip the column if `col` is in `columns` or `row - col` in `diag1` or `row + col` in `diag2`.
- Otherwise place `Q`, add the three keys, and recurse to `row + 1`.
- When `row == n`, copy the board into the answer list.
- Remove the keys and clear the square before trying the next column.

Why diagonals work: every square on one down-right diagonal has the same `row - column`, and every square on one down-left diagonal has the same `row + column`.

Dry run idea for `n = 4`:

| Row | Try | Result |
|-----|-----|--------|
| 0 | col 0 | row 1 then fails for all columns, so backtrack |
| 0 | col 1 | succeeds with columns 1, 3, 0, 2 |
| 0 | col 2 | succeeds with columns 2, 0, 3, 1 |
| 0 | col 3 | fails and backtracks |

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

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n!) roughly | One queen per row; pruning cuts most branches. |
| Space | O(n) plus output | Recursion depth and arrays are O(n); output holds all solutions. |

## 7. Edge Cases & Common Mistakes

- `n = 0`: return an empty list of boards.
- `n = 2` and `n = 3`: no solutions; this is normal.
- Copy the board into the answer at the solution point; storing a mutable reference gives wrong results.
- Remove all three marks after recursion, or later branches see fake conflicts.
- Diagonal keys can be negative; offset by `n-1` for array indexing.
- For counting only, use an integer counter instead of building boards to save memory.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **N-Queens II** - return only the number of solutions - same backtracking with a counter instead of board copies.
- **N-Queens on a toroidal board** - diagonals wrap around the edges - add extra checks for `(row - col) % n` and `(row + col) % n`.
- **Place k queens on an n x n board** - fewer queens than rows - backtrack over all squares with a remaining count.
- **N-Queens with forbidden squares** - some cells cannot hold a queen - skip blocked cells in the column loop.
- **Sudoku Solver** - fill every empty cell with a valid digit - same undo-after-recursion template with row, column, and box sets.
- **Reverse the problem: recover n from a given board** - constraint changed from construct to validate - check one queen per row and no shared column or diagonal.
- **Count distinct boards up to rotation** - mirror and rotate solutions are considered equal - generate all then keep a canonical form in a set.
- **Permutation generation with pruning** - choose one column per row from a remaining list - the same recursion template without diagonal keys.
- **Knight's Tour** - visit every square once - backtracking with a visited set and eight moves.

## 9. Quick Revision Notes

- One queen per row, so recursion depth equals `n`.
- Blocked sets: `col`, `row - col`, `row + col`.
- Place, mark, recurse, unmark.
- Base case `row == n` stores the answer.
- Time is factorial, so do not attempt large `n` for full output.

## 10. Interview Tips

- Explain the diagonal formulas with a 3x3 sketch before coding.
- Say that the row is fixed by the recursion, so only column and diagonals need sets.
- Mention the undo step explicitly; forgetting it is the most common bug.
- Offer N-Queens II as the natural follow-up and show how to swap in a counter.
