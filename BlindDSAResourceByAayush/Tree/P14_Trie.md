# P14 — Trie (Prefix Tree)

---

## 1) Implement Trie

### Question
Insert/search/startsWith.

### Input
`insert apple, search apple/app, startsWith app, insert app, search app`

### Output
`True, False, True, True`

```python
class TrieNode:
    def __init__(self): self.children={}; self.end=False

class Trie:
    def __init__(self): self.root=TrieNode()
    def insert(self,word):
        cur=self.root
        for ch in word:
            cur=cur.children.setdefault(ch,TrieNode())
        cur.end=True
    def search(self,word):
        cur=self.root
        for ch in word:
            if ch not in cur.children: return False
            cur=cur.children[ch]
        return cur.end
    def startsWith(self,prefix):
        cur=self.root
        for ch in prefix:
            if ch not in cur.children: return False
            cur=cur.children[ch]
        return True

t=Trie(); t.insert('apple')
print(t.search('apple'), t.search('app'), t.startsWith('app'))
t.insert('app'); print(t.search('app'))
```

---

## 2) Word Search II (Trie + DFS)

### Question
Find all words from board.

### Input
`board=[["o","a","a","n"],["e","t","a","e"],["i","h","k","r"],["i","f","l","v"]], words=["oath","pea","eat","rain"]`

### Output
`["eat","oath"]`

```python
class Node:
    def __init__(self): self.ch={}; self.word=None

def find_words(board,words):
    root=Node()
    for w in words:
        cur=root
        for c in w: cur=cur.ch.setdefault(c,Node())
        cur.word=w
    m,n=len(board),len(board[0]); ans=[]
    def dfs(i,j,node):
        c=board[i][j]
        if c not in node.ch: return
        nxt=node.ch[c]
        if nxt.word: ans.append(nxt.word); nxt.word=None
        board[i][j]='#'
        for di,dj in [(1,0),(-1,0),(0,1),(0,-1)]:
            ni,nj=i+di,j+dj
            if 0<=ni<m and 0<=nj<n and board[ni][nj] in nxt.ch: dfs(ni,nj,nxt)
        board[i][j]=c
    for i in range(m):
        for j in range(n): dfs(i,j,root)
    return ans

board=[["o","a","a","n"],["e","t","a","e"],["i","h","k","r"],["i","f","l","v"]]
print(find_words(board,["oath","pea","eat","rain"]))
```

---

## 3) Maximum XOR of Two Numbers

### Question
Max XOR pair in array.

### Input
`[3,10,5,25,2,8]`

### Output
`28`

```python
class Trie:
    def __init__(self): self.root={}
    def insert(self,num):
        cur=self.root
        for i in range(31,-1,-1):
            b=(num>>i)&1; cur=cur.setdefault(b,{})
    def max_xor(self,num):
        cur=self.root; ans=0
        for i in range(31,-1,-1):
            b=(num>>i)&1; want=1-b
            if want in cur: ans|=(1<<i); cur=cur[want]
            else: cur=cur.get(b,{})
        return ans

def find_max_xor(nums):
    t=Trie(); 
    for x in nums: t.insert(x)
    return max(t.max_xor(x) for x in nums)

print(find_max_xor([3,10,5,25,2,8]))  # 28
```
