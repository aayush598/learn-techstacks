# 5. Triangle Minimum Path Sum

## 1. Problem
Triangle list. Move to adjacent number in row below: index j or j+1.

## 2. Transition
Bottom-up:
`dp[r][c] = triangle[r][c] + min(dp[r+1][c], dp[r+1][c+1])`

## 3. Code
```python
def minimumTotal(triangle):
    dp = triangle[-1][:]
    for r in range(len(triangle)-2, -1, -1):
        for c in range(len(triangle[r])):
            dp[c] = triangle[r][c] + min(dp[c], dp[c+1])
    return dp[0]
```

## 4. Edge cases
- one element
- negative numbers
- skewed values

## 5. Similar questions
- LC 120 Triangle
- Minimum path in triangular grid
- Max path in triangle
- Pyramid path problems
- Falling path sum
