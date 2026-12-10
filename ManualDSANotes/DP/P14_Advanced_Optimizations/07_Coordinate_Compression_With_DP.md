# 7. Coordinate Compression + DP

## When
Values go up to 10^9 but number of relevant values is small.

## Method
Map sorted unique values to 0..m-1.

```python
vals=sorted(set(arr))
comp={v:i for i,v in enumerate(vals)}
```

## Use with
- Fenwick/segment tree DP.
- DP table over values.
- LIS/weighted DP.

## Edge cases
- duplicates handling.
- need original value sometimes.
- compress endpoints for intervals.
