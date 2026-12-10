# 9. Merge Stones / Partition DP

## 1. Minimum Cost to Merge Stones (LC 1000)
Need (n-1) % (k-1) == 0.
`dp[i][j][p]` min cost to merge i..j into p piles.

## 2. Partition array for maximum sum (LC 1043)
`dp[i]=max(dp[j]+maxVal*(i-j))`.

## 3. Split Array Largest Sum (LC 410)
binary search + greedy, or DP `dp[i][k]`.

## 4. Largest Sum of Averages (LC 813)
`dp[i][k]`.

## 5. Edge cases
- impossible merge
- k > n
- prefix sums

## 6. Question bank
- LC 1000
- LC 1043
- LC 410
- LC 813
- LC 1335 Minimum Difficulty of a Job Schedule
- GFG Partition array
