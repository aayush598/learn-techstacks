# 83. Word Search II (Trie)

**Difficulty:** Hard | **Pattern:** Trie + Backtracking DFS | **One-line idea:** Put all words in a prefix tree, then walk the board and only follow paths that match a prefix.

## 1. Problem (simple words)

We have a board of letters and a list of words. We need to find which words from the list can be drawn on the board by moving up, down, left, or right. We cannot use the same cell twice in the same word.

**Real-life example:** Imagine a word puzzle game where letters are on a grid. You move your finger to nearby letters to spell a word, but you cannot touch the same tile twice.

**What we need to return:** A list of all words from the dictionary that are found on the board.

**Input/constraints in plain words:**
- `board` is an `m x n` grid of letters.
- `words` is a list of dictionary words.
- Move only in 4 directions.
- Same cell cannot be reused in one word.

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

For each word, start from every cell and try to walk the board to match that word. If there are many words, we repeat similar searches again and again. This wastes time, especially when words share the same starting letters like "cat", "car", "card".

## 4. Optimal Approach (step by step)

### The simple idea
Build a Trie (a prefix tree, where words with same beginning share the same path). Then search the board once using DFS (depth-first search, meaning go deep along one path, then come back). The Trie tells us quickly whether the current path can become any word.

### Real-life analogy
Think of a dictionary organized by first letter, then second letter, and so on. If you are spelling "ca..." and there is no "ca" section in the dictionary, you stop immediately instead of trying all random words.

### Step-by-step procedure
1. **Build a Trie from all words.** Each node represents a letter path. Mark the end of a word.
2. **Start DFS from every board cell.** If the cell letter exists in Trie root children, we can begin.
3. **Move to Trie child.** Current board letter matches current Trie node.
4. **If node has a complete word, save it.** Clear it in Trie so we do not add same word twice.
5. **Mark cell as visited.** Temporarily change it to `#` so we don't reuse it in this path.
6. **Try 4 neighbors.** Go up/down/left/right only when next letter exists in Trie.
7. **Backtrack.** Restore the cell letter before returning. This lets other paths use it.

### Small example: see data change

Example board has "o","a","t","h" path and words include `"oath","eat"`.

| Step | Board position | Current path | Trie says | What happened |
|------|----------------|--------------|-----------|---------------|
| 1 | (0,0) = 'o' | "o" | prefix exists | Continue search |
| 2 | (0,1) = 'a' | "oa" | prefix exists | Continue search |
| 3 | (1,1) = 't' | "oat" | prefix exists | Continue search |
| 4 | (1,2) = 'h' | "oath" | complete word | Add "oath" to answer |
| 5 | backtrack | "oat" | try other neighbors | Restore cells while returning |
| 6 | (1,0)='e',(1,1)='a',(1,2)='t' | "eat" | complete word | Add "eat" to answer |

### Pseudo-code

```text
build Trie from all words
answer = empty list

for each cell in board:
    DFS(cell, Trie root)

function DFS(cell, trieNode):
    if cell outside board or visited: return
    letter = board[cell]
    if letter not in trieNode.children: return

    nextNode = trieNode.children[letter]
    if nextNode has word:
        add word to answer
        clear word in nextNode

    mark cell visited
    DFS(up, nextNode)
    DFS(down, nextNode)
    DFS(left, nextNode)
    DFS(right, nextNode)
    restore cell
```

### Why this is easy to remember

- **Trie = shared dictionary paths.** Same prefix is checked once.
- **DFS = walk and come back.** Explore path, then undo.
- **`#` means visited.** Simple way to avoid reusing a cell.
- **Clear found word.** Prevents duplicates in answer.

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

| Measure | Value | Plain-language reason |
|---------|-------|-----------------------|
| Time | O(m*n*4^L) worst case, much better in practice | We may start from many cells, but Trie pruning cuts most wrong paths early. `L` is max word length. |
| Space | O(total characters in words) | Trie stores words; DFS uses recursion depth up to word length. |

## 7. Edge Cases & Common Mistakes

- **Same word found twice:** clear the word in Trie after adding it.
- **Reusing a cell:** always mark visited and restore after DFS.
- **Empty board or empty word list:** return empty answer.
- **Word not in board:** normal case, just skip.
- **Case mismatch:** problem usually uses lowercase letters; be consistent.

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
- DFS only follows letters that exist in Trie.
- Mark visited with `#`, then restore.
- Clear found word to avoid duplicates.

## 10. Interview Tips

- Explain why searching each word separately is wasteful.
- Say "Trie gives early stopping" - this is the key.
- Mention backtracking restore step clearly.
- Test with a case where same cell cannot be reused.
