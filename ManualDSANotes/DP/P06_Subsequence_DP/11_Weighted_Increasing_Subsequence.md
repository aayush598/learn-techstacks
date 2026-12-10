# 11. Weighted LIS / Weighted Job Selection

## 1. Weighted LIS
`dp[i]=weight[i]+max(dp[j] for j<i and val[j]<val[i])`.

## 2. Weighted interval scheduling
Sort by end, binary search p(i).

## 3. Question bank
- Maximum sum increasing subsequence
- LC 1235 Maximum Profit in Job Scheduling
- LC 2008 Maximum Earnings From Taxi
- LC 1751 Maximum Number of Events That Can Be Attended II
- Weighted LIS with Fenwick (advanced)

## 4. Edge cases
- negative weights
- equal values
- overlapping by endpoint
