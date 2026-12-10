# 3. Prefix/Suffix Sum Optimization

## When
Transition sums a range: `dp[i] = sum(dp[j]*...)` or min over range sums.

## Method
Precompute prefix sums.
Example: `dp[i] = sum(dp[j] for j<i)` => prefix.

## Examples
- partition DP with range sum cost.
- count ways with cumulative sums.
- range minimum via prefix/suffix precomputation.

## Edge cases
- negative numbers (prefix min/max not monotone for two pointers).
- mod arithmetic.
- off-by-one in ranges.

## Similar questions
- Sum of subarray minimums uses monotonic stack, but many DP range sums use prefix sums.
- Ways to split array.
