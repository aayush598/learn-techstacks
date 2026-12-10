# 2. Expected Value DP

## Formula
`E[state] = cost + sum(p_i * E[next_i])`.

## Examples
- expected dice throws to reach target.
- coupon collector variants.

## Edge cases
- infinite expectation possible.
- linear equations if state loops to itself.
