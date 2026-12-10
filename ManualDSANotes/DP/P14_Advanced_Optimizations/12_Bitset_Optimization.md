# 12. Bitset Optimization

## When
DP states are boolean/possible sums and can be represented as bits.

## Example
Subset sum: `bitset |= bitset << x`.

## Python
Use integers as bitsets.

```python
dp=1
for x in nums:
    dp |= dp<<x
# bit i set => sum i possible
```

## Edge cases
- large shifts.
- negative numbers.
- need count not just possible.
