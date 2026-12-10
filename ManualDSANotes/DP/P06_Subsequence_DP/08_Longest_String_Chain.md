# 8. Longest String Chain

## 1. Problem
Word A is predecessor of B if inserting one letter anywhere in A makes B. Longest chain.

## 2. Method
Sort by length. `dp[word]=1+max(dp[predecessor])`.

```python
def longestStrChain(words):
    words.sort(key=len)
    dp={}
    ans=1
    for w in words:
        best=1
        for i in range(len(w)):
            pred=w[:i]+w[i+1:]
            if pred in dp:
                best=max(best, dp[pred]+1)
        dp[w]=best
        ans=max(ans,best)
    return ans
```

## 3. Edge cases
- single letters
- no chain
- same length words
- ["a","b","ba","bca","bda","bdca"] => 4

## 4. Question bank
- LC 1048 Longest String Chain
- LIS variant
- Word chain
- LC 646 max chain
- Deleting chars to form chain
