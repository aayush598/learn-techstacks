# 5. Monotonic Stack DP

## When
Need previous/next smaller or greater element for transitions.

## Examples
- largest rectangle in histogram.
- sum of subarray minimums.
- max tree / range contribution DP.

## Pattern
Stack maintains indices with increasing/decreasing values to find boundaries.

## Edge cases
- duplicates (use <= on one side).
- pop order.
- sentinel values.

## Similar questions
- 132 pattern.
- Remove k digits.
- Contribution technique in counting DP.
