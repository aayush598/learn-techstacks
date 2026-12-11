# 29. Combined 1D DP Challenges (cross-pattern)

These combine multiple 1D DP constraints.

## Question bank
| # | Challenge | Difficulty |
|---|---|---|
| 1 | Maximum score with penalty for every skipped position. | Medium |
| 2 | Minimum cost with discount after every third move. | Medium |
| 3 | Maximum sum with no two selected positions having same parity. | Medium |
| 4 | Minimum number of selections required to reach target score. | Medium |
| 5 | Maximum reward with limited number of consecutive selections. | Hard |
| 6 | Maximum score with mandatory skip after every K selections. | Hard |
| 7 | Minimum cost when transition cost depends on previous transition cost. | Hard |
| 8 | Count valid sequences with no repeated decision pattern of length three. | Hard |
| 9 | Maximum score when reward depends on number of positions skipped since last selection. | Hard |
| 10 | Maximum sum when selected positions must satisfy distance-dependent restriction. | Hard |
| 11 | Minimum cost when each position has multiple alternative transition rules. | Hard |
| 12 | Maximum score when first decision determines permitted choices for all later positions. | Hard |
| 13 | Optimal sequence when every Kth decision is compulsory. | Hard |
| 14 | Count all valid sequences with specified number of transitions. | Hard |
| 15 | Maximum reward when rewards change according to number of previous selections. | Hard |
| 16 | Minimum cost when transition available only after specific previous action. | Hard |
| 17 | Maximum score when position can be visited only if accumulated score satisfies condition. | Very Hard |
| 18 | Maximum reward with simultaneous selection, gap, and repetition restrictions. | Very Hard |
| 19 | Optimal sequence when transition costs depend on both position and previous choice. | Very Hard |
| 20 | Count number of optimal sequences under multiple simultaneous constraints. | Very Hard |

## How to solve combined problems
1. List all constraints.
2. Define smallest state that stores required info.
3. Mark invalid states as INF/-INF.
4. Write transitions constraint by constraint.
5. Test tiny cases manually.

## Example state designs
- selection + gap + count: `dp[i][k]`
- previous action + streak: `dp[i][action][streak]`
- skip streak + score threshold: `dp[i][skipCount]` or feasibility DP
- alternating + penalty: `dp[i][parity/state]`

## Common failure modes
- missing one constraint
- state too weak
- state too big (compress)
- impossible-state bugs
