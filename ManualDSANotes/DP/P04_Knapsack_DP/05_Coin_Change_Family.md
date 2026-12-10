# 5. Coin Change Family (many question types)

## 1. Min coins (LC 322)
```python
def coinChange(coins, amount):
    dp=[amount+1]*(amount+1)
    dp[0]=0
    for a in range(1,amount+1):
        for c in coins:
            if c<=a: dp[a]=min(dp[a],dp[a-c]+1)
    return dp[amount] if dp[amount]<=amount else -1
```
Unbounded; answer -1 if impossible.

## 2. Count combinations (LC 518)
```python
def change(amount,coins):
    dp=[0]*(amount+1); dp[0]=1
    for c in coins:
        for a in range(c,amount+1): dp[a]+=dp[a-c]
    return dp[amount]
```

## 3. Count permutations (LC 377)
```python
for a in range(1,amount+1):
  for c in nums:
    if a-c>=0: dp[a]+=dp[a-c]
```

## 4. Print coins / reconstruction
store parent coin.

## 5. Coin change with limited coins
bounded knapsack.

## 6. Similar questions
- LC 322 Coin Change
- LC 518 Coin Change II
- LC 377 Combination Sum IV
- LC 279 Perfect Squares
- LC 139 Word Break (string coins)
- LC 983 Min Cost For Tickets
- GFG Number of coins
- GFG Coin Change

## 7. Edge cases
- amount 0
- coin 0 (ignore)
- impossible
- amount negative
- large amount
- duplicates in coins
