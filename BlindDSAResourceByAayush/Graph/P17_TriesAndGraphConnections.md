# P17 — Tries and Graph Connections (Easy)

## Trie
Trie is a tree-like structure for strings/prefixes.
Useful when many words share prefixes.

Graph connection:
- Trie is a tree (special graph).
- Word ladder / word transform problems are graph BFS problems.
- Word search uses DFS/backtracking on grid and can be optimized with Trie.

---

## 1) Trie basics (insert + search + prefix)

### Question
Build trie and check word/prefix.

### Input
words `["apple","app","ape"]`

### Output
`search("app")=True`, `search("appl")=False`, `startsWith("ap")=True`

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False


class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True

    def search(self, word):
        node = self.root
        for ch in word:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return node.is_end

    def starts_with(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return True


# Example
trie = Trie()
for w in ["apple", "app", "ape"]:
    trie.insert(w)
print(trie.search("app"))      # True
print(trie.search("appl"))     # False
print(trie.starts_with("ap"))  # True
```

---

## 2) Word Dictionary (wildcard '.')

### Question
Support `addWord` and `search` where `.` matches any letter.

### Input
add `bad`, `dad`, `mad`; search `pad`, `bad`, `.ad`, `b..`

### Output
`False, True, True, True`

```python
class WordDictionary:
    def __init__(self):
        self.children = {}
        self.is_end = False

    def add_word(self, word):
        node = self
        for ch in word:
            if ch not in node.children:
                node.children[ch] = WordDictionary()
            node = node.children[ch]
        node.is_end = True

    def search(self, word):
        def dfs(index, node):
            if index == len(word):
                return node.is_end

            ch = word[index]
            if ch == '.':
                for child in node.children.values():
                    if dfs(index + 1, child):
                        return True
                return False
            else:
                if ch not in node.children:
                    return False
                return dfs(index + 1, node.children[ch])

        return dfs(0, self)


# Example
wd = WordDictionary()
for w in ["bad", "dad", "mad"]:
    wd.add_word(w)
print(wd.search("pad"))  # False
print(wd.search("bad"))  # True
print(wd.search(".ad"))  # True
print(wd.search("b.."))  # True
```

---

## 3) Word Search (grid DFS + backtracking)

### Question
Check if word exists in grid by moving up/down/left/right.

### Input
`board=[["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]]`, word=`"ABCCED"`

### Output
`True`

```python
def exist(board, word):
    rows = len(board)
    cols = len(board[0])

    def dfs(r, c, index):
        if index == len(word):
            return True
        if r < 0 or r >= rows or c < 0 or c >= cols:
            return False
        if board[r][c] != word[index]:
            return False

        temp = board[r][c]
        board[r][c] = '#'  # mark visited

        found = (dfs(r + 1, c, index + 1) or
                 dfs(r - 1, c, index + 1) or
                 dfs(r, c + 1, index + 1) or
                 dfs(r, c - 1, index + 1))

        board[r][c] = temp  # backtrack
        return found

    for r in range(rows):
        for c in range(cols):
            if dfs(r, c, 0):
                return True
    return False


# Example
board = [["A", "B", "C", "E"], ["S", "F", "C", "S"], ["A", "D", "E", "E"]]
print(exist(board, "ABCCED"))  # True
```

---

## 4) Word Ladder (graph BFS connection)

### Question
Minimum transformation sequence length.

### Easy explanation
Each word is a node. Edge exists if words differ by one letter.
BFS gives shortest transformation.

```python
from collections import deque


def word_ladder(begin_word, end_word, word_list):
    word_set = set(word_list)
    if end_word not in word_set:
        return 0

    queue = deque([(begin_word, 1)])

    while queue:
        word, steps = queue.popleft()
        if word == end_word:
            return steps

        for i in range(len(word)):
            for ch in 'abcdefghijklmnopqrstuvwxyz':
                new_word = word[:i] + ch + word[i + 1:]
                if new_word in word_set:
                    word_set.remove(new_word)
                    queue.append((new_word, steps + 1))

    return 0


# Example
print(word_ladder("hit", "cog", ["hot", "dot", "dog", "lot", "log", "cog"]))  # 5
```

## When to use Trie vs graph
- prefix/word dictionary problems -> Trie
- shortest transform/min steps between states -> graph BFS
- grid word search with many words -> Trie + DFS backtracking
