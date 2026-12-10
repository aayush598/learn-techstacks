# 4. Frog Jump (Pattern: min cost with local transitions)

## 1. Problem
Heights `h[0..n-1]`. Frog starts at index 0, wants index n-1.
From `i` can jump to `i+1` or `i+2`.
Energy = `abs(h[i]-h[j])`. Min total energy.

## 2. State
`dp[i] = min energy to reach i`.

## 3. Transition
`dp[i] = min(dp[i-1] + abs(h[i]-h[i-1]), dp[i-2] + abs(h[i]-h[i-2]))` (second if i>1)

## 4. Code
```python
def frogJump(h):
    n=len(h)
    if n<=1: return 0
    a=0  # dp[0]
    b=abs(h[1]-h[0])  # dp[1]
    for i in range(2,n):
        c=min(b+abs(h[i]-h[i-1]), a+abs(h[i]-h[i-2]))
        a,b=b,c
    return b if n>1 else 0
```

## 5. Edge cases
- n=0 or 1 => 0
- n=2 => abs(h1-h0)
- equal heights => 0
- negative heights => abs works
- large heights values (int safe in Python)

## 6. Similar questions

### A) Count ways to reach end (1/2 jumps)
Use sum.

### B) K jumps (next file)
Generalize to i-k.

### C) Minimum jumps count (all jumps cost 1)
If you can jump 1..k, answer is ceil-like/BFS/greedy.

### D) Frog with variable jump power
Allowed jump if `abs(h[j]-h[i]) <= K`.

### E) Stair path with energy and stamina
Add state for stamina.

### F) Maximize score instead of minimize energy
Use max and `-inf` init.

### G) Print path
Store parent.
```python
parent=list(range(n))
# when choose i-1: parent[i]=i-1
```

### H) Reachability with exact jump costs
Can be graph shortest path.

## 7. Questions list
- GFG Geek Jump
- Coding Ninjas Frog Jump
- LC 746 (cost variant)
- LC 403 Frog Jump (harder: jump lengths depend on previous jump)
- LC 1871 Jump Game VII

## 8. Important contrast: Leetcode 403 Frog Jump
This is different! Jump length `k` from previous jump means next can be `k-1,k,k+1`.
State becomes `(index, lastJump)`.
```python
from functools import lru_cache
def canCross(stones):
    pos=set(stones)
    target=stones[-1]
    @lru_cache(None)
    def dfs(i,k):
        if i==target: return True
        for nk in (k-1,k,k+1):
            if nk>0 and i+nk in pos and dfs(i+nk,nk):
                return True
        return False
    return dfs(stones[0],0)
```
Edge cases: first jump must be 1; stones not contiguous; large positions (use set, not array).
