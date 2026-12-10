# 4. Interval Games

## Problems
Pick from left/right, maximize score.

## Template
```python
dp[i][j]=max(nums[i]-dp[i+1][j], nums[j]-dp[i][j-1])
```

## Questions
- LC 486 Predict the Winner
- LC 877 Stone Game
- GFG Optimal Strategy For A Game
- Pot of gold game

## Edge cases
- odd/even length
- equal picks
- large values
