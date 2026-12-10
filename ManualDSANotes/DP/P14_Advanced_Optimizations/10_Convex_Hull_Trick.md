# 10. Convex Hull Trick (CHT)

## When
Transition has form `dp[i]=min_j(m_j * x_i + b_j)`.
Lines/queries monotone => simple CHT.

## Use
Maintain lower/upper envelope of lines.

## Edge cases
- slopes/queries not monotone => Li Chao or dynamic hull.
- integer overflow.
- max vs min.

## Similar questions
- min cost paths with linear cost.
- divide DP + CHT in harder problems.
