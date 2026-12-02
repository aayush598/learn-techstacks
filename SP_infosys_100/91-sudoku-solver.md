# 91. Sudoku Solver

**Difficulty:** Hard | **Pattern:** Backtracking + Constraint Sets | **One-line idea:** Fill empty cells one by one, trying only digits that do not clash with the row, column, or 3x3 box.

## 1. Problem (simple words)

You get a partially filled 9x9 Sudoku board. Empty cells are written as `'.'`. Fill every empty cell with a digit from `'1'` to `'9'` so that:

- Each row contains 1 to 9 exactly once.
- Each column contains 1 to 9 exactly once.
- Each 3x3 box contains 1 to 9 exactly once.

- Input: a 9x9 list of characters.
- Output: the solved board. The standard problem modifies the board in place.
- Constraint: the board size is fixed at 9x9, so an exponential backtracking search is acceptable with good pruning.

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
Explanation: Every row, column, and box contains the digits 1 to 9 exactly once.
```

Example 2
```
Input: a board with only the last cell empty
Output: the same board with the last cell changed to '9'.
Explanation: That row, column, and box allow only 9.
```

## 3. Brute Force Idea

Try every digit 1 to 9 in every empty cell and check the full board after each guess. There are up to 9^81 complete boards, which is impossible. Even checking after each guess wastes work because most choices break a row, column, or box immediately.

## 4. Optimal Approach (step by step)

Pattern: **backtracking with row, column, and box sets**.

- First scan the board and store:
  - `rows[r]`: digits already used in row `r`.
  - `cols[c]`: digits already used in column `c`.
  - `boxes[b]`: digits already used in box `b`, where `b = (r / 3) * 3 + (c / 3)`.
  - A list `empties` of all `(row, col)` cells that contain `'.'`.
- If the same digit appears twice in a row, column, or box, the input is invalid.
- Define `backtrack(k)` to fill the `k`-th empty cell and onward.
  - If `k == empties.size()`, the board is complete. Return `true`.
  - Choose the empty cell with the fewest allowed digits (MRV heuristic). This makes dead ends appear faster.
  - For each allowed digit, place it, add it to the three sets, and recurse.
  - If recursion succeeds, keep the digit. Otherwise remove it and try the next digit.
  - If no digit works, return `false` so the previous cell changes its choice.
- Return the solved board.

Why it works: the sets guarantee that a placed digit never repeats in its row, column, or box. Backtracking explores choices in a depth-first way and undoes bad ones. Choosing the most constrained cell first greatly reduces the search.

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

| Measure | Value | Reason |
|---------|-------|--------|
| Time | Exponential in empty cells | Worst case tries many digit combinations, but pruning makes real puzzles fast. |
| Space | O(1) extra | The board is 81 cells; sets and recursion are bounded by constants for 9x9. |

## 7. Edge Cases & Common Mistakes

- Invalid starting board: return `false` immediately if a digit repeats.
- Already solved board: `empties` is empty, so return the board unchanged.
- Do not forget the box index formula `(r / 3) * 3 + (c / 3)`.
- A digit must be removed from all three sets when backtracking.
- When using MRV, swap the chosen cell into position `k`; restore the swap if the branch fails.
- A puzzle can have multiple solutions. This code returns the first one found.
- If no solution exists, return `false` instead of leaving a half-filled board.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Valid Sudoku** - only check whether the given board is legal - use the same three sets, no recursion.
- **Count Sudoku solutions** - return how many completions exist - do not stop at the first success; count every leaf.
- **Bitmask Sudoku** - replace sets with 9-bit integers - check and update with shifts and masks for speed.
- **4x4 Mini Sudoku** - smaller board and digits 1 to 4 - same code with size and box size parameters.
- **N-Queens** - place one item per row with column and diagonal conflicts - same place, recurse, undo template.
- **How many puzzles are solvable** - validate many boards - run the solver on each and count successes.
- **Reverse the problem: generate a Sudoku puzzle** - start from a full board and remove cells while keeping a unique solution - solve repeatedly to test uniqueness.
- **Kakuro / Killer Sudoku** - add sum constraints for groups of cells - keep group sums and prune when they cannot reach the target.
- **Word Search on a grid** - backtracking with visited cells - same choose, mark, unmark structure.

## 9. Quick Revision Notes

- Box index = `(row / 3) * 3 + col / 3`.
- Three conflict sets: row, column, box.
- Find all empty cells first; recursion index `k` walks them.
- MRV: fill the cell with the fewest valid digits first.
- Always undo the digit in the board and in all three sets.

## 10. Interview Tips

- Explain the three constraints and the box formula clearly.
- Mention MRV as an optimisation, not a requirement, and note the worst case is still exponential.
- Say that a 9x9 board is fixed size, so exponential search is acceptable here.
- Test an already solved board and an invalid board before finishing.
