# 8. Stone Game / Game DP on intervals

## 1. Predict the Winner (LC 486)
`dp[i][j] = max score current player can get from piles i..j`.
`dp[i][j]=max(nums[i]+min(dp[i+2][j],dp[i+1][j-1]), nums[j]+min(dp[i+1][j-1],dp[i][j-2]))`

Or difference form:
`dp[i][j]=max(nums[i]-dp[i+1][j], nums[j]-dp[i][j-1])`

## 2. Stone Game (LC 877)
Alex always wins when even piles and can mirror; but DP also works.

## 3. Stone Game II (LC 1140)
`dp(i,m)` max stones current player can get from i with M.

## 4. Stone Game III (LC 1406)
linear DP take 1,2,3.

## 5. Edge cases
- one pile
- equal values
- all positive

## 6. Question bank
- LC 486 Predict the Winner
- LC 877 Stone Game
- LC 1140 Stone Game II
- LC 1406 Stone Game III
- LC 1510 Stone Game IV
- LC 1563 Stone Game V
- LC 1686 Stone Game VI
- LC 1690 Stone Game VII
- GFG Optimal Strategy For A Game

## 7. Pattern
Two players, optimal play => min-max DP.
