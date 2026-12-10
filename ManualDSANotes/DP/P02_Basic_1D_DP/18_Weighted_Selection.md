# 18. Weighted Selection / Weighted Interval Scheduling

## 1. Problem
Jobs with (start,end,profit), no overlap. Max profit.

## 2. State
Sort by end.
`dp[i] = max profit using first i jobs`.
`p(i) = last job ending <= start_i`.

`dp[i]=max(dp[i-1], profit_i + dp[p(i)])`

## 3. Code
```python
import bisect
def jobScheduling(startTime,endTime,profit):
    jobs=sorted(zip(startTime,endTime,profit), key=lambda x:x[1])
    ends=[e for s,e,p in jobs]
    dp=[0]*(len(jobs)+1)
    for i,(s,e,p) in enumerate(jobs,1):
        j=bisect.bisect_right(ends,s)-1
        dp[i]=max(dp[i-1], p+dp[j+1])
    return dp[-1]
```

## 4. Edge cases
- touching intervals: depends (end==start allowed?)
- same end times
- one job
- negative profit

## 5. Similar questions
- LC 1235 Maximum Profit in Job Scheduling
- LC 2008 Maximum Earnings From Taxi
- LC 1751 Maximum Number of Events That Can Be Attended II
- Weighted LIS
- Activity selection (greedy for max count, DP for max weight)
