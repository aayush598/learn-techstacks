# 7. Target Sum / Partition with Difference

## 1. Target Sum (LC 494)
Assign + or -.
`P-N=target`, `P+N=total` => `P=(total+target)/2`.
Count subsets with sum P.

```python
def findTargetSumWays(nums,target):
    total=sum(nums)
    if (total+target)%2 or abs(target)>total: return 0
    P=(total+target)//2
    dp=[0]*(P+1); dp[0]=1
    for x in nums:
        for s in range(P,x-1,-1): dp[s]+=dp[s-x]
    return dp[P]
```

## 2. Count partitions with given difference
Same formula.

## 3. Edge cases
- total+target odd
- target > total
- negative in nums
- zeros: `*2^zeros`
- target 0

## 4. Similar questions
- LC 494
- GFG Partitions with Given Difference
- GFG Target Sum
- LC 1049 Last Stone Weight II
- subset sum count
