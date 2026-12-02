# 83. Word Search II (Trie)

**Difficulty:** Hard | **Pattern:** Trie + Backtracking DFS | **One-line idea:** Insert all words into a Trie, then DFS the board following Trie paths to find all present words.

## 1. Problem (simple words)

You are given an `m x n` board of letters and a list of words.
Find all words that can be formed by moving up, down, left, or right on the board.
You cannot use the same cell twice in one word.

Input: `board`, `words`. Output: list of found words.
Constraints: board up to `12x12` (common), words list can be large.

## 2. Sample Input / Output

Example 1
```
Input:
  board = [["o","a","a","n"],["e","t","a","e"],["i","h","k","r"],["i","f","l","v"]]
  words = ["oath","pea","eat","rain"]
Output: ["eat","oath"]
Explanation: "eat" and "oath" can be traced on the board by adjacent moves.
```

Example 2
```
Input:
  board = [["a","b"],["c","d"]]
  words = ["abcb"]
Output: []
Explanation: You cannot reuse the same cell, so "abcb" is not possible.
```

## 3. Brute Force Idea

For each word, run DFS from every cell to see if word exists. One word search is O(m*n*4^L). For many words W, total O(W*m*n*4^L).

Too slow when word list is large. Many words share prefixes, so we repeat work.

## 4. Optimal Approach (step by step)

Pattern: **Trie (prefix tree) + Backtracking DFS**.

Intuition:
- Trie stores all words by prefixes. Common prefixes are shared.
- DFS from board cells, but only follow a path if current prefix exists in Trie.
- This prunes many useless searches early.

Steps:
1. Build Trie from `words`. Each node has children map and optional `word` when a word ends.
2. For each cell, if its char is in Trie root children, start DFS.
3. DFS: mark cell visited (e.g., set to `#`), move to Trie child, if node has `word` add to answer and clear it to avoid duplicates.
4. Explore 4 directions if next char exists in Trie.
5. Restore cell after DFS (backtrack).

Dry run sample 1: starting at "o" leads to "oa...th" matching "oath"; starting at "e" can find "eat".

Pseudo-code:
```text
build trie
for each cell: dfs(cell, trie_root)
dfs: if node.word: add; mark visited; try 4 dirs; unmark
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

struct TrieNode {
    array<TrieNode*, 26> children{};
    string word;
    TrieNode() { children.fill(nullptr); }
};

class Solution {
    vector<string> result;
    int rows = 0, cols = 0;

    void insert(TrieNode* root, const string& w) {
        TrieNode* node = root;
        for (char c : w) {
            int idx = c - 'a';
            if (!node->children[idx]) node->children[idx] = new TrieNode();
            node = node->children[idx];
        }
        node->word = w;
    }

    void dfs(vector<vector<char>>& board, int r, int c, TrieNode* node) {
        char ch = board[r][c];
        if (ch == '#' ) return;
        int idx = ch - 'a';
        TrieNode* nextNode = node->children[idx];
        if (!nextNode) return;

        if (!nextNode->word.empty()) {
            result.push_back(nextNode->word);
            nextNode->word.clear(); // avoid duplicates
        }

        board[r][c] = '#';
        static const int dr[4] = {1, -1, 0, 0};
        static const int dc[4] = {0, 0, 1, -1};
        for (int k = 0; k < 4; ++k) {
            int nr = r + dr[k], nc = c + dc[k];
            if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && board[nr][nc] != '#') {
                dfs(board, nr, nc, nextNode);
            }
        }
        board[r][c] = ch;

        bool hasChild = false;
        for (auto* child : nextNode->children) {
            if (child) { hasChild = true; break; }
        }
        if (!hasChild && nextNode->word.empty()) {
            delete nextNode;
            node->children[idx] = nullptr;
        }
    }

    void freeTrie(TrieNode* node) {
        if (!node) return;
        for (auto* child : node->children) freeTrie(child);
        delete node;
    }

public:
    vector<string> findWords(vector<vector<char>> board, const vector<string>& words) {
        result.clear();
        if (board.empty() || board[0].empty() || words.empty()) return result;
        rows = (int)board.size();
        cols = (int)board[0].size();

        TrieNode* root = new TrieNode();
        for (const string& w : words) insert(root, w);

        for (int r = 0; r < rows; ++r) {
            for (int c = 0; c < cols; ++c) {
                dfs(board, r, c, root);
            }
        }

        freeTrie(root);
        return result;
    }
};

int main() {
    Solution sol;
    vector<vector<char>> board1 = {
        {'o','a','a','n'},
        {'e','t','a','e'},
        {'i','h','k','r'},
        {'i','f','l','v'}
    };
    vector<string> words1 = {"oath", "pea", "eat", "rain"};
    vector<string> ans1 = sol.findWords(board1, words1);
    for (const string& w : ans1) cout << w << " ";
    cout << "\n";

    vector<vector<char>> board2 = {{'a','b'}, {'c','d'}};
    vector<string> words2 = {"abcb"};
    vector<string> ans2 = sol.findWords(board2, words2);
    cout << ans2.size() << "\n"; // 0
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(m*n*4^L) worst case, much less in practice | DFS from cells, pruned by Trie; `L` max word length. |
| Space | O(total chars in words) | Trie storage plus recursion depth up to `L`. |

## 7. Edge Cases & Common Mistakes

- Same word found twice: clear `node.word` after adding.
- Reusing board cell in same path: must mark visited and backtrack.
- Empty board or words: return empty list.
- Not pruning Trie leaves: works, but slower.
- Case sensitivity: problem usually lowercase letters; be consistent.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Word Search I** - only one word - simple DFS/backtracking without full Trie of many words.
- **Implement Trie (Prefix Tree)** - design data structure - insert/search/startsWith.
- **Design Add and Search Words** - supports '.' wildcard - Trie + DFS on wildcard.
- **Replace Words** - replace by shortest root - Trie of dictionary roots.
- **Maximum XOR of Two Numbers** - bit Trie - different Trie use.
- **Boggle game** - similar board word search - Trie + DFS.
- **Word Search with wildcards on board** - board has '?' - branch on possible chars.
- **Reverse problem: build board containing all words** - construction, hard - not same search.
- **Find words by prefix count** - autocomplete - Trie with frequency/count.

## 9. Quick Revision Notes

- Build Trie once for all words.
- DFS only follows existing Trie children (pruning).
- Mark board cell visited during path, restore on backtrack.
- Set `node.word` empty after finding to avoid duplicates.

## 10. Interview Tips

- Explain why Trie is better than searching each word separately.
- Mention backtracking visited mark is required.
- Talk about pruning empty Trie nodes as optimization.
- Time budget: 5 min design, 10 min code, 3 min edge cases.
