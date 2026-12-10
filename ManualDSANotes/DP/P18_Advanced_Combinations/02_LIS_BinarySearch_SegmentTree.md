# 2. LIS + Binary Search / Fenwick / Segment Tree

## A) LIS + Binary Search
- LC 300
- LC 354 Russian Doll Envelopes
- LC 2111 K-Increasing

## B) LIS + Fenwick/Segment Tree
Need max dp over value range.
- weighted LIS
- count increasing subsequences
- LC 2407 Longest Increasing Subsequence II (segment tree max)

```python
# concept
# dp[x] = 1 + max(dp[x-k] ... dp[x-1])
```

## C) Coordinate compression
when values large.

## Edge cases
- duplicates
- negative values
- k range
- point update/range max

## Similar questions
- LC 300, 354, 673, 2407
- GFG LIS
- max sum increasing subsequence
- count inversions / BIT patterns
