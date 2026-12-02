# 91. Sudoku Solver

## 1. Problem (simple words)

You have a 9x9 Sudoku board. Some cells already have numbers from 1 to 9. Empty cells are written as `'.'`. Your job is to fill every empty cell so the board follows Sudoku rules.

- **Real-life example:** Think of arranging 9 different colored stickers in a 9x9 grid. In every row, every column, and every 3x3 box, you must not repeat any color.
- **What we need to return:** The solved board (filled in place).
- **Input/constraints in plain words:**
  - The board is always 9 rows and 9 columns.
  - Each cell is a digit `'1'` to `'9'`, or `'.'` for empty.
  - The given puzzle is expected to have a solution.

## 2. Sample Input / Output

Example 1
```
Input:
[["5","3",".",".","7",".",".",".","."],
 ["6",".",".","1","9","5",".",".","."],
 [".","9","8",".",".",".",".","6","."],
 ["8",".",".",".","6",".",".",".","3"],
 ["4",".",".","8",".","3",".",".","1"],
 ["7",".",".",".","2",".",".",".","6"],
 [".","6",".",".",".",".","2","8","."],
 [".",".",".","4","1","9",".",".","5"],
 [".",".",".",".","8",".",".","7","9"]]

Output:
["534678912",
 "672195348",
 "198342567",
 "859761423",
 "426853791",
 "713924856",
 "961537284",
 "287419635",
 "345286179"]
Explanation: Every row, column, and 3x3 box contains digits 1 to 9 exactly once.
```

Example 2
```
Input: a board with only the last cell empty
Output: the same board with the last cell changed to '9'.
Explanation: That row, column, and box allow only 9.
```

## 3. Brute Force Idea

Try every digit from 1 to 9 in every empty cell, then check the whole board. There are too many choices (up to 9 choices for many empty cells), so this is extremely slow. It wastes time because many choices break the rules immediately.

## 4. Optimal Approach (step by step)

### The simple idea

We fill empty cells one by one. Before placing a digit, we check if it is allowed in that row, column, and 3x3 box. If a choice leads to a dead end, we erase it and try another digit. This "try, and undo if wrong" method is called backtracking (trying choices and stepping back when stuck).

### Real-life analogy

Imagine solving a paper Sudoku with pencil. You write a number in an empty box. If later you see it causes a conflict, you erase it and try a different number. You keep going until the whole puzzle is correct.

### Step-by-step procedure

1. **Make three checklists.** For each row, column, and 3x3 box, keep a checklist of which digits are already used. This lets us quickly check if a digit is allowed.
2. **Find all empty cells.** Scan the board once and save the positions of cells with `'.'`.
3. **Pick the next empty cell.** We can pick the empty cell that has the fewest allowed digits first. This finds mistakes early and saves time.
4. **Try allowed digits.** For the chosen cell, try digits 1 to 9. Only try a digit if it is not in the same row, column, or box checklist.
5. **Place and move forward.** Put the digit on the board, mark it in the three checklists, and solve the next empty cell.
6. **Undo if stuck.** If no digit works, put `'.'` back and remove the digit from the three checklists. Then return to the previous cell and try another digit.
7. **Done when no empty cells remain.** If we filled all empty cells, the board is solved.

### Small example: see data change

Small example for one empty cell at row 0, column 2. Row 0 already has 5,3,7. Column 2 already has 8. Its 3x3 box already has 5,3,6,9,8.

| Step | Current cell | Digit tried | Row/Col/Box allows? | What happened |
|------|--------------|-------------|---------------------|---------------|
| 1 | (0,2) | 1 | Yes | Place '1', move to next empty cell |
| 2 | later cell | - | No digit works | Dead end, come back to (0,2) |
| 3 | (0,2) | 1 | - | Erase '1', remove from checklists |
| 4 | (0,2) | 2 | Yes | Try '2' and continue |
| ... | ... | ... | ... | Keep trying until whole board is valid |

The real solver does this for every empty cell until all are filled correctly.

### Pseudo-code

```text
make used-digit checklists for rows, columns, and boxes
collect all empty cells

function solve(empty_index):
    if no empty cells left:
        return true

    pick the empty cell with fewest allowed digits
    for digit from 1 to 9:
        if digit is allowed in row, column, and box:
            place digit on board
            mark digit in checklists
            if solve(next empty cell):
                return true
            erase digit from board
            unmark digit from checklists

    return false
```

### Why this is easy to remember

- **Three checks:** row, column, box. A digit must pass all three.
- **Pencil method:** place a digit, move forward, erase if wrong.
- **Fewest choices first:** solve the hardest empty cell early.
- **Always undo:** every wrong guess must be cleaned up.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    array<array<bool, 10>, 9> rows{}, cols{}, boxes{};
    vector<pair<int, int>> empties;

    static int boxIndex(int r, int c) { return (r / 3) * 3 + (c / 3); }

    bool backtrack(vector<vector<char>>& board, int k) {
        if (k == (int)empties.size()) return true;

        int best = k;
        vector<int> bestOptions;
        for (int i = k; i < (int)empties.size(); ++i) {
            auto [r, c] = empties[i];
            int b = boxIndex(r, c);
            vector<int> options;
            for (int d = 1; d <= 9; ++d) {
                if (!rows[r][d] && !cols[c][d] && !boxes[b][d]) options.push_back(d);
            }
            if (i == k || options.size() < bestOptions.size()) {
                best = i;
                bestOptions = options;
                if (options.empty()) return false;
                if (options.size() == 1) break;
            }
        }

        swap(empties[k], empties[best]);
        auto [r, c] = empties[k];
        int b = boxIndex(r, c);

        for (int d : bestOptions) {
            board[r][c] = char('0' + d);
            rows[r][d] = cols[c][d] = boxes[b][d] = true;

            if (backtrack(board, k + 1)) return true;

            board[r][c] = '.';
            rows[r][d] = cols[c][d] = boxes[b][d] = false;
        }

        swap(empties[k], empties[best]);
        return false;
    }

public:
    bool solveSudoku(vector<vector<char>>& board) {
        for (auto& r : rows) r.fill(false);
        for (auto& c : cols) c.fill(false);
        for (auto& b : boxes) b.fill(false);
        empties.clear();

        for (int r = 0; r < 9; ++r) {
            for (int c = 0; c < 9; ++c) {
                char v = board[r][c];
                if (v == '.') {
                    empties.push_back({r, c});
                    continue;
                }
                int d = v - '0';
                int b = boxIndex(r, c);
                if (rows[r][d] || cols[c][d] || boxes[b][d]) return false;
                rows[r][d] = cols[c][d] = boxes[b][d] = true;
            }
        }
        return backtrack(board, 0);
    }
};

int main() {
    Solution sol;
    vector<vector<char>> board = {
        {'5','3','.','.','7','.','.','.','.'},
        {'6','.','.','1','9','5','.','.','.'},
        {'.','9','8','.','.','.','.','6','.'},
        {'8','.','.','.','6','.','.','.','3'},
        {'4','.','.','8','.','3','.','.','1'},
        {'7','.','.','.','2','.','.','.','6'},
        {'.','6','.','.','.','.','2','8','.'},
        {'.','.','.','4','1','9','.','.','5'},
        {'.','.','.','.','8','.','.','7','9'}
    };

    if (sol.solveSudoku(board)) {
        for (const auto& row : board) {
            for (char c : row) cout << c;
            cout << "\n";
        }
    } else {
        cout << "No solution\n";
    }
    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | Exponential in worst case | We may try many digit choices, but rule checks cut off bad paths early. |
| Space | O(1) extra for 9x9 | The board is fixed size (81 cells), and checklists/recursion are also fixed size. |

## 7. Edge Cases & Common Mistakes

- **Invalid starting board:** If a digit is already repeated in a row, column, or box, there is no valid solution.
- **Forgetting to undo:** After a wrong guess, you must erase the digit from the board and all three checklists.
- **Wrong box formula:** The 3x3 box number is `(row / 3) * 3 + (col / 3)`.
- **Already solved board:** If there are no empty cells, return it as-is.
- **Not checking all three rules:** A digit must be allowed in row, column, and box.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Valid Sudoku** - only check whether the given board is legal - use the same three checklists, no backtracking.
- **Count Sudoku solutions** - return how many completions exist - do not stop at the first success; count every solution.
- **Bitmask Sudoku** - replace checklists with small integer bit flags - faster checks and updates.
- **4x4 Mini Sudoku** - smaller board and digits 1 to 4 - same idea with different size.
- **N-Queens** - place one queen per row with column and diagonal conflicts - same place, check, recurse, undo pattern.
- **Generate a Sudoku puzzle** - start from a full board and remove cells while keeping a unique solution - solve repeatedly to test uniqueness.
- **Kakuro / Killer Sudoku** - add sum rules for groups of cells - keep group sums and stop when sum cannot be reached.
- **Word Search on a grid** - backtracking with visited cells - same choose, mark, unmark structure.

## 9. Quick Revision Notes

- Check three things: row, column, 3x3 box.
- Box index = `(row / 3) * 3 + col / 3`.
- Try a digit, recurse, and undo if it fails.
- Picking the cell with fewest choices first helps a lot.
- Backtracking means: try, go forward, step back on failure.

## 10. Interview Tips

- Explain the three rules clearly before coding.
- Say "backtracking" in simple words: try a choice and undo if it does not work.
- Mention the fewest-choices-first trick as a speed improvement.
- Test with an already solved board and a case with one empty cell.
