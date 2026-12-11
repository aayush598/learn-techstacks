# 26. Circular 1D DP

## Core concept
First and last positions are adjacent. This adds boundary restriction.

Common trick for linear-choice DP:
- solve on `[0..n-2]` (exclude last)
- solve on `[1..n-1]` (exclude first)
- take best valid answer

Works when circularity only creates first-last conflict.

## Concepts
1. Linear vs circular sequence.
2. First-last adjacency.
3. Circular non-adjacent max sum.
4. Circular min-cost selection.
5. Exactly/at most K selections in circle.
6. Min gap in circle.
7. Forbidden/mandatory positions.
8. Negative values.
9. Reconstruction.
10. Multiple optimal configs.

## Template (House Robber II)
```python
def rob_linear(nums):
    prev2, prev1 = 0, 0
    for x in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + x)
    return prev1

def rob_circle(nums):
    if len(nums) == 1: return nums[0]
    return max(rob_linear(nums[:-1]), rob_linear(nums[1:]))
```

## Edge cases
- n == 1
- n == 2
- mandatory first element breaks "exclude first" case
- all negative
- exact-k circular needs careful state, not always simple split

## Question bank
| # | Question | Difficulty |
|---|---|---|
| 1 | Maximum sum of non-adjacent elements arranged in circle. | Medium |
| 2 | Minimum cost of selecting non-adjacent elements in circle. | Medium |
| 3 | Maximum sum when exactly K circular positions must be selected. | Hard |
| 4 | Max reward with at least one unselected between selected, including boundary. | Hard |
| 5 | Maximum sum when first position is mandatory. | Hard |
| 6 | Maximum sum when one specified circular position is forbidden. | Medium |
| 7 | Minimum selected positions needed to satisfy circular coverage condition. | Hard |
| 8 | Maximum sum with circular separation requirement of K positions. | Hard |
| 9 | Count all optimal non-adjacent selections in circular arrangement. | Hard |
| 10 | Lexicographically smallest optimal circular selection. | Hard |

## Common mistakes
- using linear answer directly
- forgetting n==1
- split trick not valid when more than first-last conflict exists
- double-counting solutions

## Identify
“circle”, “first and last adjacent”, “ring”, “circular houses”.
