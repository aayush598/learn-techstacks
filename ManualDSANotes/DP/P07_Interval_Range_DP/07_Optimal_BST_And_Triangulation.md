# 7. Optimal BST / Polygon Triangulation

## 1. Minimum Score Triangulation (LC 1039)
`dp[i][j]=min(dp[i][k]+dp[k][j]+values[i]*values[k]*values[j])`

## 2. Optimal BST (GFG)
`dp[i][j]=min(dp[i][r-1]+dp[r+1][j] + sum(freq[i..j]))`

## 3. Edge cases
- 3 vertices triangle => 0 or one product
- prefix sums for frequencies
- empty left/right child range

## 4. Question bank
- LC 1039 Minimum Score Triangulation of Polygon
- GFG Optimal BST
- GFG Minimum cost tree from leaf values (LC 1130, can be greedy/stack)
- Matrix chain
- Egg dropping

## 5. Pattern
Choose root/split point k, add cost of interval.
