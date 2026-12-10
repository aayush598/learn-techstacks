# 15. Number of Ways to Reach Target (Pattern: counting DP)

## 1. Pattern
`dp[x] = number of ways to form x`.
`dp[x] += dp[x-step]`.

## 2. Important: combinations vs permutations

### Combinations (order doesn't matter)
Coins [1,2], amount 3 => {1+2} same as {2+1}? counted once.
Loop: coin outer, amount inner.
```python
def comb(amount,coins):
    dp=[0]*(amount+1); dp[0]=1
    for c in coins:
        for a in range(c,amount+1):
            dp[a]+=dp[a-c]
    return dp[amount]
```

### Permutations (order matters)
1+2 and 2+1 different.
Loop: amount outer, coin inner.
```python
def perm(amount,nums):
    dp=[0]*(amount+1); dp[0]=1
    for a in range(1,amount+1):
        for x in nums:
            if a-x>=0: dp[a]+=dp[a-x]
    return dp[amount]
```

## 3. Similar questions

### A) LC 518 Coin Change II (combinations)
### B) LC 377 Combination Sum IV (permutations)
### C) LC 1155 Dice Rolls With Target Sum
```python
def numRollsToTarget(d,f,target,mod=10**9+7):
    dp=[0]*(target+1); dp[0]=1
    for _ in range(d):
        nd=[0]*(target+1)
        for s in range(target+1):
            if dp[s]==0: continue
            for face in range(1,f+1):
                if s+face<=target:
                    nd[s+face]=(nd[s+face]+dp[s])%mod
        dp=nd
    return dp[target]
```

### D) LC 494 Target Sum
subset sum counting.

### E) LC 91 Decode Ways
ways to parse.

### F) GFG Count ways to reach nth stair
### G) LC 62/63 Unique Paths
2D counting.

### H) LC 70 Climbing Stairs

## 4. Edge cases
- target 0 => 1
- no solution => 0
- mod 10^9+7
- negative numbers not supported by simple 1D
- large target

## 5. Practice
- LC 377, 518, 1155, 494, 91, 70
- GFG Perfect Sum Problem
