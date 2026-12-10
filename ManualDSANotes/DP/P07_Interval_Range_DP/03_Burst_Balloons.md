# 3. Burst Balloons (LC 312)

## 1. Problem
Burst all balloons. Bursting i gives `nums[left]*nums[i]*nums[right]` where left/right are adjacent remaining balloons.

## 2. Key idea
Think of k as the **last** balloon burst in interval (l,r). Then left and right are fixed to l and r.

## 3. State
Add boundaries: `a = [1] + nums + [1]`.
`dp[l][r] = max coins from bursting balloons between l and r (exclusive)`.

## 4. Transition
`dp[l][r] = max(dp[l][k] + dp[k][r] + a[l]*a[k]*a[r])` for k in (l,r).

## 5. Code
```python
def maxCoins(nums):
    a=[1]+nums+[1]
    n=len(a)
    dp=[[0]*n for _ in range(n)]
    for L in range(2,n):
        for l in range(0,n-L):
            r=l+L
            for k in range(l+1,r):
                dp[l][r]=max(dp[l][r], dp[l][k]+dp[k][r]+a[l]*a[k]*a[r])
    return dp[0][n-1]
```

## 6. Edge cases
- [] => 0
- [1]
- [3,1,5,8]
- zeros
- all same
- negative? usually not in problem

## 7. Similar questions
- LC 312 Burst Balloons
- LC 1000 Merge Stones
- LC 1547 Minimum Cost to Cut a Stick
- GFG MCM
- LC 1039 Minimum Score Triangulation of Polygon
- LC 546 Remove Boxes (harder)

## 8. Common bug
Choosing first burst makes neighbors dynamic. Choose last burst.
