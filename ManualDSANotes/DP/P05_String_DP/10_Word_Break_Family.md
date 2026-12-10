# 10. Word Break Family

## 1. Word Break I (LC 139)
Can segment into dictionary words?
```python
def wordBreak(s, wordDict):
    ws=set(wordDict)
    dp=[False]*(len(s)+1)
    dp[0]=True
    for i in range(1,len(s)+1):
        for j in range(i):
            if dp[j] and s[j:i] in ws:
                dp[i]=True; break
    return dp[len(s)]
```

Optimize: loop j backwards and limit by max word length.

## 2. Word Break II (LC 140)
Return all sentences.
```python
from functools import lru_cache
ws=set(wordDict)
@lru_cache(None)
def dfs(i):
    if i==len(s): return ['']
    res=[]
    for j in range(i+1,len(s)+1):
        if s[i:j] in ws:
            for rest in dfs(j):
                res.append(s[i:j] + ('' if rest=='' else ' ' + rest))
    return res
```

## 3. Edge cases
- empty string
- word can be reused
- no solution
- long string many possibilities (Word Break II can explode)
- max word length optimization

## 4. Question bank

### A) LC 139 Word Break
### B) LC 140 Word Break II
### C) LC 472 Concatenated Words
### D) LC 2707 Extra Characters in a String
`dp[i]=min extra chars in s[:i]`.
### E) LC 131 Palindrome Partitioning
partition by palindrome.
### F) LC 132 Palindrome Partitioning II
min cuts.
### G) LC 1105 Filling Bookcase Shelves
partition DP.
### H) GFG Word Break
### I) Dictionary word segmentation
### J) Sentence formation count

## 5. Pattern
Prefix DP + try all last cuts.
`dp[i] = any/all/min/max over j<i of dp[j] + valid(j,i)`.
