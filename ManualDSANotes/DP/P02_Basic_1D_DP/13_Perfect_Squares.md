# 13. Perfect Squares (Pattern: min coins / unbounded choices)

## 1. Problem
Given n, return least number of perfect square numbers summing to n.

## 2. State
`dp[i] = minimum perfect squares to form i`.

## 3. Transition
`dp[i] = min(dp[i-j*j] + 1)` for j*j <= i.

## 4. Code
```python
def numSquares(n):
    dp=[10**9]*(n+1)
    dp[0]=0
    for i in range(1,n+1):
        j=1
        while j*j <= i:
            dp[i]=min(dp[i], dp[i-j*j]+1)
            j+=1
    return dp[n]
```

## 5. Edge cases
- n=0 -> 0
- n=1 -> 1
- already square 16 -> 1
- 12 -> 3
- 43 -> 3
- large n (10^4 ok)

## 6. Similar questions

### A) Coin Change minimum coins (LC 322)
same: squares are coin denominations.
```python
def coinChange(coins,amount):
    dp=[10**9]*(amount+1); dp[0]=0
    for a in range(1,amount+1):
        for c in coins:
            if c<=a: dp[a]=min(dp[a],dp[a-c]+1)
    return dp[amount] if dp[amount]<10**9 else -1
```

### B) Coin Change II count ways (LC 518)
count combinations.

### C) Perfect cubes / any power
change j*j to j**p.

### D) Sum of square numbers (LC 633)
two pointers/math.

### E) Ways to represent n as sum of squares
count DP.

### F) Minimum cost for tickets (LC 983)
min cost to cover days.

### G) Unbounded knapsack
general form.

### H) Minimum steps to reduce to 1
different transitions.

## 7. BFS alternative
Treat numbers as nodes, edges subtract square. Shortest path in unweighted graph.

## 8. Practice
- LC 279 Perfect Squares
- LC 322 Coin Change
- LC 518 Coin Change II
- GFG Minimum number of Coins
